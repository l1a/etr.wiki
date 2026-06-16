# Compared to et and mosh

## The original Eternal Terminal (et)

[Eternal Terminal](https://eternalterminal.dev/) by Jason (Jez) Gao and contributors is the direct inspiration for etr. ET solved the reconnecting shell problem elegantly and has been widely used in production for years. etr exists because:

- The original ET is written in C++ with a complex build system; etr is a single `cargo install`
- ET requires a pre-running daemon (`etserver`) on the server; etr starts the server on the fly like mosh
- etr adds post-quantum cryptography (ML-KEM-1024 by default)
- etr's protocol is designed to be simple enough to implement in other languages (see [PROTOCOL.md](https://github.com/l1a/etr/blob/main/PROTOCOL.md))

If you need a battle-tested, production-grade reconnecting terminal today, use the original ET. etr is newer and less proven. That said — **go give ET a star**: https://github.com/MisterTea/EternalTerminal

## mosh

[mosh](https://mosh.org/) is another reconnecting shell that also uses SSH for bootstrap and UDP for the session. Key differences:

| | mosh | etr |
|--|------|-----|
| Protocol model | State sync (roaming cursor) | Ordered stream with replay |
| Crypto | AES-128-OCB | AES-256-GCM or ChaCha20-Poly1305 |
| Post-quantum | No | Yes (default) |
| Forward secrecy | No | Yes (KEM per connection) |
| Server process | Per-session (like etr) | Per-session |
| Scrollback | No (roaming display only) | Yes (stream replay) |
| Port forwarding | No | Planned |

mosh's roaming-display model makes it very bandwidth-efficient for interactive use. etr's stream model is simpler to reason about and enables correct scrollback and replay.

## Summary

| | et | mosh | etr |
|--|----|----|-----|
| Language | C++ | C++ | Rust |
| Server model | Pre-running daemon | Per-session | Per-session |
| Crypto | AES-256-GCM | AES-128-OCB | AES-256-GCM / ChaCha20 |
| Post-quantum | No | No | Yes (default) |
| Forward secrecy | Yes | No | Yes |
| Protocol spec | Internal | Published | [PROTOCOL.md](https://github.com/l1a/etr/blob/main/PROTOCOL.md) |
| Install | Package manager | Package manager | `cargo install etr` |
