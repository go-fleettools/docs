---
title: "staletools"
weight: 50
---

# staletools {#staletools}

Which installed Go tools were built with an older toolchain, and, of those, **which
actually parse Go source**, because only for those is staleness a wrong answer rather
than an old binary. [Repository →](https://github.com/go-fleettools/staletools)
Latest tag: **v0.8.0** (`git ls-remote --tags`, 2026-12-03); this page is written
from its README at **v0.8.0**, and the two are stated separately on purpose:
*which tag is current* and *which tag this page describes* are different facts.
The `-sumdb` sections below are new on this page; the private-module rebuild is new in v0.8.0.

```console
$ staletools
READ GO SOURCE and are behind go1.27.1 — these do not fail, they MISREPORT:
  gopls                  go1.26.4     ~/go/bin
                         go install golang.org/x/tools/gopls@latest
  ...

INSTALLED TWICE with different toolchains — PATH order decides which runs:
  agentsync
      go1.27.1     ~/.local/bin
      go1.26.4     ~/go/bin

81 Go tool(s), 29 behind go1.27.1, 8 of those read Go source
```

(An excerpt of the README's example, measured on its author's machine.)

| Exit | |
| --- | --- |
| 0 | no source-reading tool is behind, and nothing is shadowed |
| 1 | something is behind or shadowed |
| 2 | refused: a directory that cannot be read |

## Install and usage {#install}

```sh
go install github.com/go-fleettools/staletools@latest
```

```text
staletools [-all] [-want go1.27.1] [dir...]
```

With no directory it looks at `$GOBIN` (or `$GOPATH/bin`, or `~/go/bin`) and
`~/.local/bin`. `-want` compares against another toolchain: "what would be stale if
we moved to this?". It has no dependency beyond the standard library.

## Why the distinction {#why}

A CLI built with go1.26 runs under a go1.27 toolchain: it is old, not broken. But a
tool that analyses Go source embeds `go/types` and `go/parser` from its build
toolchain, and built with go1.26 it cannot read go1.27: it emits type errors about
the standard library and then reports on whatever it managed to load, so the output
reads like findings. staletools finds those tools from the **dependency list** of the
binary (`golang.org/x/tools`, `honnef.co/go/tools` and the like), not from a list of
names. It also reports a tool installed in two directories with different toolchains.
The totals are always printed, zeros included.

## `-releases` {#releases}

```sh
staletools -releases
```

The default axis asks what a tool was **built with**; this one asks what it **is**:
which installed tools are an older release of themselves. A marker `→` flags those in
a directory the shell searches, ahead of those in one nothing reads. The oracle is
`go list -m -versions`, not a tag listing, and a tool built from an unreleased commit
is reported under its own heading rather than mislabelled as behind.

## `-sumdb`: was the binary verified? {#sumdb}

```sh
staletools -sumdb [dir...]
```

For each Go binary it asks whether the modules it was built from are the bytes
`sum.golang.org` published. The client verifies the signed tree head with the built-in
database key and the record's inclusion in the Merkle tree; no environment variable, flag
or `GOPROXY` can change the database or the key. It exists for one case: a binary on
`PATH` that every session runs, installed with `GONOSUMDB` set, is unverified code.

| Verdict | Meaning |
| --- | --- |
| `VERIFIED` | every module's `h1:` is confirmed by the database |
| `MISMATCH` | the database holds a *different* hash: built from other bytes than the published ones |
| `UNVERIFIED` | not confirmed: not yet published, unreachable, misbehaving, or a dependency with no recorded hash. An unreadable answer is never `VERIFIED` |
| `REBUILT-OK` | a private module whose clean rebuild from its repository is byte-identical |
| `REBUILD-MISMATCH` | a private module whose rebuild differs: not what its repository builds |
| `UNREBUILDABLE` | a private module that cannot be rebuilt; the reason is named |
| `NOSUM` | built from a working tree, or from a module with no anchor at all |
| `NOTGO` | not a Go binary (counted, not listed) |

Exit `0` only when every Go binary is `VERIFIED` or `REBUILT-OK`; `1` for anything else;
`2` for a directory that cannot be read. Only `VERIFIED` and `REBUILT-OK` are cached,
keyed by the SHA-256 of the file content; any other verdict is asked again every time.

## Private modules: a second trust anchor, by rebuild (v0.8.0) {#private}

A private repository is never in `sum.golang.org`
([private modules](https://go.dev/ref/mod#private-modules)), so its binaries get a
different proof: they are **rebuilt** from source and the result is compared with the
binary ([reproducible Go builds](https://go.dev/blog/rebuild)).

List the trusted private repositories, one `host/owner/repo` per line (`#` comments), in
`os.UserConfigDir()/staletools/private-modules`, which is
`~/Library/Application Support/staletools/private-modules` on macOS:

```text
github.com/go-tex/measure
```

The clone URL is always `https://` plus the line, so the file cannot name ssh, a path or a
credential. A malformed line is refused with its line number, and a config error means no
private module is trusted. For a binary whose main module matches, staletools requires
that `vcs.revision` is the commit of a tag, `vcs.modified=false` and the build used
`-trimpath`; it clones the repository, checks out that commit, and rebuilds with the
recorded settings only, in a scrubbed environment (`GOENV=off`, `GOWORK=off`, its own module
and build caches, every `GO*` and `CGO_*` variable of the caller dropped; `GOTOOLCHAIN` and
the allowlisted environment keys below are set as recorded). The result must be byte-identical (SHA-256). Dependencies are
still confirmed by the checksum database; a private dependency that is not in the config
is `UNREBUILDABLE`. `REBUILT-OK` is cached by the binary's SHA-256.

The caller's other variables, such as `CC` and `PATH`, are **not** filtered: they reach the
rebuild as the caller's environment has them, and `go` is found through `PATH`. A binary
that recorded `CGO_*FLAGS` settings is `UNREBUILDABLE`, since those keys are refused.

### Install a private tool: `-install-private`

```sh
staletools -install-private github.com/go-tex/measure/harness/cmd/measure@harness/v0.1.0
```

Installs, atomically into `~/.local/bin`, a build of that tag made with the same rules,
then verifies it by a second rebuild.

### Replayed build settings are an allowlist

The settings come from the file being judged, and judging it must not run what it chose,
so only these are replayed; anything else (`-o`, external linking, `CGO_LDFLAGS`...) is
`UNREBUILDABLE`:

- `-ldflags`: only `-s`, `-w`, `-linkmode=internal` and `-X importpath.name=value`;
- `-gcflags` and `-asmflags`: only `-N`, `-l` and `-B`;
- no quotes or backslashes in an `-ldflags`, `-gcflags` or `-asmflags` value;
- `-buildmode` exe or pie, `-compiler` gc, and `-tags`, `-race`, `-msan`, `-asan` are
  replayed as recorded;
- environment keys `GOOS GOARCH GOAMD64 GOARM GOARM64 GO386 GOMIPS GOMIPS64 GOPPC64
  GORISCV64 GOWASM GOEXPERIMENT GOFIPS140 CGO_ENABLED`, the last only as `0` or `1`.

## `-sumdb-hook` {#hook}

```sh
staletools -sumdb-hook
```

A Claude Code `PreToolUse` hook for Bash: it reads the command from JSON on stdin (no shell
is run), finds the programs it runs from `~/.local/bin`, and answers. Policy:

| Verdict | Hook answer |
| --- | --- |
| `MISMATCH`, `UNVERIFIED`, `NOSUM` | deny (`NOSUM`: no trust anchor) |
| `REBUILD-MISMATCH` | deny |
| `UNREBUILDABLE` | deny, with its reason |
| rebuild timeout (15 s inside the hook) | deny: the file chooses its toolchain and flags, so it controls how long its own rebuild takes |
| hook cannot read (bad input, unreadable file, unreachable database or repository) | allow, and say so on stderr: a refusal must be a verdict |

Run `staletools -sumdb` once beforehand; the verdict is cached and a hit costs one read
and one SHA-256 (about 12 ms measured). The rebuild timeout is 10 minutes for `-sumdb`.
