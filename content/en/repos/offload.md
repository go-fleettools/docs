---
title: "offload"
weight: 55
---

# offload {#offload}

Runs Go tests, fuzzing, benchmarks and builds on a shared remote x86 host, picked from a
pool, **pinned to idle cores**, so the workstation stays free. The run happens there and
so does the build: nothing falls back to running locally.
[Repository →](https://github.com/go-fleettools/offload)
This page is written from the README at **v0.10.2**.

```sh
GOBIN=~/.local/bin go install github.com/go-fleettools/offload/cmd/offload@v0.10.2
offload setup     # installs the matching agent on every host of the pool
offload status    # cores, load, free disk, what is running, per host
```

`setup` fetches `~/sdk/go<ver>` through the host's go 1.21+ if it is absent.

## Which host {#hosts}

`--host NAME`, else `$OFFLOAD_HOST`, names the host: any `ssh` destination. With neither,
offload picks one from the pool: `offload-ccdps`, `offload-ccdps-2`, `-4`, `-6`, `-7`,
`-8`, `-9` and `-10` (`ssh` aliases from `~/.ssh/config`).

A file replaces that list: `<os.UserConfigDir()>/offload/hosts`
(`~/Library/Application Support/offload/hosts` on macOS, `~/.config/offload/hosts` on
Linux), one host per line, `#` comments, at most 32. It is a file rather than a variable,
so that every session, hook and `mutsweep` reads the same pool. A file that is there but
unusable (empty, a bad name, writable by others) exits 64.

Every member is probed at once. Among those with `--cores` idle cores, load under
`--max-load` and free disk over `--min-free-gb`, offload takes one whose load is close to
the lowest, and the same one for the same module (the `go.mod` module path), so its caches
stay warm.

- A member without the agent is installed when it is picked.
- A member that does not answer is skipped (named with `-v`); when none answers the exit
  is 71.
- When none can start the run at once, one is still chosen, and its agent queues or
  refuses it as usual (72, 73, 74, 80). There is no second attempt on another host after
  a refusal.

`status` and `setup` act on every member. `--avoid` and `startbench --pmu-sudo` refer to
one machine's cores and sudo rules, and need the host named (64 otherwise). `bench` and
`startbench` print the host they picked; the others do with `-v`.

## Use {#use}

Flags of offload itself go before the Go arguments; everything after the first flag that
is not offload's belongs to `go`. `-v` is offload's own verbosity, not `go test -v`.

```sh
offload test -count=1 ./...
offload test --cores 8 --wait 10m -run TestX ./pkg
offload fuzz -run '^$' -fuzz FuzzX -fuzztime 5m ./pkg   # failing inputs come back to testdata/fuzz
offload bench --cores 1 -bench . -benchmem ./pkg         # one core, an idle physical core
offload build -o ./out/prog ./cmd/prog                   # the linux/amd64 binary comes back
offload exec ./x.test -test.v                            # run a prebuilt linux/amd64 binary there
```

To compile locally and only run the test binary remotely, or to use the agent from
`go test` directly:

```sh
GOOS=linux GOARCH=amd64 go test -p 4 -exec "offload exec --wait 30m" ./...
```

Use `-p 4` or fewer with `-exec`: every test binary queues for its own cores.

| Flag | Meaning | Default |
|---|---|---|
| `--host NAME` | ssh host that runs the work | `$OFFLOAD_HOST`, else [the pool](#hosts) |
| `--cores N` | physical cores for the run | 4 (1 for `bench` and `exec`) |
| `--wait DURATION` | how long to queue for idle cores | 2m |
| `--max-load X` | refuse when the host's 1-minute load is above X | 28 |
| `--max-output-mb N` | stop the run after N MiB of output | 64 |
| `--avoid LIST` | physical cores never to use, e.g. `9,13`; needs the host named | none |
| `--min-free-gb X` | [free disk floor](#disk); 0 switches the check off | 5 |
| `--go VERSION` | Go toolchain on the host (`~/sdk/go<ver>`) | |
| `--env NAME=VALUE` | forward a variable (repeatable; [some are refused](#security)) | none |
| `--pass NAME` | forward `NAME` from the local environment (repeatable) | none |
| `--agent-binary PATH` | install this linux/amd64 offload as the agent (development) | none |
| `--delegate PATH` | `test` only: [run PATH on this machine](#delegate) | none |
| `-v`, `--verbose` | report the host, cores, queueing and run time | off |

## Hook: keep heavy runs off the workstation {#hook}

`offload hook` is a Claude Code `PreToolUse` hook for the `Bash` tool. It reads the hook
event on stdin and refuses, naming the `offload` command to run instead:

| Refused | Run instead |
|---|---|
| a whole test suite (`go test` or `gotest` without `-run`) | `offload test` |
| a benchmark (`-bench` other than `^$`) | `offload bench` |
| a fuzz run (`-fuzz`) | `offload fuzz` |
| `mutsweep` without an `offload` runner after `--` | `mutsweep ... -unread-exit 71-77,80 -- offload test -failfast ./...` |

`mutsweep -tally` runs nothing and is allowed. `-h`, `-c`, `-list`, `-exec offload …` and
a non-empty `-run` selection stay local (`-run ''` selects every test, so it is a whole
suite).

```json
{"hooks": {"PreToolUse": [
  {"matcher": "Bash", "hooks": [{"type": "command", "command": "offload hook"}]}
]}}
```

### What the hook reads {#hook-parsing}

- The command is split on `;`, `&`, `|`, parentheses and newlines.
- Leading `NAME=value`, the shell's reserved words (`if`, `then`, `do`, `!`, `{` …),
  `env` (with `-u`, `-C`, `-S`), `time`, `nohup`, `nice`, `timeout`, `command`, `exec`,
  `caffeinate`, `sudo`, `xargs`, `stdbuf`, `arch` and `taskpolicy` (with their options'
  values) are looked through.
- The string of `sh -c` / `bash -c` (after options such as `-o pipefail`, `-O extglob`,
  `+x`, `--norc`) and the words of `eval` are judged as command lines of their own. The
  string of a nested `bash -c`, `zsh -c`, `dash -c` or `ksh -c` is read as that shell
  would, and `sh -c` as bash.
- Comments are skipped. Arithmetic (`$(( ))`, `(( ))`) is one word, so its `<<` is a
  shift; `((cd x && …) )` is two subshells, as in bash, and its commands are judged.
- A redirection (`2>&1`, `> log`, `&> log`), wherever it stands, is neither judged nor
  repeated in the suggestion; an unquoted `$(…)` in its target is judged.
- A here-document's body is skipped, unless a shell on its line reads commands from
  standard input (`bash <<'EOF'`, `cat <<EOF | sh`): then the body is judged too, as
  every one of those shells would read it.
- Where bash and zsh read a line differently (`timeout 30>log …`, `2&>log`), it is judged
  as each would run it.

Not visible to the hook:

- a command assembled at run time (`sh -c "$x"`, a script file);
- a command substitution in double quotes (`"$(…)"`) or backticks;
- a shell fed by a here-string (`bash <<<'…'`);
- what follows a target that holds a `$(…)` with more text after it
  (`> $(date).log go test ./...`, `go > $(date +%s) test ./...`).

An event it cannot read is allowed: a refusal is a verdict, not a failure mode.

### Local waiver {#waiver}

A module whose tests must run locally (they drive macOS, a GPU, a display) commits a
non-empty `.offload-local` at its root; its first line is the reason. It counts only once
committed, and only while the working copy holds the committed content: a waiver written
on the spot by the session it would excuse is refused until it has been through review.

The waiver covers that module only: a nested module with its own `go.mod` does not inherit
it. It is looked up from the session's working directory (the event's `cwd`), not from a
`cd` or `go -C` inside the command.

## Cross-target code: `offload test --delegate` {#delegate}

The host runs linux/amd64. Code for another target (tamago/arm64 under QEMU, a board)
cannot run there, and `mutsweep` must still be given `offload` as its runner for the hook
to allow it:

```sh
mutsweep ... -unread-exit 71-77,80,81 -- offload test --delegate /abs/qemutest -root . ./pkg
```

`offload test --delegate PATH [args]` runs PATH **on this machine**, in the current
directory, with `args` as its own arguments, and reads its status as `go test`'s:

- 0: every test passed;
- 1: at least one failed;
- anything else (another status, a signal, a program that cannot start): **no verdict**,
  exit 81.

`mutsweep` reads any status but its `-caught-exit` (1) as UNREAD, so a crashed runner is
never a caught mutant. `offload hook` needs no change: the sweep's runner is still
`offload test`.

PATH must be absolute and listed, one absolute path per line (`#` comments), in
`<os.UserConfigDir()>/offload/delegates`
(`~/Library/Application Support/offload/delegates` on macOS,
`~/.config/offload/delegates` on Linux). There is no environment override, so a command
line cannot name its own delegate. PATH and the list are resolved through symlinks. A
program that is not listed is refused (74), as is a delegate or a list that the group or
the world can write. The child gets `OFFLOAD_DELEGATE=<resolved path>` in its
environment. Signing the delegates is left for later.

Delegate binaries must live in directories not writable by other users: the list validates
the file permissions, not the parent directory.

`--host`, `--cores`, `--wait`, `--max-load`, `--max-output-mb`, `--min-free-gb`,
`--avoid`, `--go`, `--env`, `--pass` and `--agent-binary` are refused with `--delegate`
(usage, 64). Give the delegate its own flags after its path.

## Start-up benchmark {#startbench}

`offload startbench` measures the start-up wall time of several linux/amd64 programs,
interleaved on one exclusive core of an offload host. POSIX hosts only; refused on
Windows.

```sh
offload startbench --aa old,twin --baseline old \
    --file sample.png --stdin /dev/null --rounds 200 --warmup 5 \
    old="./tool-old --version" new="./tool-new --version" twin="./tool-old --version"
```

**The run.** Each `label="path args..."` is shipped once per distinct file (the ELF type
is checked locally). On the host the driver thread is pinned to one CPU of the lease (its
SMT sibling is in the lease but neither pinned nor checked idle), sets `GOMAXPROCS=1`,
checks the load, runs `--warmup` rounds then `--rounds` rounds in a shuffled order (the
seed is printed; `--seed` replays it) and prints a markdown table: median, p10 and p90 in
microseconds, delta against `--baseline` and a verdict. `--file` fixtures are placed in
each program's working directory; `--stdin` defaults to `/dev/null`.

**Copies and runs.**

- `--copies N` (default 3, at least 1, at most 64, and variants × copies at most 256
  files; above that the command refuses with a usage error) runs each distinct program as
  N byte-identical copies under distinct names on the host. The host makes them from the
  shipped file, checks each sha256 and removes them afterwards, and each is interleaved as
  its own label `label#1..#N`. A file's place in the page cache biases its start-up; the
  copies of one variant are A/A twins, so that bias lands in the floor.
- The host creates the copies in an order shuffled from the run's seed over every
  (variant, copy) pair, and each report lists it as
  `copy creation order (rank=label, ...)`.
- Copy k of a variant is compared with copy k of the baseline. A copy's own row says
  "this copy only"; only the "Verdict per variant" table is quotable. A variant is faster
  or slower only when all its copies agree in sign and each clears the floor, otherwise
  "not measurable".
- `--runs R` (default 1, at least 1) repeats the whole interleaved measurement R times,
  with fresh copies and a new seed each time (run 1 uses `--seed`), and ends with a
  combined verdict: faster or slower only if every run agrees. `perf stat` counters are
  read in the last run only.

**Verdicts.**

- An A/A control is mandatory: two labels must run the same sha256 and the same argument
  vector, or be declared with `--aa a,b`; with `--copies 2` or more the copies are that
  control. Without one (`--copies 1`) the command exits 78 before contacting the host.
- The A/A floor is the 95th percentile of the median difference of 1000 seeded bootstrap
  draws from the pair's pooled rounds, never below the twins' observed gap. A delta no
  larger than it is "not measurable", never a gain.
- A label whose commands exit non-zero gets no verdict.
- Exit 79: the load at the end exceeded `--max-load`, and the table is marked INVALID.

**Resource usage.** A second table gives the child's usage from `wait4` (no PMU or perf
needed): the median over the timed rounds of minor faults (`minflt`), major faults
(`majflt`), voluntary and involuntary context switches (`nvcsw`, `nivcsw`), each with its
difference from `--baseline`. These are counts, not times. `maxrss` is not reported: it
would not be the child's. A field that cannot be read prints `n/a`, never a zero.
`perf stat` counters (cycles:u, cycles:k, page-faults, instructions:u) are added when the
host has a PMU; otherwise the report says "PMU unavailable" and keeps the wall table.

### `--pmu-sudo` {#pmu-sudo}

On a host whose `kernel.perf_event_paranoid` forbids an unprivileged `perf stat`,
`--pmu-sudo` reads the counters through one small root-owned wrapper, `offload-perfstat`
(`cmd/offload-perfstat`), run as
`sudo -n /usr/local/libexec/offload-perfstat -- PROGRAM [ARGS…]` (`--pmu-wrapper` names
another absolute path). The wrapper is the only program sudoers lets through:

- it runs `/usr/bin/perf stat` with a fixed event list, no `-o` and no perf option chosen
  by the caller;
- the measured program is dropped to `SUDO_UID`/`SUDO_GID` (refused when missing, not a
  number, or 0) with all capabilities removed and `no_new_privs`, and the caller's
  environment is never passed on;
- a program name containing `=` is refused.

Install it by hand, as root (offload installs only the user's agent, never a root file):

```sh
go build -o offload-perfstat ./cmd/offload-perfstat
sudo install -d -o root -g root -m 0755 /usr/local/libexec
sudo install -o root -g root -m 0755 offload-perfstat /usr/local/libexec/offload-perfstat
```

Give the user exactly one sudoers line
(`visudo -f /etc/sudoers.d/offload-perfstat`):

```text
<user> ALL=(root) NOPASSWD: /usr/local/libexec/offload-perfstat
```

The host needs `/usr/bin/perf` (Debian package `linux-perf`; the wrapper does not install
it). The wrapper isolates something only when that line is the user's sole sudo right:
where the user can already run any command through sudo (`NOPASSWD: ALL`), it separates
nothing. Do not give a rule for `perf` itself: `sudo perf stat … -- id -u` runs any
command as root.

Without the rule, when sudo would ask for a password, or when the wrapper is not
installed, the report says "PMU unavailable (… did not run …)"; nothing waits for input.
The report prints a `PMU:` line with the child's uid and gid. The wrapper chain is counted
in every label alike, so only the differences between labels are meaningful.

## How it chooses cores {#cores}

The agent reads `/proc/stat` twice and `/proc/loadavg`, groups logical CPUs by physical
core (a core is idle only when both of its hardware threads are), keeps 4 physical cores
free, skips `--avoid` cores, takes a non-blocking file lock per core so concurrent runs
never share one, and starts `go` under `taskset` on exactly those CPUs. When the host is
over `--max-load` or has no idle core, it queues for `--wait`, then refuses.

## Disk {#disk}

### Free disk floor {#disk-floor}

A run on a host whose disk is full fails inside `go build`, and the result is void
([offload#9](https://github.com/go-fleettools/offload/issues/9)). Before it takes a byte
of the upload, the agent therefore reads the free space an unprivileged user can allocate
on the filesystem that holds `~/.cache/offload` (following symlinks) and refuses with exit
80 when it is under the floor:

```text
offload: host ccdps-4 has 2800000 bytes free (0.0 GiB) under /home/ci/.cache/offload, below the floor of 5368709120 bytes (5.0 GiB); no run was started, pick another host or free space (--min-free-gb sets the floor)
```

The default floor is 5 GiB; `--min-free-gb X` changes it, `--min-free-gb 0` turns the
check off. A filesystem the agent cannot read never refuses a run (it says so on stderr).
Known limit: the check runs when a request arrives, before the run queue, so runs started
together all pass it against the same free space.

### Build cache bound {#gocache}

The go command trims its build cache (`~/.cache/offload/gocache`) by age only. So, in the
hourly cleanup, after the age trims, the agent compares the free space with a target of
twice the floor (10 GiB by default; `--min-free-gb` lowers both, but never raises the
target above that default, because the cache is shared). Under the target, it removes
build cache entries, least recently used first, until it is back above or the cache is
empty.

- It runs only while no run is live; a busy host skips it until the next hour.
- It never follows a symlink out of the cache.
- It lists at most 1048576 entries and stops after 30 seconds; the next cleanup goes on
  from there. Every run takes at least one step, so a tree of any depth is gone after a
  bounded number of runs.
- If a re-read of the free space fails it stops rather than remove blind.
- It never removes the module cache or the fuzz corpus; those keep their own size and age
  bounds.
- `--min-free-gb 0` switches it off with the floor.

### Free space in `offload status` {#status-free}

`offload status` prints a `free N bytes (X GiB) under <dir>` line after the load, read
from the same filesystem as the floor. A filesystem the agent cannot read prints
`free: unknown (...)` and the reason, never 0 bytes.

## Exit status {#exit}

`go`'s own status, or:

| Status | Meaning |
|---|---|
| 64 | usage |
| 71 | host unreachable |
| 72 | host over its load threshold or without idle cores |
| 73 | all slots taken (or other admissions held the admission lock until the end of `--wait`) |
| 74 | request refused |
| 75 | protocol error |
| 76 | output or run-directory limit |
| 77 | agent install failed |
| 78 | `startbench`: no A/A control |
| 79 | `startbench`: end load over the gate |
| 80 | host free disk under `--min-free-gb` |
| 81 | a `--delegate` gave no verdict |

A `go` status outside 1..255 (the remote agent chooses it, and 0 would hide a failure) is
reported as 75.

## Security model {#security}

### Transport and upload {#security-transport}

- The transport is `ssh` with `BatchMode`, no agent forwarding and no tty. The remote
  command line is fixed and carries no user data; the request travels as length-prefixed
  frames on stdin, so nothing is interpolated into a remote shell.
- Only the files git lists (tracked, or untracked and not ignored) are sent,
  hash-addressed. Paths are refused when absolute, empty, holding `.`, `..`, an empty
  component, a backslash or a control character, when listed twice or under a reserved
  `.offload-*` directory. Modes are 644 or 755. Entry count, file size, total size and
  returned-result size are bounded; every decoder is fuzzed.
- With `-o dir/`, a build result is written only under a plain file name: never a Go
  source file, `go.mod`, `go.sum`, `go.work`, a makefile, nor any file the go command
  reads from a package directory, and on Windows never a device name.

### Forwarded environment {#security-env}

No environment variable is forwarded unless you name it with `--env NAME=VALUE` or
`--pass NAME`. A `NAME` is upper case, digits and underscore; lower-case names are
refused. The rule is a deny-list:

- Exact names refused: `PATH`, `HOME`, `SHELL`, `USER`, `LOGNAME`, `TMPDIR`, `GOTMPDIR`,
  `PWD`, `GOROOT`, `GOPATH`, `GOCACHE`, `GOMODCACHE`, `GOENV`, `GOFLAGS`, `GOTOOLCHAIN`,
  `GOWORK`, `GOPROXY`, `GONOPROXY`, `GOSUMDB`, `GONOSUMDB`, `GONOSUMCHECK`,
  `GOINSECURE`, `GOPRIVATE`, `GOVCS`, `GOMAXPROCS`, `GOCACHEPROG`, `GOEXE`,
  `DATABASE_URL`, `DSN`, `HTTP_PROXY`, `HTTPS_PROXY`, `ALL_PROXY`, `NO_PROXY`,
  `FTP_PROXY`.
- Prefixes refused: `LD_`, `DYLD_`, `SSH_`, `GH_`, `GITHUB_`, `GIT_`, `AWS_`, `AZURE_`,
  `GOOGLE_`, `OFFLOAD_`, `DOCKER_`, `KUBE`.
- Names containing `TOKEN`, `SECRET`, `PASSWORD`, `PASSWD`, `CREDENTIAL`, `PRIVATE`,
  `KEY`, `AUTH`, `COOKIE`, `SESSION`, `NETRC` or `PROXY` are refused.
- Any value, under any name, that carries a URL whose userinfo has a password (a colon, or
  `%3A`) is refused. A login alone is refused too, except for the schemes `ssh`, `sftp`,
  `git+ssh`, `ssh+git` and `svn+ssh`.

This is a heuristic, not a secret scanner: a scheme-relative `//login@host`, a URL hidden
in another shape, a `user:pass@tcp(host)` value or a bare token is not recognised, so keep
secrets out of what you forward. The host runs with `GOTOOLCHAIN=local`, its own module
cache, and the checksum database on.

### Terminal output {#security-output}

Text from the remote side that the client prints itself (host ssh errors, install output,
agent messages, new fuzz corpus names) has these characters dropped: ESC, the other C0
control characters (newline and tab excepted, so carriage return goes), DEL and the C1
control characters. Invalid UTF-8 bytes become U+FFFD. Nothing else is filtered: the text
that followed an ESC (for example `[31m`) stays visible as plain characters, and
bidirectional or invisible format characters pass.

The remote command's own stdout and stderr are passed through raw, like `ssh -T`, so a
hostile agent can write any bytes to your terminal through them: use only hosts you trust.

### On the host {#security-host}

- Each run lives in its own directory under `~/.cache/offload`, removed at the end. A
  garbage collector, run when an agent starts but at most once an hour, removes run
  directories older than 24 hours and unused blobs, and caps `runs/` at 8 GiB by evicting
  the oldest finished run directories first.
- Every run holds an exclusive lock on `.run.lock` in its directory for its whole life,
  and the collector never evicts a run whose lock is held, so the cap can be exceeded
  while runs are live. A directory touched in the last hour counts as live only as a
  fallback, when it has no usable lock.
- A run directory that passes 4 GiB (checked every 5 seconds), or that cannot be
  measured, stops the run with exit 76. The cap is soft: a run can overshoot it between
  two checks, and can hide files from it in a directory the agent may not list.
- Removal is resolved one component at a time through an `os.Root`: a symlink on the way
  is refused. Known limit: in the cache trim, a link swapped in for a checked root between
  the check and the removal is not caught.
- The agent adds 022 to the host's umask for itself and the jobs it starts. Before each
  run it closes `~/.cache/offload` and `runs/` to every other user (mode 0700), and refuses
  the run if either belongs to another user, if `runs/` is a symlink, or if the `chmod`
  fails. The parents of the state directory and macOS ACLs are not examined.
- Installing the agent by building it on the host (`offload setup`, and the automatic
  install) takes the agent's `install.lock` and needs `flock(1)`; it waits at most 600
  seconds and never installs unlocked. It refuses a lock or lock directory that is not
  safe (the path is named) and repairs nothing. If the directory is refused as writable,
  run `chmod go-w` on it; never remove it. The cache trim skips while the lock is held.
  Uploading a binary with `--agent-binary` does not use the lock.
- After an agent crash, processes a run started in their own process groups may survive
  it.
- The agent is Unix only.

## Behaviour notes {#behaviour}

`build -o FILE` refuses to overwrite an existing file that is not executable. `fuzz` skips
corpus inputs that already exist locally and prints only the new ones.

## Limits {#limits}

A development build (a version that is not a clean tag, such as `(devel)` or `+dirty`)
refuses every command, not only the install, unless `--agent-binary` is given: install a
tagged release instead.

No `go.work`, no `replace` to a path outside the repository, no symlinks, no
`-coverprofile` or absolute local paths in arguments, no ssh connection multiplexing,
linux/amd64 hosts only.
