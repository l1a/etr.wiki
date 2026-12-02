# Configuration

## etr (client) options

```
etr [OPTIONS] [TARGET] [COMMAND]...

Arguments:
  [TARGET]              Remote host — user@host or host
  [COMMAND]...          Optional command to run instead of an interactive shell (exits when command exits)

Connection options:
  -s, --ssh-port PORT                          SSH port for bootstrap (overrides ssh_port and ssh_config Port)
  -4, --prefer-ipv4                            Prefer IPv4 (falls back to IPv6; see IPv4 / IPv6 below)
  -6, --prefer-ipv6                            Prefer IPv6 (falls back to IPv4; see IPv4 / IPv6 below)
  --server-path PATH                           Path to etrs on the remote host [default: etrs or config server_path]
  --reconnect-timeout SECS                     Per-session server reconnect timeout (0 = forever; default: 345600 / 96h)
  --connect-timeout SECS                       Per-session initial connect timeout (0 = forever; default: 60)
  -v, -vv, -vvv                                Verbosity level (see Verbosity levels below)

Port forwarding:
  -L [bind:]local_port:host:port[/tcp|/udp]    Forward a local port to a remote address (repeatable)
  -R [bind:]remote_port:host:port[/tcp|/udp]   Forward a remote port back to a local address (repeatable)
  -g, --gateway-ports                          Bind local/remote listeners on all interfaces instead of loopback
  -X                                           Enable untrusted X11 forwarding
  -Y                                           Enable trusted X11 forwarding

Environment:
  --env KEY[=VALUE]                            Set or forward an env var in the remote shell (repeatable)

Logging:
  --log-path PATH                              Path to the client log file [default: ~/.local/state/etr/etr.log]
  --server-log-path PATH                       Path to the server log file on remote host [default: ~/.local/state/etr/etrs.log]

Configuration:
  --generate-config                            Print a fully-commented default config to stdout
  --write-config [PATH]                        Write default config to PATH [default: ~/.config/etr/config.toml]
  --merge-config                               Add any missing options (as comments) to the existing config file

Utility:
  --completions SHELL                          Print shell completions and exit (bash, zsh, fish, nushell, elvish, power-shell)
  -h, --help
  -V, --version
```

## Config file

`etr` reads `$XDG_CONFIG_HOME/etr/config.toml` (usually `~/.config/etr/config.toml`) on startup. All fields are optional. CLI flags take precedence over config file values.

To get a starter config with every option documented:

```bash
etr --write-config          # write to ~/.config/etr/config.toml
etr --generate-config       # print to stdout instead
```

To update an existing config after upgrading (adds new options as comments, never removes anything):

```bash
etr --merge-config
```

