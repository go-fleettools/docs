---
title: "offload"
weight: 55
---

# offload {#offload}

Runs Go tests, fuzzing, benchmarks and builds on a shared remote x86 host
(`fractal`, a Ryzen 9 7950X), **pinned to idle cores**, so the workstation stays free.
The run happens there and so does the build: nothing falls back to running locally.
[Repository →](https://github.com/go-fleettools/offload)
This page is written from the README at **v0.2.1**.

```sh
GOBIN=~/.local/bin go install github.com/go-fleettools/offload/cmd/offload@v0.2.1
offload setup     # installs the matching agent on the host (needs ~/sdk/go<ver> there)
offload status    # cores, load, what is running
```

## Use {#use}

Flags of offload itself (`--host`, `--cores`, `--wait`, `--max-load`, `--max-output-mb`,
`--avoid`, `--go`, `--env`, `--pass`, `--agent-binary`, `-v`) go before the Go arguments;
everything after the first flag that is not offload's belongs to `go`. `-v` is offload's
own verbosity, not `go test -v`.

```sh
offload test -count=1 ./...
offload test --cores 8 --wait 10m -run TestX ./pkg
offload fuzz -run '^$' -fuzz FuzzX -fuzztime 5m ./pkg   # failing inputs come back to testdata/fuzz
offload bench --cores 1 -bench . -benchmem ./pkg         # one core, an idle physical core
offload build -o ./out/prog ./cmd/prog                   # the linux/amd64 binary comes back
offload exec ./x.test -test.v                            # run a prebuilt linux/amd64 binary there
```

To compile locally and only run the test binary remotely:

```sh
GOOS=linux GOARCH=amd64 go test -p 4 -exec "offload exec --wait 30m" ./...
```

Use `-p 4` or fewer with `-exec`: every test binary queues for its own cores.

| Flag | Meaning | Default |
|---|---|---|
| `--host NAME` | ssh host that runs the work | `$OFFLOAD_HOST`, else `fractal` |
| `--cores N` | physical cores for the run | 4 (1 for `bench` and `exec`) |
| `--wait DURATION` | how long to queue for idle cores | 2m |
| `--max-load X` | refuse when the host's 1-minute load is above X | 28 |
| `--max-output-mb N` | stop the run after N MiB of output | 64 |
| `--avoid LIST` | physical cores never to use, e.g. `9,13` | none |
| `--go VERSION` | Go toolchain on the host (`~/sdk/go<ver>`) | 1.27.4 |
| `--env NAME=VALUE` | forward a variable (repeatable; secret-looking names are refused) | none |
| `--pass NAME` | forward `NAME` from the local environment (repeatable) | none |
| `--agent-binary PATH` | install this linux/amd64 offload as the agent (development) | none |
| `-v`, `--verbose` | report the cores, queueing and run time | off |

A development build (not a tagged release) refuses to install its own agent: pass
`--agent-binary`, or install a tagged release.

## How it chooses cores {#cores}

The agent reads `/proc/stat` twice and `/proc/loadavg`, groups logical CPUs by physical
core (a core is idle only when both of its hardware threads are), keeps 4 physical cores
free, skips `--avoid` cores, takes a non-blocking file lock per core so concurrent runs
never share one, and starts `go` under `taskset` on exactly those CPUs. When the host is
over `--max-load` (default 28) or has no idle core, it queues for `--wait` (default 2m),
then refuses.

## Exit status {#exit}

`go`'s own status, or: 64 usage, 71 host unreachable, 72 host over its load threshold or
without idle cores, 73 all slots taken, 74 request refused, 75 protocol error, 76 output
limit, 77 agent install failed. A status the remote agent reports as 0 or outside 1..255
is mapped to 75, so a failure never turns into a success.

## Security model {#security}

- The transport is `ssh` with `BatchMode`, no agent forwarding and no tty. The remote
  command line is fixed and carries no user data; the request travels as length-prefixed
  frames on stdin, so nothing is interpolated into a remote shell.
- Only the files git lists are sent, hash-addressed; unsafe paths are refused, and entry
  count, file size, total size and returned-result size are bounded. The frame, hello,
  manifest, tar and path decoders, the `/proc/stat` parser and the CPU-list parser each
  have a fuzz test.
- No environment variable is forwarded unless you name it with `--env NAME=VALUE` or
  `--pass NAME`. The rule is a deny-list. Exact names refused: `PATH`, `HOME`, `SHELL`,
  `USER`, `LOGNAME`, `TMPDIR`, `GOTMPDIR`, `PWD`, `GOROOT`, `GOPATH`, `GOCACHE`,
  `GOMODCACHE`, `GOENV`, `GOFLAGS`, `GOTOOLCHAIN`, `GOWORK`, `GOPROXY`, `GONOPROXY`,
  `GOSUMDB`, `GONOSUMDB`, `GONOSUMCHECK`, `GOINSECURE`, `GOPRIVATE`, `GOVCS`,
  `GOMAXPROCS`, `GOCACHEPROG`, `GOEXE`, `DATABASE_URL`, `DSN`. Prefixes refused: `LD_`,
  `DYLD_`, `SSH_`, `GH_`, `GITHUB_`, `GIT_`, `AWS_`, `AZURE_`, `GOOGLE_`, `OFFLOAD_`,
  `DOCKER_`, `KUBE`. Names containing `TOKEN`, `SECRET`, `PASSWORD`, `PASSWD`,
  `CREDENTIAL`, `PRIVATE`, `KEY`, `AUTH`, `COOKIE`, `SESSION` or `NETRC` are refused too
  (by name only, never by value). The host runs with `GOTOOLCHAIN=local`, its own module
  cache, and the checksum database on.
- Text from the remote side that the client prints itself (host ssh errors, install
  output, agent messages, new fuzz corpus names) has these characters dropped: ESC, the
  other C0 control characters (newline and tab excepted, so carriage return goes), DEL
  and the C1 control characters. Nothing else is filtered: the text that followed an ESC
  (for example `[31m`) stays visible as plain characters. The remote command's own stdout
  and stderr are passed through raw, like `ssh -T`, so a hostile agent can write any
  bytes to your terminal through them: use only hosts you trust.
- Each run lives in its own directory under `~/.cache/offload`, removed at the end. A
  garbage collector, run when an agent starts, removes run directories older than 24
  hours and unused blobs, and caps `runs/` at 8 GiB (`RunMax`) by evicting the oldest
  finished run directories first. A directory touched in the last hour is treated as a
  live run and never evicted, so the cap can be exceeded while runs are live; growth
  inside one live run is not capped (it is that command's own output).
- `offload setup`, when it builds the agent on the host (`go install`), takes the agent's
  `install.lock` (needs `flock(1)` on the host); the cache trim skips while it is held,
  so it never cuts the module cache under an install.

## Behaviour notes {#behaviour}

`build -o FILE` refuses to overwrite an existing file that is not executable. `fuzz` skips
corpus inputs that already exist locally and prints only the new ones.

## Limits of v0.2.1 {#limits}

No `go.work`, no `replace` to a path outside the repository, no symlinks, no
`-coverprofile` or absolute local paths in arguments, no ssh connection multiplexing,
linux/amd64 hosts only.
