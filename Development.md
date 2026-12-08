# Development

This page covers compiling, testing, and benchmarking the `etr` codebase.

## Prerequisites

To compile and run all tests locally, you need:
- The Rust toolchain (`rustup.rs`)
- `just` (command runner)
- `tmux` (required for local end-to-end tests)
- OpenSSH client/server with passwordless login to `localhost` configured (required for E2E tests)
- `mandown` (for `just man` — `cargo install mandown`)

## Building

```bash
# Debug build
cargo build

# Release build
cargo build --release
```

## Running Tests

We maintain a comprehensive suite of static checks, unit tests, and automated end-to-end tests:

```bash
# Run formatting and clippy lints. Since 0.9.0 this also runs standard-check,
# man-check (are the committed man pages current?) and packaging-check; since
# 0.10.3, text-check (control bytes and carriage returns in tracked text). Since
# 0.10.8 man-check also rebuilds from HEAD's own sources and version, so a commit
# made without staging man/ fails even though the worktree copy is current. Since
# 0.10.10, wip-check (WIP.md is gitignored, so nothing else can reach it).
just check

# The two byte-level text guards, separately. LF is the base model for every
# non-binary file in the tree.
just text-check       # tracked text: no control bytes, no carriage returns
just wip-check        # WIP.md: reset_wip.py's own self-test, and WIP.md is LF

# Run unit and integration tests (189 tests, incl. tests/session_timeouts.rs and tools/stress)
just test

# Run local end-to-end session and reconnect tests (launches etr in tmux)
just e2e-local

# Run local end-to-end tests for -L port forwarding (TCP + UDP, IPv4 + IPv6, reconnect)
just e2e-forward-local

# Run local end-to-end tests for -R port forwarding (TCP + UDP, IPv4 + IPv6, reconnect)
just e2e-reverse-local

# Run local end-to-end test for --env variable forwarding
just e2e-env-local

# Run local end-to-end tests for remote command execution (etr host 'command')
# Part 1: sentinel echo + clean exit; Part 2: fast-exit regression (must not hang);
# Part 3: output survives redirected stdin; Part 4: a stdin-reading command sees EOF;
# Part 5/6: runs with no controlling terminal / refuses an interactive session there;
# Part 7: SIGTERM tears the server down instead of waiting for the remote command
just e2e-cmd-local

# Run local end-to-end tests for the -4/-6 address-family preference
# Part 1/2: -4 and -6 change the family actually connected over;
# Part 3: -6 against an IPv4-only target falls back instead of failing
just e2e-family-local

# Regression test: concurrent UDP senders through -L (v0.4.9 per-sender routing)
just e2e-udp-concurrent

# Run local end-to-end test for forwarded timeouts, SIGUSR1 immunity/reaping, --list, and --clean
just e2e-timeouts-local

# Run throughput/memory stress tests
just stress-local

# Sweep the offered UDP rate to find the sustainable one (see the warning below)
just stress-udp-rate
```

> All local E2E, throughput, and stress recipes build from the checkout (`just build` / `just build-release`) and invoke `./target/{debug,release}/etr --server-path ./target/{debug,release}/etrs` rather than running `just install`, so `~/.cargo/bin` and existing user installations stay untouched.

### Measuring throughput properly (one-way)

```bash
just throughput-local              # through a -L forward vs the raw loopback path
just throughput-remote HOST        # same, against a remote host over the real network
THROUGHPUT_SECS=30 just throughput-local
```

**Use these, not the stress recipes, for any question of the form "how fast is etr".**
`stress-local` and `stress-udp-rate` drive *echo* workloads: every byte crosses the link twice
and the number reported is offered load, not goodput. They are not comparable to `iperf3` or
`nuttcp`, and comparing them anyway produced a real wrong answer here — etr's echo figure was
read as "29% of the path" when measured one-way it was **97%**.

Both recipes always print the baseline next to etr, because a throughput number alone cannot
say whether etr or the network is the limit.

Measured on this fleet (2026-09-14):

| path | RTT | raw single-stream TCP | via etr |
|---|---|---|---|
| wifi → wired, 12.4 ms | 12.4 ms | 126.7 Mb/s | 122.9 Mb/s (97%) |
| wired → wired, 10.5 ms | 10.5 ms | 274.0 Mb/s | 504.9 Mb/s (184%) |

