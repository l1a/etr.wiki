# Cryptography

etr's security is provided by **QUIC with TLS 1.3**, delegating all cryptography to [rustls](https://crates.io/crates/rustls) and [quinn](https://crates.io/crates/quinn). There is no custom crypto code.

## TLS 1.3 and certificate pinning

etr uses an ephemeral self-signed certificate generated fresh for each session by [rcgen](https://crates.io/crates/rcgen). The certificate is transmitted to the client over the SSH-encrypted bootstrap channel. The client pins exactly this certificate — no CA or PKI is involved. This is directly analogous to SSH host-key trust: the out-of-band channel (SSH) authenticates the key.

The TLS 1.3 cipher suite is negotiated by rustls based on platform capability. The set includes:

| Suite | Key exchange | AEAD |
|-------|-------------|------|
| `TLS_AES_256_GCM_SHA384` | `X25519MLKEM768` (fallback: `SECP384R1` / `X25519` / `SECP256R1`) | AES-256-GCM |
| `TLS_AES_128_GCM_SHA256` | `X25519MLKEM768` (fallback: `SECP384R1` / `X25519` / `SECP256R1`) | AES-128-GCM |
| `TLS_CHACHA20_POLY1305_SHA256` | `X25519MLKEM768` (fallback: `SECP384R1` / `X25519` / `SECP256R1`) | ChaCha20-Poly1305 |

## Passkey authentication

Each session generates a random 32-character passkey sent to the server via the SSH-encrypted bootstrap channel. The client includes this passkey in its `SessionOpen` message on the QUIC control stream. The server verifies it before accepting the session. This prevents a network attacker who can reach the QUIC port from hijacking a session even if they somehow bypass TLS (defense in depth).

## Forward secrecy

TLS 1.3 always uses ephemeral key exchange (`X25519MLKEM768` hybrid, or `SECP384R1`/`X25519`/`SECP256R1` when falling back to older peers), providing forward secrecy: session keys are not derivable from any long-term secret. A new TLS handshake occurs on every reconnect, generating a fresh session key each time.

## Post-quantum key exchange

Since **v0.13.0**, hybrid post-quantum key exchange (`X25519MLKEM768`, via `rustls` and `aws-lc-rs`) is enabled and preferred by default on both primary and auxiliary `bulk_tcp` QUIC connections, with automatic fallback to classical ECDHE (`SECP384R1`, `X25519`, `SECP256R1`) for older peers. Ephemeral session certificates remain signed with ECDSA P-384 (`ML-DSA` cert signing is deferred because ephemeral certs only guard active handshakes against real-time MITM, not harvest-now-decrypt-later attacks, and changing signature algorithms would break older `ring`-only clients until negotiated during SSH bootstrap).

## Crates used

| Role | Crate |
|------|-------|
| QUIC transport | `quinn` |
| TLS 1.3 | `rustls` |
| Crypto provider (PQC / AEAD) | `aws-lc-rs` |
| Certificate generation | `rcgen` |