### `[client]` section

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `ssh_port` | integer | unset (`ssh_config` / `22`) | Override SSH port for bootstrap (`-s`). When unset, `ssh` honours `ssh_config` `Port`. |
| `server_path` | string | `"etrs"` | Path to the `etrs` binary on remote hosts. Equivalent to `--server-path`. |
| `address_family` | string | `"auto"` | Which IP version to try first: `"ipv4"`, `"ipv6"` or `"auto"`. Equivalent to `-4` / `-6`. An unrecognised value is treated as `"auto"`. |
| `log_path` | string | `~/.local/state/etr/etr.log` | Client log file path. Equivalent to `--log-path`. Only written when `-v` or higher is passed. |
| `server_log_path` | string | `~/.local/state/etr/etrs.log` | Server log file path on the remote host. Equivalent to `--server-log-path`. |
| `gateway_ports` | boolean | `false` | Bind local forwarded ports on all interfaces instead of loopback. Equivalent to `-g`. |
| `forward` | array of strings | `[]` | Default local port forwards, applied to every connection. Same syntax as `-L`. |
| `reverse_forward` | array of strings | `[]` | Default remote port forwards, applied to every connection. Same syntax as `-R`. |
| `env` | array of strings | `[]` | Environment variables to set or forward in the remote shell. `"KEY=VALUE"` sets the variable; `"KEY"` forwards it from the local environment. Equivalent to `--env`. |
| `x11` | boolean | `false` | Enable untrusted X11 forwarding (`xauth generate ... untrusted` with fallback to the display's existing cookie if the X server lacks the SECURITY extension). Equivalent to `-X`. |
| `x11_trusted` | boolean | `false` | Enable trusted X11 forwarding. Equivalent to `-Y`. |
| `reconnect_timeout` | integer (seconds) | `345600` (via `etrs`) | Per-session server reconnect timeout (`0` = stay alive forever). Sent to `etrs` over SSH; overridden by `etr --reconnect-timeout`. |
| `connect_timeout` | integer (seconds) | `60` (via `etrs`) | Per-session initial connect timeout before first authenticated connection (`0` = stay alive forever). Sent to `etrs` over SSH; overridden by `etr --connect-timeout`. |

### `[server]` section

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `reconnect_timeout` | integer (seconds) | `345600` | How long (96h / 4 days by default) `etrs` keeps a session alive while disconnected (`0` = stay alive forever). Overridden by `etrs --reconnect-timeout`, client override, or `ETR_SERVER_NETWORK_TMOUT`. |
| `connect_timeout` | integer (seconds) | `60` | How long `etrs` waits for the client's first authenticated connection after SSH bootstrap (`0` = forever). Overridden by `etrs --connect-timeout`, client override, or `ETR_SERVER_CONNECT_TMOUT`. |
| `signal_timeout` | integer (seconds) | `0` | Minimum disconnected seconds before `SIGUSR1` terminates `etrs` (connected sessions always ignore `SIGUSR1`). Overridden by `--signal-timeout` or `ETR_SERVER_SIGNAL_TMOUT`. |
| `address_family` | string | `"auto"` | Which IP version `etrs` tries first for `-L` forward targets, and which wildcard address it binds when `-b` is not given (`"ipv4"` → `0.0.0.0`; `"ipv6"`/`"auto"` → `[::]`). Equivalent to `etrs -4` / `-6`. A connecting client's own `-4`/`-6` wins for forward targets. |

### Example config

```toml
[client]
ssh_port = 2222
server_path = "/home/user/.cargo/bin/etrs"
env = ["EDITOR", "COLORTERM"]
forward = ["5432:db-host:5432"]
# reconnect_timeout = 0    # optional: ask remote server to stay alive forever

[server]
reconnect_timeout = 345600 # 96 hours / 4 days (0 = stay alive forever)
connect_timeout = 60       # 60s initial connect timeout (0 = forever)
signal_timeout = 0         # minimum disconnected seconds before SIGUSR1 kills etrs
```

## Port forwarding

```bash
# Forward local port 5432 to db-host:5432 via jumphost (TCP, default)
etr -L 5432:db-host:5432 user@jumphost

# Use the same port number on both ends
etr -L db-host:5432 user@jumphost

# UDP forwarding
etr -L 5353:8.8.8.8:53/udp user@jumphost

# Multiple forwards in one session
etr -L 5432:db:5432 -L 6379:cache:6379 user@host

# Reverse forwarding: expose a local service on the remote host
etr -R 8080:localhost:8080 user@host

# Reverse UDP forwarding
etr -R 5353:localhost:53/udp user@host

# Bind local listener on all interfaces (not just loopback)
etr -g -L 5432:db-host:5432 user@jumphost

# Set default forwards in config so they apply to every connection
# [client]
# forward = ["5432:db-host:5432", "6379:cache:6379"]
```

Port forwards run alongside the PTY session and survive the same reconnect cycle. Each TCP connection gets its own QUIC stream. UDP uses a dedicated QUIC stream per `-L`/`-R` spec, and multiple concurrent UDP senders on the same forwarded port are supported — each source address gets its own ephemeral socket so replies are routed correctly. When TCP `-L` or `-R` forwards are active, they automatically use a dedicated secondary QUIC connection on the same server UDP port (negotiated transparently, with automatic single-connection fallback for older peers) so bulk TCP transfers cannot starve interactive PTY output or UDP forwarding.

By default, local (`-L`) and remote (`-R`) listeners bind to loopback only (`127.0.0.1` + `[::1]`). Pass `-g` / `--gateway-ports` to bind on all interfaces, or specify an explicit bind address in the spec (e.g. `-L 0.0.0.0:5432:db:5432`).

## etrs (server) options

`etrs` is normally started by `etr` automatically. You can run it manually for testing:

```
etrs [OPTIONS]

Options:
  -p, --port PORT              QUIC port to bind [default: 0 = OS-assigned]
  -b, --bind ADDR              IP address to bind [default: [::] = dual-stack, or 0.0.0.0 under -4]
  -4, --prefer-ipv4            Bind 0.0.0.0 by default; try IPv4 first for -L forward targets
  -6, --prefer-ipv6            Try IPv6 first for -L forward targets
  --reconnect-timeout SECS     Disconnected session timeout (0 = forever; default: 345600 / 96h)
  --connect-timeout SECS       Initial connect timeout before first auth (0 = forever; default: 60)
  --signal-timeout SECS        Min disconnected seconds before SIGUSR1 exits [default: 0]
  --list                       List active and disconnected etrs sessions, then exit
  --clean                      Safely terminate disconnected/waiting sessions via SIGUSR1, then exit
  --older-than SECS            With --clean, only signal sessions idle for at least SECS
  -v, -vv, -vvv                Verbosity level (see below)
  --log-path PATH              Server log file path [default: ~/.local/state/etr/etrs.log]
  --completions SHELL          Print shell completions and exit
  -h, --help
  -V, --version
```

## IPv4 / IPv6

Both binaries are dual-stack by default: `etrs` binds `[::]`, which also serves IPv4
clients, and `etr` connects over whichever family the resolver returns first.

`-4` / `--prefer-ipv4` and `-6` / `--prefer-ipv6` change which family is tried first —
for the SSH bootstrap, the QUIC session, and forward targets on **both** sides. The
client's choice is sent to `etrs` during bootstrap, so `-L` targets (which the server
resolves) follow it too.