**184% is not etr beating the network.** The baseline is one untuned TCP stream, and QUIC's
loss recovery genuinely beats that on a lossy path — nuttcp measured the same link at 670 Mb/s
with 395 retransmits. Treat the baseline as a floor, not a capacity; for capacity use
iperf3/nuttcp with parallel streams.

`throughput-remote` stages two helpers into the remote's `/tmp` and removes them afterwards;
the host's own installed etr is never touched. It **builds its own portable helpers** because a
developer config with `-C target-cpu=native` yields binaries that SIGILL on a different CPU —
and the stress helper survives startup, failing only once data flows, so a version probe misses
it. Override the baseline with `ETR_REMOTE_RUSTFLAGS` if a host needs something older.

### Reading throughput numbers from these recipes

**Do not quote a single figure from `stress-local` as "the throughput".** Until 0.9.2 its UDP
pump slept 1 ms between sends, so it offered at most ~1000 datagrams/s — about 11 Mb/s at 1400
bytes, before etr was involved at all. The ~9 Mb/s it reported was that timer, and it was
recorded in the project notes for several releases as a protobuf encoding limit. It was not:
the encode path costs ~53 ns per datagram, a ceiling three orders of magnitude higher.

UDP has no flow control, so one offered rate tells you almost nothing:

- pace the pump too slowly and you measure the pacer;
- pump flat out and you measure buffer overrun — on loopback that offers >1 Gb/s and delivers
  almost none of it.

`just stress-udp-rate` sweeps the rate and prints delivered vs offered at each step. **Read the
knee**: the fastest row whose loss is still near zero. Since 0.10.15 `stress_tool` uses a
deadline-advancing busy-wait pacer (`Pacer`, spinning inside 250 µs) so sub-100 µs intervals are
not clamped by `thread::sleep`'s ~100 µs timer slack. Measured on Fedora 44 loopback (`arrakis`),
etr sustains **~112 Mb/s echo goodput at 0.0–0.1% loss** (`100 µs` step = ~224 Mb/s combined
bidirectional tunnel payload, since every echo datagram crosses the tunnel twice), begins dropping
at `75 µs` (`149 Mb/s` offered, `133 Mb/s` delivered, `10.8%` loss), and asymptotes at
**~205–217 Mb/s echo goodput** (`~410–434 Mb/s` bidirectional tunnel payload) flat out.

A pump that stops early is now reported as `DIED AFTER 0.41s of 30s -- NOT a throughput
measurement`, and the pump prints the reason to stderr. Before 0.9.3 it printed a Mb/s figure
computed over a near-zero interval instead, which is where this project's older TCP throughput
numbers came from.

### If a forward tears down the whole session

Fixed in 0.9.3, and worth knowing because the symptom is confusing: a sustained forward used to
kill the entire QUIC connection — every other forward and the interactive shell — with

```
ConnectionClose { error_code: INTERNAL_ERROR, reason: "too many gaps in stream buffer" }
```

