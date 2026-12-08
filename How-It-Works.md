# How It Works

## Overview

etr uses SSH only for the initial bootstrap — to start the server and exchange credentials securely. All subsequent terminal I/O flows over a persistent [QUIC](https://www.rfc-editor.org/rfc/rfc9000) connection that survives network interruptions.

## Connection lifecycle

```
1. etr SSHes to the remote host and starts etrs
2. etrs generates an ephemeral self-signed TLS certificate,
   binds a random QUIC port, prints "PORT <n> CERT <fingerprint>",
   and forks into the background
3. etr reads the port and certificate fingerprint from SSH stdout; SSH closes
4. etr opens a QUIC connection to the server, pinning the received certificate
5. etr sends SessionOpen (session ID + passkey) on the control stream;
   etrs responds with SessionAccept
6. Terminal I/O flows on the PTY stream; UDP and X11 forwards flow on primary
   QUIC streams, while TCP -L/-R forwards use an auxiliary bulk-TCP QUIC
   connection on the same server UDP port when both peers support it
7. On clean disconnect, etrs exits immediately
```

### Why QUIC?

QUIC runs over UDP, so like raw UDP it isn't tied to a specific network path — etr can reconnect from a new IP or port without the OS discarding connection state. Unlike raw UDP, QUIC provides:

- **TLS 1.3 with hybrid post-quantum key exchange** built in — all data is encrypted (`X25519MLKEM768` preferred via `aws-lc-rs`, with classical fallback for older peers) with no custom crypto needed
- **Reliable ordered delivery** per stream — no dropped or reordered bytes reach the application
- **Multiplexed streams** — PTY and each port-forward run independently; a stalled forward can't block the terminal
- **Congestion control** — built in via QUIC's loss detection

### Why not mosh?

mosh is the inspiration for the bootstrap model. etr differs in a few ways:
- etr uses a proper ordered stream with replay and acknowledgement, not mosh's state-sync model
- etr uses QUIC, which gives reliable delivery, TLS 1.3, and multiplexing for free
- etr supports port forwarding (`-L`)

## The bootstrap in detail

`etr` runs:

```
ssh -p <port> [-4|-6] <host> etrs
```

(the `-4`/`-6` is passed only when `--prefer-ipv4`/`--prefer-ipv6` was given *and* the host
actually has an address of that family — see [Configuration](Configuration#ipv4--ipv6))

and writes the bootstrap lines to the SSH process's stdin:

```
SESSION_ID/PASSKEY/TERM\n
[KEY=VALUE\n ...]                # env vars — LANG, LC_*, COLORTERM, TERM_PROGRAM forwarded automatically
[ETRX11:true\n]                  # optional: request X11 forwarding
[ETRPREFER:<4|6>\n]              # optional: the client's -4/-6 preference, for the server's -L targets
[ETRRECONNECTTIMEOUT:<secs>\n]   # optional: client's requested reconnect timeout (0 = forever)
[ETRCONNECTTIMEOUT:<secs>\n]     # optional: client's requested initial connect timeout (0 = forever)
[ETRCMD:<command>\n]             # optional: run a command instead of an interactive shell
```

Every optional line really is optional, and a line the server does not recognise is
treated as an env var and then dropped for want of a `=` — so a newer client and an older
server interoperate in both directions.

`etrs` generates an ephemeral self-signed TLS certificate, binds a QUIC port, and prints `PORT <n> CERT <cert_der_hex>` to stdout, then forks:

- **Parent process**: exits immediately → SSH sees the command return and closes cleanly
- **Child process**: calls `setsid()`, redirects stdio to `/dev/null`, writes logs to `~/.local/state/etr/etrs.log`, and runs the session

`etr` reads the port and certificate from SSH stdout, then opens a QUIC connection pinning exactly that certificate. No CA or PKI is involved — this is analogous to SSH host-key trust.

## Security model

The passkey (a random 32-character string generated fresh each session) is exchanged over the SSH-encrypted bootstrap channel. Only a holder of the correct passkey can authenticate a `SessionOpen` message (verified in constant time, with 10-second handshake and control-stream timeouts). The TLS certificate, also transmitted over SSH, prevents man-in-the-middle attacks on the QUIC connection, and QUIC TLS 1.3 negotiates hybrid post-quantum key exchange (`X25519MLKEM768`, falling back to classical ECDHE for older peers). Together these provide the same security properties as SSH host-key pinning, without requiring the server to be pre-configured. On the client side, every server-initiated reverse stream (`StreamOpen`) is checked against the active `-X`/`-Y` flag and `-R` specifications before opening any local socket.

## Reconnect

Both peers send application heartbeats every 5 seconds and QUIC keep-alives every 10 seconds. If the 30-second QUIC idle timeout (or stream error) triggers:

1. `etr`'s per-connection tasks see QUIC errors and return
2. `etr` opens a new QUIC connection to the same server address
3. `etr` sends a new `SessionOpen` with the same `session_id` and `passkey`, plus its current `last_received_seq` watermarks
4. The server matches on `session_id` + `passkey`, sends `SessionAccept` with its own watermarks
5. Both sides replay any unacknowledged PTY data (seq > peer's watermark)

After SSH bootstrap, `etrs` waits up to **60 seconds** by default (`connect_timeout`, `0` = infinite) for the first authenticated `SessionOpen` before shutting down. Once at least one authenticated connection has been established, the server holds session state (shell process, PTY, stream history) for **96 hours (4 days / 345,600 seconds)** by default (`reconnect_timeout`, `0` = stay alive forever) after a disconnect. The reconnecting client may come from a different IP or port.

Each running `etrs` daemon also maintains a private `0600` metadata record under `$XDG_STATE_HOME/etr/sessions/<pid>.toml` (`0700` directory) so `etrs --list` and `etrs --clean` can inspect sessions and safely reap waiting/disconnected ones via `SIGUSR1` (which connected sessions ignore and drain).

Port-forward streams are not replayed on reconnect — they are re-opened fresh by the client. If the auxiliary bulk-TCP connection drops, the primary session stays live and `etr` reconnects the bulk channel in the background (falling back to primary for newly accepted TCP forwards while unavailable). Likewise, an authenticated non-bulk primary reconnect arriving while an earlier primary is still live cleanly supersedes the old primary (closing the old primary and any stale bulk channel immediately without waiting on the 30-second idle timeout).

## Stream layout

Every QUIC stream opened by the client begins with a 1-byte tag:

| Tag | Stream | Content |
|-----|--------|---------|
| `0x01` | Control | `SessionOpen` / `SessionAccept`, then `Heartbeat` / `TerminalResize` / `Disconnect` |
| `0x02` | PTY | Sequence-numbered raw chunks (terminal output server→client, stdin client→server) |
| `0x03` | Forward | `StreamOpen` header then raw bytes (TCP) or `UdpDatagram` envelopes (UDP) |

See [PROTOCOL.md](https://github.com/l1a/etr/blob/main/PROTOCOL.md) for the full wire format.

## Bulk-TCP QUIC isolation

Since **v0.12.0**, TCP `-L`/`-R` forwarding can be isolated onto a dedicated secondary QUIC connection on `etrs`'s same QUIC UDP port so saturated multi-gigabit TCP transfers cannot starve interactive PTY output or UDP forwards (or cause QUIC flow-control/stream-buffer errors to tear down the primary session):

1. `etrs` advertises support via `SessionAccept.supports_bulk_tcp = true` on the primary handshake.
2. When at least one TCP `-L` or `-R` forward is configured, `etr` opens a second QUIC connection to the same UDP port and pinned TLS certificate, authenticates with the active `session_id`, `passkey`, and `SessionOpen.bulk_tcp = true`, and routes TCP forward streams across it.
3. Both directions on the auxiliary connection are restricted to TCP port-forward (`0x03`) streams (`Control` after handshake, `PTY`, `X11`, and `UDP` remain on the primary connection). Older peers omit both proto3 bool fields and fall back seamlessly to single-connection multiplexing.

## UDP forwarding

Each `-L` or `-R` UDP spec uses one shared QUIC stream for all datagrams, with every `UdpDatagram` envelope carrying the originating `peer_addr` and `peer_port`. Multiple concurrent UDP senders on the same forwarded port are fully supported:

- **`-L` (local → remote)**: the server-side forwarding function maintains one ephemeral UDP socket per unique source address. Each socket has a distinct OS-assigned port, so replies from the remote target return to the correct socket and are routed back to the right local sender.
- **`-R` (remote → local)**: the client-side handler applies the same per-sender socket model toward the local target. Reply envelopes carry the original external sender's address so the server routes them to the correct remote client.

Sender sockets are evicted after 30 seconds of inactivity (and capped at 256 concurrent senders per forward stream, evicting the oldest inactive sender on overflow). Suitable for DNS, STUN, and game-protocol use cases where multiple clients share a single forwarded port.

## Login records (utmp/wtmp)

On Linux and macOS, `etrs` registers the session with the system login database (`utmp`/`utmpx`):

- **On authenticated connect**: after `SessionOpen` passkey verification succeeds, a `USER_PROCESS` entry is written to utmp/utmpx/wtmp, so the session appears in `who` and `last` with the client IP address.
- **On clean disconnect** (shell exits or client sends `Disconnect`): a `DEAD_PROCESS` entry is written to mark the session as ended.
- **On signal** (SIGTERM or SIGHUP): `etrs` writes the `DEAD_PROCESS` entry before exiting, so `who`/`last` entries are cleaned up even if the session is killed rather than ended normally.

On non-Linux platforms (e.g. macOS) the utmp calls are no-ops.

## Logs

| Process | Log location |
|---------|-------------|
| `etr` (client) | `~/.local/state/etr/etr.log` (when running interactively with `-v`) |
| `etrs` (server) | `~/.local/state/etr/etrs.log` (on the remote host) |
