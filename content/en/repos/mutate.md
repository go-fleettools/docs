---
title: "mutate"
weight: 30
---

# mutate {#mutate}

**Prove that a test can fail.** Apply one exact source mutation, run the suite,
restore whatever happens, and exit 0 only when the suite went **red**.
[Repository →](https://github.com/go-fleettools/mutate) Latest tag: **v0.21.2**
(`git ls-remote --tags`, 2026-12-03); this page is written from its README at
**v0.13.0**, and the two are stated separately on purpose — *which tag is current*
and *which tag this page describes* are different facts, and writing one where the
other belongs is how a page comes to assert a version nobody checked it against.
It has no dependency beyond the standard library.

```console
$ mutate -file browse.go -name "mark repeats too" \
    -from 'if !n.Repeat {' -to 'if true {' \
    -- go test -run TestARepeatIsNot ./...
mutate: mark repeats too — caught
```

## Install {#install}

```sh
go install github.com/go-fleettools/mutate@latest          # one mutation
go install github.com/go-fleettools/mutate/mutsweep@latest # every refusal in a package
```

## `mutsweep`: the same question, of a whole package {#mutsweep}

`mutate` proves one test can fail. `mutsweep` asks it of every refusal in a package:
it deletes each one in turn, and says which ones nothing noticed.

```console
$ mutsweep -dir structured -files blob.go,cell.go -run-in . -- go test ./...
mutsweep: 38 refusals, 3m0s each at most, through "go test ./..."
[1/38] caught       blob.go:366  (size == 0) != (count == 0)  5s
[15/38] SURVIVED    blob.go:347  used <= 0  12s
...

38 refusals: 15 caught, 21 not mutants, 2 survived, 0 hung

what nothing holds:
  SURVIVED   blob.go:347  used <= 0
  SURVIVED   cell.go:98   !ok
```

The README reports that over five runs on one project it put 574 guards through this
and found thirteen that no test held.

### Five verdicts, because two is not enough {#verdicts}

| verdict | meaning |
| --- | --- |
| **caught** | the suite went red and a test printed an assertion line: the guard is held |
| **caught by PANIC** | the suite went red, the output holds a runtime panic and no test asserted: held by luck, and **listed with the survivors** |
| **SURVIVED** | the suite stayed green: nothing holds it |
| **not a mutant** | neither mutation compiled — the deletion, then `false && (C)` |
| **HUNG** | no answer in time: the guard is load-bearing *and* nothing says so |

The exit status is **non-zero** when anything survived, hung, or was caught only by
a panic, so a sweep can stand as a CI gate. `HUNG` is not a theoretical category:
deleting the check that a retry policy is honourable does not fail a suite, it makes
the suite wait out an hour somebody mistyped into the wrong field.

#### A panic is not an assertion {#panic}

*"The suite went red"* has two causes, and only one of them is a test. A test that
asserts fails because it compared a value with the one it expected. A test that
merely walks past a deleted guard fails because the line after it indexed past an
array or dereferenced nil — a crash no author wrote an expectation for.

Twice in one day in `go-numerics/special` the only thing that made a mutated range
guard red was such a panic (`x < 512` written `x <= 512` failing with `index out of
range`, special#71, and `x < jyFastMaxX` the same way, special#73), and a sweep that
counts any red as caught reported both as held. **A panic red is luck**: the next
change that enlarges the table makes the mutant survive, silently. So a red suite is
read once more, from `go test -json` events, and a panic-only red is given its own
verdict and listed among the things nothing holds.

### Answering a report: `-only` {#only}

After a sweep, tests are written for the survivors, and the question becomes whether
they *kill* them, which is not the same as whether they pass. `-only` re-asks it for
the named targets, spelled as the report prints them:

```sh
mutsweep -only map.go:163,map.go:628 -timeout 2m -- go test -count 1 ./...
```

A target that matches no refusal is an error naming it, because an `-only` list goes
stale and a sweep of nothing reads like a clean one.

### A file the build excludes {#excluded}

A `//go:build js && wasm` file is not in a native build, so deleting a refusal in it
changes nothing the command can see: the verdict would be SURVIVED when nothing
looked. `mutsweep` reads `GOOS` and `GOARCH` as the go tool does. Naming an excluded
file in `-files` or `-only` is an error (exit 2), and a directory sweep skips such
files and **names** them.

### Init-clause refusals, and a deletion that does not compile {#init}

`if v, err := f(); err != nil { return … }` is a refusal like any other. It used to be
skipped — not swept, not counted, not reported — so a sweep read as clean beside a
guard whose test passed with the guard neutralised. Deleting such an `if` would delete
the statement in its Init clause too, so it is mutated differently: the condition `C`
becomes `false && (C)`. The Init statement and every use of its variables stay, and the
body is unreachable.

The same mutation is the **fallback** for an ordinary refusal whose deletion does not
compile, because a variable used only in the condition is left unused. Before the
fallback, "not a mutant" was often **half** of everything tried — 242 of 574 — and 8 of
11 refusals in one file read that way while being guards nothing tested. "Not a mutant"
now means only that neither mutation compiles. `-mutate boundary` visits the conditions
of init-clause `if`s too.

### A sweep leaves a record, and `-hook` refuses a push no sweep covered {#hook}

A sweep used to leave nothing but its report, which made this an **analysis tool, not a
gate**: nothing failed when it was not run. That was measured, not argued. Over
2026-11-18/19 two sessions wrote *"break-checked"* over hand-made mutations while
`mutsweep` sat installed, and when it was finally run it found three refusals no test
held — all in code **already merged**.

So a delete-mode sweep files a **record** per file it swept completely, keyed by the
SHA-256 of the file's bytes, under the user config directory (`MUTSWEEP_RECORDS`
overrides it). And:

```sh
mutsweep -hook   # a Claude Code PreToolUse hook on Bash
```

reads the hook payload and, when the command pushes with `gitpush`, refuses the push if
it sends a non-test Go file holding refusals that:

| the refusals in the file | the push |
| --- | --- |
| have **no record at the bytes committed at HEAD** | refused: never swept as it is now |
| have a record with **SURVIVED** or **HUNG** | refused, naming the line |
| were swept by an older walk that found **fewer** refusals | refused |
| have only **caught by PANIC** | allowed, and said |

Editing a file changes its key, so a record cannot vouch for bytes it never saw — a
comment included. The way out is the loop the report recommends: write the test a
survivor asks for, re-ask that line alone with `-only file.go:line`, and the `-only` run
**updates** the record for those bytes without re-sweeping the file.

⚠ **caught by PANIC is not refused**, deliberately. For an *indexing* guard — one whose
deletion makes the next line index out of range — a panic is the only red any test can
produce, so refusing it would make the gate impassable for correct code, and a gate that
must always be waived teaches waiving.

⚠ **What it does not see**, said rather than implied: it judges **HEAD**, so a push of
another checkout's branch is judged by the wrong commit; it does not see `ghmerge`, which
merges by number with no tree here to hash; a record is keyed by the guarded file only, so
deleting the *test* that held a guard does not invalidate it; and it reads the command's
text, not a shell, so a push inside a quoted string or an `eval` is not seen.

**When it cannot read** — an unparseable payload, a repository with no `origin/HEAD` — it
**allows, and says so** to the user through the hook's `systemMessage`: an allowance that
is not announced would be the gate-that-does-nothing again. The waiver is
`MUTSWEEP_SKIP=1 gitpush …`, printed together with the files that went out unswept,
because a waiver is made in public or not at all.

### Every survivor is triaged: what does the guard cost? {#triage}

A survivor is a guard no test holds, and the usual way to quiet the gate is to delete
the guard and call it *equivalent*. Since v0.20.0 `mutsweep` measures instead. For each
survivor it builds the package's test binary twice, original and mutant, with an injected
`TestMain` that reads [`runtime.MemStats`](https://pkg.go.dev/runtime#MemStats)
(`Mallocs`, `TotalAlloc`). It runs every test alone three times and compares the
minimums. The report, the record and the `-hook` refusal then print one of two lines:

| the line | what it means |
| --- | --- |
| `NOT equivalent: allocs differ in TestX (allocs 89 → 90 [+1], bytes …)` | the guard saves work: assert it with [`testing.AllocsPerRun`](https://pkg.go.dev/testing#AllocsPerRun) |
| `no difference measured by per-test heap allocations (…)` | **only** that: the guard may still change a system call, the time, or state no test reads back — assert one of those |

A mutant is never called *equivalent*, and the second line is not a licence to delete.
The `-hook` refusal says so: **removing the guarded code to quiet the gate is refused
practice.** No waiver or skip variable is added for it. A package with its own `TestMain`
reports `triage not run` and why.

**Build tags** (v0.21.1). Triage builds the test binary with the tags of the command it
sweeps: `-tags` is read from the command after `--`, or given as `mutsweep -tags <list>`.
When the package has no test under those tags, the report names the tags it tried. Before
v0.21.1, triage also failed when `-dir` was a relative path (the go tool ignores a
relative overlay key); the path is now made absolute first.

⚠ **What it does not measure**: system calls are not counted, and the time is not
compared; a guard that only avoids a syscall reads *no difference measured*.

### `-hook` also refuses a push that deletes a refusal {#removed}

The cheapest way past a survivor is to delete the guard, and a deleted guard leaves
nothing to sweep. Since v0.21.0 `mutsweep -hook` compares the pushed tree with its base
and refuses a push that **deletes a refusal** (an `if … return` site) the base has.

- **Matching** is by function plus condition text, never by line. A refusal moved inside
  the same function, or into a helper it calls (found by name, transitively), is not gone.
  A condition edited in place is not a removal: the edited line is swept as a changed
  refusal anyway. A new file has nothing to compare; generated and test files are skipped.
- **A package-level declaration owns its guards.** A guard the refusal prints under
  `(package level)` is answered only by a guard of *that same declaration*, as long as the
  declaration is still declared anywhere in the package — in another file, or turned from
  `var f = func…` into `func f…`. The same condition under another declaration's name
  answers for nothing, exactly as between two functions. A declaration that has itself
  vanished from the package, guard and all, is still `refusal removed`: the excuse a
  vanished *function* earns is not reached at the package level.
- **The way through** is a trailer on a commit of the pushed range:
  `Refusal-Removed: <file>:<func>: <reason>`. The reason is printed and stays in git
  history. There is no skip variable, and `MUTSWEEP_SKIP` does not waive a removal.
- **The refusal says**: removing a guard to quiet mutsweep is refused practice; write the
  test that asserts both sides, add a seam, or restructure so the check has one home; an
  "unkillable" survivor goes to an independent reviewer.

**Since v0.21.2** (the review of the first version found each of these):

- **Build-constrained files are judged too.** Every non-test `.go` file of the package is
  compared, including one a `//go:build` line leaves out of this build: a guard cannot be
  deleted by hiding its file behind a tag. A file the build leaves out that does not parse
  is skipped; a file the build includes that does not parse on the pushed side is refused,
  and on the base side it is said (*not judged*) so that a push repairing it is not
  deadlocked.
- **Git errors are refused, not said.** When git cannot be read (the base cannot be named,
  a commit cannot be resolved), what the push deletes is unknown, and *not judged* is not a
  pass: the push is refused with `git said …`. The one way through is
  `MUTSWEEP_SKIP=1 gitpush …`, which is shown to the user.
- **The ledger is the repository's.** The refusals a sweep asked about are filed in a ledger
  keyed by the repository's **git common directory**, not by a working directory or a
  branch name, so a linked worktree and the main one share it. An entry counts for a push
  only when its base is an ancestor of `HEAD` and either it was filed from the current
  branch or its commit is an ancestor of `HEAD` (or no longer exists).
- **Rebase survival.** A rebased or amended branch keeps its entries: the rewritten commit
  is gone from the object database or no longer an ancestor, and the entry still counts for
  the branch that filed it. A branch both rebased and renamed loses them; sweep again.
- **A deleted ledger is refused.** Writing the ledger also writes a marker, `mutsweep-ledger`
  in the git common directory, holding the hash of what was written. A ledger that is
  missing while the marker exists, or that no longer matches it, is *unread*, and unread is
  a refusal. Deleting the marker as well starts again: this guards against a mistake and a
  shortcut, not against someone editing the repository's internals.
- **Windows.** A ledger path under something that is not a directory is an error on every
  platform. Windows reports such a path as *not found*, which is not the same as *absent*,
  so the read checks the nearest existing ancestor is a directory before it calls the ledger
  empty.

⚠ **Limits**: conditions are compared as text, so deleting one guard and adding an
unrelated one in the same function passes by count; callees are matched by name only; the
comparison stays inside one directory; work moved to another branch by cherry-pick is not
followed by the ledger; two sweeps of one repository at the same instant can lose an entry.

### Nothing is written by truncation {#atomic}

⛔ **A restore on a signal is not enough, and it took a lost file to see it.** Measured
2026-11-21: a `mutsweep` was killed (exit 137 — **SIGKILL**) while sweeping
`go-fleettools/prwait`, and left `quota.go` at **zero bytes**. Not mutated, not
half-written: 434 lines gone, and `wc -l` answering 0. The cause was `os.WriteFile`,
which **truncates and then writes** — between those two steps the file is empty on disk,
and SIGKILL cannot be trapped, so the signal handler that restores on SIGINT could never
have covered it. The file happened to be committed, so nothing was lost. An hour of
uncommitted work would have been.

Since **v0.13.0** every mutation and every restore writes a temporary file **in the
target's own directory** and renames it over the target, so at each instant the file holds
either all of its old contents or all of the new ones, and a kill at any point leaves one
or the other. The temporary has to share that directory: a rename across filesystems is a
copy and an unlink, which would reintroduce exactly this window while looking like it had
closed it. The pattern was already in the repository, in `mutsweep/record.go` — the ledger
was written atomically and the source code was not.

⛔ **A swept file keeps the mode it had**, and that now takes doing. A rename installs a
*new inode*, which carries the temporary file's `0o600`, so an executable or a
group-readable source would have come back private after every mutation. The mode is read
off the target and handed back — read **once**, in the writer, rather than by each caller:
the callers that used to stat the file themselves each gained an error path that cannot be
reached, since a stat failing after the same file has just been read is a race no test can
arrange. `mutsweep` reported two of them as surviving, and it was right to.

The README also describes `-tally`, for planning and auditing a campaign swept in chunks,
and `-mutate boundary`, which replaces a range comparison instead of deleting it; read
them there.
