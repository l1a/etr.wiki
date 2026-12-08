# Getting Started

## Prerequisites

- Rust toolchain on both client and server (`rustup.rs`)
- SSH access to the remote host (passwordless recommended)
- `etrs` in PATH on the remote host — installed automatically alongside `etr` via `cargo install`

### Windows

The `etr` client builds and runs on Windows — interactive sessions and `-L`/`-R` port
forwarding both work. `etrs` (the server) is Unix-only (it daemonizes itself via
`fork`/`setsid`), so it must run on a Linux or macOS host; connect to it from Windows
with the `etr` client over SSH, same as any other host. X11 forwarding (`-X`/`-Y`) is
not supported on Windows.

Run `etr` from a native console (PowerShell or Windows Terminal), not Git Bash/mintty —
those don't present a real Win32 console, so `crossterm`'s raw-mode terminal output
won't render correctly.

## Install

```bash
cargo install etr
```

This installs two binaries to `~/.cargo/bin`:

- **`etr`** — the client you run locally
- **`etrs`** — the server binary that `etr` starts on the remote host via SSH

The remote host needs `etrs` in its PATH. If the remote also has Rust installed, run `cargo install etr` there too. Otherwise copy the `etrs` binary manually and ensure it's in PATH for SSH sessions (add `~/.cargo/bin` to PATH in `~/.bashrc` or `~/.zshrc`).

### Arch Linux (AUR)

Prebuilt binaries (x86_64 and aarch64) are packaged as [`etr-terminal-bin`](https://aur.archlinux.org/packages/etr-terminal-bin):

```bash
paru -S etr-terminal-bin   # or: yay -S etr-terminal-bin
```

This installs both `etr` and `etrs` to `/usr/bin`. Note: the AUR packages named `etr` and `etr-bin` are an unrelated ECMP-traceroute tool that also installs `/usr/bin/etr` — `etr-terminal-bin` conflicts with them, so only one can be installed at a time.

This is a **binary** package built from the GitHub release assets. It installs both man pages and bash/zsh/fish/nushell completions, taken from an arch-independent `etr-extras.tar.gz` release asset — so it ships the same core CLI artefacts as the `.rpm`, `.deb`, COPR, and Homebrew packages. (Before 0.10.2 it installed the binaries only.)

### Fedora (COPR)

Available since 0.9.0:

```bash
sudo dnf copr enable kentobias/etr
sudo dnf install etr
```

Builds are provided for Fedora 44 and 45 on `x86_64` and `aarch64`. Installs both binaries, both man pages (`man etr`, `man etrs`), bash/zsh/fish/nushell completions, hicolor icons, and `/usr/share/doc/etr/examples/etr.desktop`.

### RPM (Fedora, RHEL 9+, AlmaLinux, Rocky Linux)

Prebuilt `.rpm` packages (`x86_64` and `aarch64`, built on AlmaLinux 9 for glibc 2.34+) are attached to [GitHub Releases](https://github.com/l1a/etr/releases):

```bash
sudo dnf install ./etr-<version>-1.<arch>.rpm
```

Installs both binaries, both man pages, bash/zsh/fish/nushell completions, hicolor icons, and the example desktop file (`/usr/share/doc/etr/examples/etr.desktop`).

### Debian / Ubuntu (.deb)

Prebuilt `.deb` packages (`amd64` and `arm64`, built on Ubuntu 22.04 for glibc 2.35+) are attached to [GitHub Releases](https://github.com/l1a/etr/releases):

```bash
sudo apt install ./etr_<version>-1_<arch>.deb
```

Installs both binaries, both man pages, bash/zsh/fish/nushell completions, hicolor icons, and `/usr/share/doc/etr/examples/etr.desktop`.

### macOS and Linux (Homebrew)

Available since 0.9.0:

```bash
brew install l1a/etr/etr
```

A source build, so Homebrew installs the Rust toolchain as a build-time dependency the first time — expect the first install to take a few minutes. Both `etr` and `etrs` are installed, along with man pages and completions.

It is a tap rather than homebrew-core: core has notability requirements the project does not meet yet, and a tap needs no approval.

### Windows (Scoop)

Available since 0.10.24:

```powershell
scoop bucket add l1a https://github.com/l1a/scoop-etr
scoop install l1a/etr
```

Installs the prebuilt Windows `etr.exe` client binary (for x86_64 or ARM64). Remember that `etrs` (the server) is Unix-only, so it must be installed on the remote Linux or macOS host.

### Which install method?

| Situation | Use |
|---|---|
| Any platform with a Rust toolchain | `cargo install etr` |
| Arch Linux, want a prebuilt binary | `etr-terminal-bin` (AUR) |
| Fedora, want system repo updates | COPR |
| Fedora / RHEL 9+ / EL9+, want a release `.rpm` | `.rpm` from GitHub Releases |
| Debian / Ubuntu 22.04+, want a prebuilt `.deb` | `.deb` from GitHub Releases |
| macOS, or Linuxbrew | Homebrew |
| Windows, want a prebuilt `etr.exe` client | Scoop |

Whichever you choose, remember the remote host needs `etrs` too.

## Connect

```bash
etr user@host
```

`etr` will SSH to the host, start `etrs` in the background, and hand off to a persistent QUIC session. You'll see your normal shell prompt. From this point, your session survives network drops, laptop sleeps, and Wi-Fi switches.

## Run a remote command

Pass a command after the host to run it instead of an interactive shell. The client exits when the command exits.

```bash
# Run a full-screen TUI program
etr user@host btop

# Shell syntax works (pipes, redirects, env vars)
etr user@host 'distrobox -- btop'

# Multi-word commands without quoting
etr user@host ls -la /tmp
```

`LANG`, `LC_*`, `COLORTERM`, and `TERM_PROGRAM` are automatically forwarded from your local environment so TUI programs get the right locale and color depth.

## Common variations

```bash
# Non-standard SSH port
etr -s 2222 user@host

# etrs is not in PATH — specify the full path
etr --server-path /home/user/.cargo/bin/etrs user@host

# Prefer one IP family on a dual-stack host (falls back to the other if
# there is no usable address of that family)
etr -6 user@host
etr -4 user@host

# Verbose output (see connection events)
etr -v user@host

# Full packet trace for debugging
etr -vvv user@host
```

## Test on localhost

A quick sanity check before using on a remote host:

```bash
# Make sure passwordless SSH to localhost works
ssh-copy-id localhost

# Connect
etr localhost
```

## Force-disconnect escape sequence

If the server becomes unresponsive, type `~.` (tilde then dot) at the start of a line to force the client to exit immediately — the same escape as SSH and mosh.

## Detaching and reattaching

etr does not currently support detach/reattach from the CLI (the session lives as long as the `etr` process). If your `etr` process is killed without sending a clean `Disconnect`, the server keeps your shell alive for 30 minutes, and a new `etr` invocation will start a fresh session (not reattach).

## Uninstall

```bash
cargo uninstall etr
```
