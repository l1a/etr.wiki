# etr

<img src="etr-logo-256.png" alt="etr logo" width="128" height="128">

**etr** is a Rust reimplementation of [Eternal Terminal](https://eternalterminal.dev/) (et) — a remote shell that automatically reconnects without interrupting your session.

## Vibe coded

This project is entirely vibe coded — every line was written by AI (Claude and Gemini) with a human directing at a high level. The code compiles, the tests pass, and the tool works.

The networking and systems design is the part that has had experienced human direction. **What the project has not had is review by working programmers or by cryptographers** — and those are exactly the two kinds of scrutiny it would benefit from most:

- **Modern Rust programmers.** Idiomatic style, API design, async/concurrency correctness, error handling — the things a practising engineer spots immediately and an AI happily reproduces from a plausible pattern.
- **Encryption and protocol-security experts.** etr deliberately uses standard TLS 1.3 via QUIC (`X25519MLKEM768` hybrid post-quantum key exchange via `aws-lc-rs`, with classical ECDHE fallback) rather than bespoke crypto, but the surrounding design still deserves expert eyes: the SSH-bootstrapped certificate pinning, the session passkey handling, replay and reconnect semantics, and whether ephemeral TLS certificate signatures (`ECDSA P-384`) or CNSA 2.0 options (`ML-KEM-1024`) warrant bootstrap negotiation.

If you spot something wrong, fragile, or just un-idiomatic, please open an issue or a PR — your expertise is exactly what this project needs.

---

## What is Eternal Terminal?

Eternal Terminal was created by Jason (Jez) Gao and the et contributors as an answer to a simple frustration: SSH sessions die when your network hiccups, your laptop sleeps, or you switch Wi-Fi. ET keeps the remote shell alive and reconnects transparently, so your work never gets interrupted.

etr is a from-scratch Rust reimplementation of that idea, with a mosh-like bootstrap model (no pre-running daemon needed), [QUIC](https://www.rfc-editor.org/rfc/rfc9000) transport, and TLS 1.3 security. Full credit to the original ET project and its authors for the concept and inspiration — go give their repo a star: https://github.com/MisterTea/EternalTerminal

---

## Wiki pages

| Page | What it covers |
|------|---------------|
| [[Getting Started]] | Install, connect, prerequisites |
| [[How It Works]] | Architecture, connection lifecycle, reconnect |
| [[Configuration]] | Verbosity, server path, SSH port, port forwarding, shell completions |
| [[Cryptography]] | QUIC/TLS 1.3, certificate pinning |
| [[Troubleshooting]] | Common problems and fixes |
| [[Compared to et and mosh]] | How etr differs from the original tools |
| [[Development]] | Building, running tests, running benchmarks |

---

## Quick start

```bash
cargo install etr
etr user@host
```

That's it. No server daemon to pre-install or configure.

Also available from [GitHub Releases](https://github.com/l1a/etr/releases) (`.rpm`, `.deb`, and tarballs), the [AUR](https://aur.archlinux.org/packages/etr-terminal-bin)
(`etr-terminal-bin`), COPR (`sudo dnf copr enable kentobias/etr`), Homebrew
(`brew install l1a/etr/etr`), and Scoop (`scoop install l1a/etr`) — see [[Getting Started]].
