---
title: "offload"
weight: 55
---

# offload {#offload}

Runs Go tests, fuzzing, benchmarks and builds on a shared remote x86 host
(`fractal`, a Ryzen 9 7950X), **pinned to idle cores**, so the workstation stays free.
The run happens there and so does the build: nothing falls back to running locally.
[Repository →](https://github.com/go-fleettools/offload)
This page is written from the README at **v0.2.0**.

```sh
GOBIN=~/.local/bin go install github.com/go-fleettools/offload/cmd/offload@v0.2.0
offload setup     # installs the matching agent on the host (needs ~/sdk/go<ver> there)
offload status    # cores, load, what is running
```

## Use {#use}

Flags of offload itself (`--cores`, `--wait`, `--avoid`, `--max-load`, `--env`, `--pass`,
`-v`) go before the Go arguments; everything after the first flag that is not offload's
belongs to `go`. `-v` is offload's own verbosity, not `go test -v`.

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
limit, 77 agent install failed.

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
  `GOMAXPROCS`, `GOCACHEPROG`, `GOEXE`. Prefixes refused: `LD_`, `DYLD_`, `SSH_`, `GH_`,
  `GITHUB_`, `GIT_`, `AWS_`, `AZURE_`, `GOOGLE_`, `OFFLOAD_`. Names containing `TOKEN`,
  `SECRET`, `PASSWORD`, `PASSWD`, `CREDENTIAL`, `PRIVATE` or `KEY` are refused too (by
  name only, never by value). The host runs with `GOTOOLCHAIN=local`, its own module
  cache, and the checksum database on.
- Text from the remote side that the client prints itself has ESC and C1 control
  characters removed. The remote command's own stdout and stderr are passed through raw,
  like `ssh -T`, so use only hosts you trust.
- Each run lives in its own directory under `~/.cache/offload`, removed at the end; the
  agent's garbage collector also bounds unused blobs and the module and fuzz caches.

## Limits of v0.2.0 {#limits}

No `go.work`, no `replace` to a path outside the repository, no symlinks, no
`-coverprofile` or absolute local paths in arguments, no ssh connection multiplexing,
linux/amd64 hosts only.