```bash
etr -6 user@example.com                        # prefer IPv6 for this session
etr -4 -L 5432:db.internal:5432 user@jumphost  # …and for the forward target on the server
```

**They are a preference, not a restriction** — this is the one place `etr` deliberately
differs from `ssh`, whose `-4`/`-6` forbid the other family outright. If the host has no
address of the requested family, or none the kernel can route to, `etr` uses the other
family and reports the fallback at `-v`:

```
[etr] ipv6 requested, but example.com has no such address — letting ssh choose the family
```

So `-6` can never turn a working connection into a failure. The two flags are mutually
exclusive; the config-file equivalent is `address_family` (see above).

A host reached through an `ssh_config` `Host` alias that does not resolve in DNS gets no
family flag passed to `ssh` at all, so aliases keep working unchanged.

## Verbosity levels

Both binaries use SSH-style `-v` counting:

| Flag | What you see |
|------|-------------|
| _(none)_ | Silent |
| `-v` | Connection events: connect, reconnect, disconnect, timeout |
| `-vv` | QUIC details, TLS cipher suite, session ID, port |
| `-vvv` | Stream trace: every chunk type, sequence number, size |

Client verbose logs are written to `~/.local/state/etr/etr.log` by default during a live session (to avoid corrupting the raw-mode terminal display), or to the path specified by `--log-path` or config `log_path`. A single line on stderr tells you the path. Watch it with:

```bash
tail -f ~/.local/state/etr/etr.log
```

Server logs go to `~/.local/state/etr/etrs.log` by default on the remote host, or to the path specified by client `--server-log-path` / config `server_log_path` or server `--log-path`.

## Server not in PATH

If `etrs` is installed somewhere not on the SSH session PATH:

```bash
etr --server-path /home/user/.cargo/bin/etrs user@host
```

Or set it permanently in the config:

```toml
[client]
server_path = "/home/user/.cargo/bin/etrs"
```

SSH non-interactive sessions often have a minimal PATH. The safest fix is to add `~/.cargo/bin` to PATH unconditionally in `~/.bashrc` or `~/.zshrc` (not just in the interactive section).

## Shell completions

```bash
# Zsh
etr --completions zsh > ~/.zfunc/_etr
# then add `fpath=(~/.zfunc $fpath)` and `autoload -Uz compinit && compinit` to ~/.zshrc

# Bash
etr --completions bash > /etc/bash_completion.d/etr

# Fish
etr --completions fish > ~/.config/fish/completions/etr.fish

# Nushell
etr --completions nushell | save completions-etr.nu
```