"Gaps" implies packet loss; there was none (the kernel's UDP drop counters never moved). The
cause was `stream_receive_window`: a relay blocked writing to TCP stops draining its QUIC
stream, quinn buffers up to that window as one chunk per frame, and past 1024 chunks it aborts
the connection. At 4 MB that is ~3500 chunks. It is now 512 KB, and a unit test asserts the
relationship so it cannot be raised back by accident.

**The upstream half is fixed and the window is back to 4 MB (0.9.4).** The defect was
[quinn-rs/quinn#2809](https://github.com/quinn-rs/quinn/issues/2809) — confirmed a regression by
the quinn maintainers — where `defragment()` left contiguous buffers as separate entries and the
guard counted retained buffers rather than genuine gaps, so a stream with *no actual gaps*
tripped the limit. The fix ([#2814](https://github.com/quinn-rs/quinn/pull/2814)) shipped in
**quinn-proto 0.11.18 / quinn 0.11.12** on 2026-09-14.

`defragment()` now keeps a chunk separate only when it is at least `buffered / MAX_CHUNKS` bytes
and coalesces the rest, so the retained count is self-limiting and no longer scales with the
window. etr requires `quinn = "0.11.12"` in `Cargo.toml` — **cargo cannot resolve a vulnerable
pair at all**, which is the guard. If you are packaging etr, do not relax that floor.

`etrs` now logs the QUIC close reason, so if you ever see an unexplained disconnect, check
`~/.local/state/etr/etrs.log` for `reason=` before anything else.

## Cleaning up

Two separate recipes, deliberately kept apart:

```bash
just clean          # build artifacts only -- never touches a running process
just clean-procs    # leftover test processes and tmux sessions, after confirming
```

`just clean` removes `target/`, `tools/stress/target/` (a separate crate, so the root
`cargo clean` never reaches it) and the `etrs_fwd.json.gz` profile capture. (Before 0.9.0 it
also removed `man/build/`; the rendered man pages are now tracked at `man/etr.1` and
`man/etrs.1`, so there is no build directory to clean.)

`just clean-procs` handles the other half. It lists every `etrs` and `stress_tool` process
you own and every tmux session matching `etr_*`, **then asks before killing anything** —
because an abandoned test server and the server hosting a live remote session look identical
to `pkill`, but not to a human reading start times. Answer with `CLEAN_CONFIRM=y` from a
script. It sends `SIGTERM` first and escalates to `SIGKILL` for anything still alive.

The **e2e recipes** follow the same rule as of 0.7.8: each snapshots the matching pids before
it starts anything and reaps only what appeared since, so running the test suite never
touches a live session. Matching by process name cannot tell a leftover from somebody's real
session; a pid that did not exist a moment ago can only belong to the test.

> Until 0.7.7, `just clean` began with `pkill -x etrs` — so clearing build output silently
> killed every `etr` session on the machine, including live remote ones. The e2e recipes and
> `stress-local` carried the same `pkill` until 0.7.8. If you are on an older version, be
> aware of that before running either on a box you are working on remotely.

## Installing

```bash
just install              # release binaries + man pages + completions, from this checkout
just install-tag 0.7.1    # a released tag instead -- all three artefacts FROM that tag
```

`just install` installs **both binaries in release mode** together with the man pages and
completions. The dependency chain is the point: `cargo install` alone replaces only the
binaries, leaving man pages and completions at whatever version last ran their recipe.

*Changed in v0.10.7 (template v6):* `just install` installs the **committed** `man/etr.1` and
`man/etrs.1` rather than rebuilding them first, so it no longer needs `mandown`. The rebuild dated
from when the pages lived in a gitignored `man/build/`; they have been tracked since v0.9.0 and
`man-check` refuses a stale one. If you edited a page's Markdown source, run `just man` yourself.

*Changed in v0.7.1:* `install` previously installed the **debug** binaries and no completions,
and a separate `install-release` existed. That recipe is gone -- `install` now does what it
says.

`just install-tag` is for installing a release. It makes the three artefacts agree, which a
hand-typed `cargo install --git --tag` does not: binaries from the tag, completions generated
by **the installed binary** so they cannot disagree with its CLI, and man pages read from the
tag. For a tag from before v0.9.0, when the pages were still gitignored, the man-page step reports
"not tracked at that tag" and leaves existing pages alone -- the binaries and completions still
install. From v0.9.0 on the pages are in the tag and install normally.

## Installing Shell Completions

`just install-completions` generates and installs tab-completions for both `etr` and `etrs`
for all six supported shells. It is run automatically by `just install`.

| Shell | Installed path | Loaded automatically? |
|-------|---------------|-------------|
| bash | `$XDG_DATA_HOME/bash-completion/completions/` | Yes (bash-completion ≥ 2.x) |
| zsh | `$XDG_DATA_HOME/zsh/site-functions/` | **Usually NOT -- checked at install time** |
| fish | `$XDG_CONFIG_HOME/fish/completions/` | Yes |
| elvish | `$XDG_CONFIG_HOME/elvish/lib/` | Needs `eval (slurp < …)` in `rc.elv` |
| nushell | `$XDG_CONFIG_HOME/nushell/autoload/` — but `%APPDATA%\nushell\autoload` on Windows | Yes |
| powershell | `$XDG_CONFIG_HOME/powershell/` | Needs `. …` in `$PROFILE`; **NOT active on Windows** |

Three of those rows were wrong before v0.7.1 and are worth reading:

- **zsh is checked, not assumed.** zsh reads completion functions **only** from directories
  named in `fpath`, and `site-functions` is not on it by default on any distribution -- the
  table used to claim otherwise. The installer now asks an *interactive* zsh and, if the
  directory is missing, prints the exact `fpath+=(…)` line to add. It must be interactive: a
  non-interactive zsh sources neither `.zshrc` nor anything it includes, so it reports the
  built-in default and gets the answer wrong just as confidently.
- **nushell's directory is `autoload`, not `completions`** -- and on Windows
  `$nu.user-autoload-dirs` is exactly `%APPDATA%\nushell\autoload`, one entry. nushell there never
  reads the XDG path, so until v0.7.1 the file was written where nothing would ever load it and
  the recipe reported success anyway.
- **PowerShell on Windows** loads `$PROFILE`, which lives under `Documents\PowerShell` and can be
  moved by OneDrive redirection. The file is still written to the XDG path but is now reported
  as `NOT ACTIVE` there rather than implying it will be read.

**It takes a command NAME, never a path** (v0.8.1). Passing a path made the helper write the
completion script *over the binary it was asked to read*: the output path is
`directory / pattern.format(bin=binary)`, and `Path("/dest") / "/abs/path"` discards the left
operand, so an absolute argument relocated every write onto the path itself. `--from-path` runs
`[binary]`, so a path *worked for the read* and only broke the write -- generation succeeded and
then destroyed its own input, exit 0. It is now refused before any file is written. Use
`just install-completions`, or `python3 scripts/install_completions.py etr etrs --from-path`.

**A shell whose generation fails now fails the whole recipe** rather than being logged and
skipped under a success message.

### The cross-repo standard

`scripts/install_completions.py`, `scripts/install_man.py`, `scripts/gate_conformance.py` and
`templates/justfile-common.just` are vendored **byte-identically** across `etr`, `retch`,
`rusticprofile` and `dog`. The `Justfile` carries the shared recipes between `# >>> COMMON (template v6)` and
`# <<< COMMON`, with project facts (`BINS`, `MAN_PAGES`) in a `PROJECT` header above -- etr is the
two-binary case that shape exists for.

Python rather than shell recipes is what makes them work here: a `bash` shebang recipe cannot run
on Windows without `cygpath`, which is the "just recipes unusable from native Windows shells" gap
this closes.

**v4 exists because that last paragraph was not true of this repo.** Until v0.10.4 `etr`'s own
`standard-check` was a `#!/usr/bin/env bash` recipe -- the exact shape the sentence above says
cannot run on Windows -- while `retch` ran four plain `@"{{PY}}"` lines. All three repos declared
`template v3` regardless, each agreeing with itself, so the marker could not tell them apart.

It was settled in retch's favour even though `etr` and `rusticprofile` were the majority, because
what decides it is which recipes each repo's `check` actually depends on:

| repo | `check` dependencies that are shell-free |
|---|---|
| **retch** | **7 of 7** |
| **etr** | **7 of 7** (since v0.10.12; was 2 of 6 in v0.10.4) |
| `rusticprofile` | 2 of 4 |

So **`standard-check` has no shebang**, in all three. Dropping `set -euo pipefail` with it costs
nothing, and that was measured rather than assumed: `just` aborts a plain recipe on the first
failing line, propagates the exit code, and does not run the remaining lines. No line contains a
pipe, so `pipefail` was inert.

Since v0.10.12, `man-check` (and `man`, via `scripts/man_pages.py`), `packaging-check` and
`text-check` are plain `"{{PY}}"` recipes too (joining `wip-check`, added in v0.10.10), so all
seven of `etr`'s `just check` targets are shell-free.

## `wip-check` — the one file git cannot protect

`.gitattributes` pins `* text=auto eol=lf` for the whole tree, and `text-check` refuses a carriage
return in tracked text. Both work **through git**, and `git ls-files` never offers a gitignored
path — so `WIP.md`, the Syncthing-synced cross-machine handoff file, has no automatic protection
at all, while `scripts/reset_wip.py` rewrites it on every `just merge-pr`. It is the file most
likely to pick up the wrong bytes and least likely to be noticed doing it.

`just wip-check` supplies the missing guarantee, in two halves:

- `reset_wip.py --self-test` is about the **code**: it regenerates only the `BEGIN`/`END`
  `merge-pr` state block, refuses when markers are duplicated, unpaired or out of order, and
  round-trips CRLF *and* LF unchanged.
- `reset_wip.py --check-endings` is about the **file** as it stands on this machine. An absent
  `WIP.md` passes — it is per-machine and untracked, so a fresh clone and CI legitimately have
  none.

The rewrite deliberately **preserves** whatever terminator it finds rather than hardcoding LF.
`read_text()`/`write_text()` translate silently, so a hardcoded terminator would convert a file as
a *side effect of a merge* — which is the accident the sibling repo `retch` shipped in its
v0.17.12, pointing the other way. Keeping the conversion out of the merge path and asserting the
decision in a guard puts it somewhere a reader can see it.

Counting **bytes** rather than reaching for `grep -c $'\r'` is also deliberate: from an agent
shell that idiom returns the file's line count wearing a carriage-return costume. `git ls-files
--eol` (`i/lf w/crlf`) is the oracle for tracked files.

**`just standard-check` runs the helpers' own `--self-test`, and `just check` depends on it.** It
is not a text diff -- three separate repositories cannot diff each other's files, and a diff would
pass happily on a repo that never adopted the standard.

It also runs `scripts/gate_conformance.py` against the justfile, which asserts that the guards in
`pr`, `open-pr` and `merge-pr` are still present -- **with comments stripped first**, so a comment
explaining a guard cannot satisfy the check for a recipe that has lost it. This is a *structural*
check: it proves a guard exists, not that it works. The install helpers are pure functions their
self-test can call, whereas these recipes run the suite, push branches and merge PRs, so actually
executing them from `check` would be slow and occasionally destructive.

## Running Benchmarks

We use `criterion` to benchmark core performance-sensitive areas of the codebase, including TLS certificate generation, connection handshakes, round-trip latency, and throughput.

```bash
# Run the benchmark suite
just bench
```

## CI and Releases

`.github/workflows/ci.yml` runs on every PR and push to `main`/`feature/**`/`fix/**`/`chore/**`.
Its build/test matrix intentionally mirrors `release.yml`'s target matrix, so an
architecture-specific breakage is caught on a PR rather than only surfacing when a
release tag is pushed:
- Formatting + Clippy lints on `ubuntu-latest`, `ubuntu-24.04-arm`, and `windows-latest`.
- Offline repository guards (`standard-check`, `man-check`, `packaging-check`, `text-check`, and `wip-check`) in the `checks` job.
- The test suite on `ubuntu-latest`, `ubuntu-24.04-arm`, `macos-latest`, and `windows-latest`.
- A `cross-build-check` job that builds (but can't test-run, for lack of an ARM64 Windows
  CI runner) the `etr` client for `aarch64-pc-windows-msvc`, matching release's
  `windows-aarch64` cross-compile.

`.github/workflows/security.yml` runs `cargo audit` on every PR, push to `main`, and on a weekly Sunday schedule (`0 6 * * 0`).

`.github/workflows/packaging.yml` validates the rendered packaging definitions (`namcap` in an Arch Linux container, COPR SRPM build in Fedora + Mock, RPM build on `almalinux:9` + `rpmlint`/SELinux `matchpathcon` install check on `fedora:latest`, DEB build + `lintian`/install check on `ubuntu:22.04`, and `brew audit` on `macos-latest`).

`.github/workflows/release.yml` runs on `v*` tags (and `workflow_dispatch`) and publishes prebuilt binaries plus native `.rpm` (`almalinux:9`, glibc 2.34+, `--define 'dist %{nil}'`) and `.deb` (`ubuntu:22.04`, glibc 2.35+) packages:

| Target | Runner | Binaries / Packages |
|--------|--------|---------------------|
| `linux-x86_64` | `ubuntu-latest` (`fedora:latest` container) | `etr`, `etrs` tarball |
| `linux-aarch64` | `ubuntu-24.04-arm` (native, `fedora:latest` container) | `etr`, `etrs` tarball |
| `macos-aarch64` | `macos-latest` | `etr`, `etrs` tarball |
| `windows-x86_64` | `windows-latest` | `etr` only tarball |
| `windows-aarch64` | `windows-latest`, cross-compiled to `aarch64-pc-windows-msvc` | `etr` only tarball |
| `rpm-x86_64` / `rpm-aarch64` | `ubuntu-latest` / `ubuntu-24.04-arm` (`almalinux:9`) | `etr-<version>-1.<arch>.rpm` |
| `deb-amd64` / `deb-arm64` | `ubuntu-latest` / `ubuntu-24.04-arm` (`ubuntu:22.04`) | `etr_<version>-1_<arch>.deb` |

`etrs` (the server) is Unix-only by design — it daemonizes itself via `fork`/`setsid` —
so Windows release assets ship the `etr` client only.

Another job, `extras`, publishes one **architecture-independent** asset,
`etr-extras.tar.gz`, carrying both man pages and bash/zsh/fish/nushell completions for both
binaries. It exists for the AUR package: `etr-terminal-bin` is a `-bin` package with no
source tree, and generating completions by running the downloaded binary would break
whenever the build host's architecture differs from the target's. With the asset, the
PKGBUILD installs files and executes nothing.

Completions are architecture-independent because clap derives them from the CLI
definition — and the job *proves* that rather than assuming it: both Linux runners
generate a set natively and the job fails if they differ by a byte. The man pages are the
committed `man/etr.1` and `man/etrs.1`, installed as-is and never regenerated with
mandown, the same rule the COPR spec and Homebrew formula follow.

`ci.yml` Linux jobs explicitly `apt-get install libutempter0` and `release.yml` Linux
jobs build inside `fedora:latest` containers with `dnf install -y libutempter-devel`
rather than relying on `libutempter` being preinstalled — the `x86_64` Ubuntu runner image
happened to have it, but `ubuntu-24.04-arm` didn't, which broke the first `linux-aarch64`
release build (`build.rs` also hardcoded the `x86_64-linux-gnu` multiarch path when
locating the library; it now scans all `/usr/lib/*/` directories instead).

## Opening a Pull Request

Before opening a PR — and before each subsequent push to an open PR — run the
automated Pre-PR gate:

```bash
just pr
```

This checks you're on a feature branch (not `main`), that `Cargo.toml`'s version has
been bumped past the last tag, that `NOTES.md`'s "Current state" header matches, builds
the man pages, verifies `Cargo.lock` is committed, runs `just check` and `cargo test`,
then prints a manual checklist (CLI `--help`, config docs, `PROTOCOL.md`, `README.md`,
`NOTES.md`, `WIP.md`, wiki) that you confirm before it reports the gate passed. See
[AGENTS.md](https://github.com/l1a/etr/blob/main/AGENTS.md) in the main repo for the
full checklist this automates.

**`NOTES.md` is not a changelog, and `WIP.md` is not a session log.** Both held one until
0.10.10 — `NOTES.md` ~2,060 lines of per-release entries reaching back to v0.4.6, which buried
everything load-bearing. History lives in `git log` and the
[releases](https://github.com/l1a/etr/releases); this wiki carries the user-facing
documentation. `NOTES.md` now keeps architecture, current state, live gaps and a "Hard-won
lessons" section — add to it when a change leaves behind a *rule*, and write a good commit
message when it would only say what changed. `WIP.md` carries work **in flight** only. Finished
backlog items are deleted rather than struck through.

The confirmation accepts `PR_CONFIRM=y`, an interactive terminal, or piped input under a
ten-second bound, so the gate can be answered from a script, a CI job or an agent. This is
**not** a bypass: every path still requires an explicit `y`. It widens *who can answer*, not
*what counts as an answer* — the previous bare `read` blocked forever on a stdin nobody was
holding, which reads as the gate rejecting the change rather than as a question nobody heard.

Then open the PR through the gated recipe rather than calling `gh` directly:

```bash
just open-pr
```

It runs `just pr` first and only then `gh pr create`, and it pushes the branch when it has no
upstream — otherwise `gh pr create` would have no remote branch to open from and would fail
*after* the gate printed "Gate passed". It pushes **only** in that case; doing so
unconditionally would silently publish existing commits.

Install the repository's git hooks once per clone:

```bash
just install-hooks
```

This installs `scripts/hooks/pre-push`, which runs the gate before a push. It backs up any
existing hook rather than clobbering it, and asks `git rev-parse --git-path hooks` instead of
assuming `.git/hooks` (wrong in a worktree or submodule). The hook skips on `GIT_NO_CHECK=1`
and exits 0 when `just` is absent — refusing a push for someone without the toolchain would
make the repo unusable rather than safer.

After a PR is merged, run:

```bash
just merge-pr
```

This squash-merges via `gh`, switches to `main`, pulls, deletes the local feature
branch, and resets `WIP.md` for the next session.

It refuses to merge in three cases, not one: a **failing** check, checks **still running**
(rather than racing them), and an **empty** status rollup — because "nothing ran" is not
"everything passed", and a single failure arm cannot tell those apart. `gh pr merge` will
happily merge a red PR when the repository has no branch protection, so this recipe is the
gate. The empty case is compared as a **string** rather than through `jq -e length`: `gh --jq`
is gh's built-in jq, while an external `jq` is not on a default Windows PATH, and a gate that
silently degrades where its dependency is missing is the thing being fixed.

## Packaging

etr publishes to GitHub releases (binary tarballs, `.rpm`, and `.deb`), crates.io, the AUR, COPR and a Homebrew tap (plus Scoop for Windows).
All of the packaging lives under `packaging/` (with `.deb` assembly in `scripts/build_deb.py`), and `just check` guards it offline.

```bash
just packaging-check            # sentinels intact, every channel agrees with metadata.toml
just copr-render                # what COPR will be handed, without rpm tooling installed
just github-metadata --dry-run  # About-box text vs packaging/metadata.toml
```

The `packaging/` directory holds templates for crates.io (`Cargo.toml`), the AUR (`packaging/aur/`), COPR (`packaging/copr/`), Debian (`packaging/deb/`), and Homebrew (`packaging/homebrew/`), and `packaging-check` also guards `packaging/deb/control.in` sentinels and payload/metadata parity.

### The one rule

**Never write a version or a checksum into a packaging file.** Every template carries
`@VERSION@` / `@SHA…@` sentinels, and `scripts/render_packaging.py` substitutes them at
publish time from the tag being released. Nothing in the repository records a release.

That is not a style preference. Five channels each restating the same version and checksum is
five chances to get one wrong, and the sibling project `retch` paid for it: its AUR PKGBUILD
sat **eleven releases** out of date while every CI run stayed green. A stale checksum cannot
be committed here because no checksum is committed, so `packaging-check` only has to assert
that the sentinels are still present — and the renderer refuses to write a file in which one
survived.

### Changing the description or licence

Edit `packaging/metadata.toml` and nothing else first, then bring each channel's copy into
line until `just packaging-check` passes. It is the single source of truth for crates.io, the
AUR, COPR, Homebrew and the GitHub About box. Two summary fields exist because two channels
enforce a length: `brew audit` caps `desc` at 80 characters (and rejects a leading article, a
trailing full stop and the formula's own name), while rpmlint reports `summary-too-long`
above 79.

### Man pages are tracked

`just man` renders `man/etr.1` and `man/etrs.1` and **both are committed**. A GitHub tag
tarball contains only tracked files, and the COPR spec and Homebrew formula each install a
man page out of that tarball — so while the pages lived in a gitignored `man/build/` neither
channel could ship one.

The `.TH` line embeds the version, so *every* version bump changes both files. `just
man-check` runs inside `just check` and fails on a stale page, which makes that impossible to
forget quietly.

### Releasing

The tag is the event: pushing it starts both `release.yml` (GitHub assets) and `copr.yml`
(the COPR rebuild). The other three channels are pushed from a workstation afterwards,
because two of them consume the GitHub release assets.

```bash
git tag v0.9.0 && git push origin v0.9.0
# wait for release.yml to finish, then:
just publish        # crates.io -> AUR -> Homebrew
```

`just publish` **refuses unless `HEAD` is the tag naming the version in `Cargo.toml`**. A
crates.io version can be yanked but never deleted, and a clean working tree is not the same
check — `retch` came one command from publishing an untagged version with a perfectly clean
tree that simply named a release nobody had made.

The AUR and Homebrew legs confirm before they push, and take their answers from `AUR_CONFIRM` / `BREW_CONFIRM`, an
interactive terminal, or piped input — the same three paths as `PR_CONFIRM` and
`CLEAN_CONFIRM`. **Since 0.10.3 all accept `y`**, and since 0.10.9 the Homebrew prompt
says so (`Publish to the tap? [y/N]`) instead of still asking you to type `yes`. Until 0.10.3 this one alone required
the literal `yes`, and `BREW_CONFIRM=y` aborted the publish *after* crates.io and the AUR had
already published, leaving a partially-released version. If you ever meet that state, re-run
the single leg (`just aur-publish <version>` or `just brew-publish <version>`) rather than `just publish`, which would start
again from crates.io.
