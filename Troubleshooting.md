# Troubleshooting

## etrs: command not found

The remote SSH session has a minimal PATH that doesn't include `~/.cargo/bin`.

**Fix**: add to `~/.bashrc` or `~/.zshrc` on the remote host (outside any `if [ -z "$PS1" ]` interactive-only guard):

```bash
export PATH="$HOME/.cargo/bin:$PATH"
```

Or specify the full path explicitly:

```bash
etr --server-path /home/user/.cargo/bin/etrs user@host
```

## SSH asks for a password

etr's bootstrap SSH connection runs non-interactively — it can't prompt for a password.

**Fix**: set up passwordless SSH with a key pair:

```bash
ssh-keygen -t ed25519
ssh-copy-id user@host
```

## Force-disconnect when the server is unresponsive

If the remote machine has crashed or the network has died and the client is stuck, use the escape sequence:

```
~.
```

Type `~` followed by `.` at the start of a line (or immediately after connecting). The client exits immediately without waiting for the server.

## zellij (or other login-shell tools) doesn't auto-start in etr sessions

etr spawns the remote shell as a login shell (argv[0] = `-zsh`), so `.zprofile` and `.zlogin` are sourced — just like SSH.

If your `.zlogin` checks `$SSH_CONNECTION` to decide whether to start zellij, it will work: `etrs` passes `SSH_CONNECTION` from the SSH bootstrap session into the shell environment.

Make sure your condition also guards against loopback connections (`etr localhost`) by checking the client IP in the first field of `SSH_CONNECTION`:

```zsh
if [[ -n "$SSH_CONNECTION" || -n "$ETR_CONNECTION" ]] \
    && [[ "${SSH_CONNECTION%% *}" != "127."* ]] \
    && [[ "${SSH_CONNECTION%% *}" != "::1" ]] \
    && [[ -z "$ZELLIJ" ]]; then
    exec zellij attach -c "$(hostname)"
fi
```

## TUI program fails with "No UTF-8 locale" or wrong colors

When running a remote command (`etr host btop`), the shell is non-interactive and doesn't source `~/.bashrc`/`~/.zshrc`, so locale and color env vars may not be set.

`etr` automatically forwards `LANG`, `LC_ALL`, `LC_CTYPE`, `COLORTERM`, and `TERM_PROGRAM` from your local environment. If the program still complains:

1. Check your local locale is set: `echo $LANG` — should be something like `en_US.UTF-8`
2. Override explicitly: `etr --env LANG=en_US.UTF-8 user@host btop`
3. For color depth: `etr --env COLORTERM=truecolor user@host btop`

`DISPLAY` and `WAYLAND_DISPLAY` are **not** forwarded — GUI programs that require a display server will not work over `etr host cmd`.

## Session connects but immediately disconnects

Check the server log on the remote host:

```bash
cat ~/.local/state/etr/etrs.log
```

Common causes:
- The remote shell (`$SHELL`) exits immediately due to a broken `.bashrc`/`.zshrc`
- PTY allocation failed (rare; try on a fresh server account)

## etr -v shows nothing / logs appear blank

Verbose logs go to a file during a live session to avoid corrupting the terminal display.

```bash
tail -f ~/.local/state/etr/etr.log
```

The log path is printed to stderr before the session starts.

## Session doesn't reconnect after a network drop

- Wait up to ~30 seconds — the QUIC transport idle timeout is 30 seconds (with heartbeats every 5 seconds), after which the client enters its 2-second reconnect loop
- Check that UDP traffic is allowed between client and server (QUIC runs over UDP; some networks block non-TCP)
- By default the server keeps disconnected state for **96 hours (4 days / 345,600 seconds)** after an authenticated drop (or **60 seconds** if the initial connection after SSH bootstrap never completed); if more time elapsed, the session is gone. Set `reconnect_timeout = 0` (via CLI, `ETR_SERVER_NETWORK_TMOUT`, or `config.toml`) if you want sessions to survive indefinitely.

## Inspecting and cleaning up disconnected sessions

Because `etrs` keeps disconnected sessions alive for up to 96 hours by default (or indefinitely with `0`), abandoning a client with `~.` or rebooting a laptop leaves the remote `etrs` running until its timeout expires.

Inspect your sessions on the remote host:

```bash
etrs --list
```

Safely reap only waiting/disconnected sessions (active connected sessions ignore `SIGUSR1`, so this is safe to run from inside a live `etr` session):

```bash
etrs --clean                    # signal all waiting/disconnected sessions via SIGUSR1
etrs --clean --older-than 3600  # only sessions disconnected/waiting for at least 1 hour
pkill -USR1 -x etrs             # direct equivalent (honours --signal-timeout / ETR_SERVER_SIGNAL_TMOUT)
```

## QUIC (UDP) blocked by firewall

QUIC runs over UDP. If your network blocks outbound UDP on high ports, etr cannot connect. There is no TCP fallback. Options:
- Ask your network admin to allow UDP on high ports
- Use a VPN that permits UDP

## Connects over the wrong IP family (or one family is slow / filtered)

By default `etr` uses whichever address the resolver returns first for a dual-stack host,
so a host whose IPv6 path is slow, filtered or blackholed can make a session sluggish or
fail while IPv4 would have worked (and vice versa).

```bash
etr -4 user@host    # prefer IPv4
etr -6 user@host    # prefer IPv6
```

These are preferences, not restrictions: if the host has no address of that family, or
none the kernel can route to, `etr` uses the other one and says so at `-v`. Set it
permanently with `address_family = "ipv4"` (or `"ipv6"`) under `[client]` in
`~/.config/etr/config.toml`. See [Configuration](Configuration#ipv4--ipv6).

Note that `-4`/`-6` cannot help with a route that *exists* but silently drops traffic —
the routing probe can only see the routing table, not the far end. There the fix is to
force the other family and, if it works, to look at the tunnel or firewall dropping it.

## Version mismatch between etr and etrs

etr and etrs must be the same version. Ensure both are up to date:

```bash
etr --version
ssh user@host etrs --version
```

## Stale entries in `who` / `last`

If `who` or `last` shows you logged in when you're not, or shows duplicate entries, the `etrs` session exited without writing a clean logout record.

- **v0.4.5+**: `etrs` handles SIGTERM and SIGHUP and writes the logout record before exiting, so this should not occur for normal kills.
- **Before v0.7.8**: a session that ended by its **reconnect window expiring** — the usual way a session ends when you simply walk away — never wrote the logout record at all. Only the signal and shell-exit paths did. Upgrade to 0.7.8 or later if you see stale entries from abandoned sessions.
- **Older versions / SIGKILL**: SIGKILL cannot be caught; no cleanup is possible. The stale entry will eventually expire from the utmp database when the system is rebooted or a new session takes the same PTY slot.

To verify which session is stale, compare the PID in the `who` output against running processes:

```bash
who          # shows "ktobias pts/3  ... (10.0.0.1 via etr [12345])"
ps -p 12345  # check if PID 12345 is still an etrs process
```

If the PID is gone, the entry is stale and harmless.

## Windows: session output doesn't display / terminal looks frozen

`etr` uses `crossterm` for raw-mode terminal I/O, which requires a real Win32 console.
Git Bash/mintty (and similar MSYS2 terminals) don't provide one, so raw-mode output
silently doesn't render even though the session is actually connected and working.

**Fix**: run `etr` from a native console — PowerShell, Command Prompt, or Windows
Terminal — instead of Git Bash.

## Windows: -X/-Y fails immediately

X11 forwarding requires Unix domain sockets and is not supported on Windows. `etr`
rejects `-X`/`-Y` at startup with a clear error rather than attempting to connect.

## Windows: Backspace acts like delete / doesn't erase

From a Windows `etr` client to a Unix host, Backspace could act like a delete,
fail to erase, or show `^?`/`^H`. The Windows console delivers legacy key codes
to raw byte reads — Backspace as `0x08` — while a Unix PTY expects the xterm
convention `0x7f` (DEL) to match the default `stty erase`.

**Fixed in v0.6.3+.** The client now puts the Windows console into
virtual-terminal mode, so keys are sent as the xterm byte sequences the remote
expects (Backspace → DEL). Upgrade the Windows `etr` client to 0.6.3 or later:

```powershell
etr --version
```

If you can't upgrade, most Windows terminals let you remap the Backspace key to
send DEL (`0x7f`) as a workaround.

## Windows: special characters "eaten" / zellij needs Ctrl-g where SSH doesn't

From a Windows `etr` client, some keystrokes (control characters, keys that
full-screen apps like zellij rely on) could be dropped, so keybindings didn't
register the way they do over SSH.

**Fixed in v0.6.5+.** The client previously read stdin through Rust std's
`ReadConsoleW` shim, which dropped bytes that weren't valid UTF-8. It now reads
the console input handle directly (`ReadFile` with virtual-terminal input), so
every keystroke — control characters, arrows, Unicode — reaches the remote
intact. Upgrade the Windows `etr` client to 0.6.5 or later (`etr --version`).

## Windows: first line of typing isn't echoed until you press Enter

**Fixed in v0.6.5+** ([issue #54](https://github.com/l1a/etr/issues/54)). The
remote prompt appeared normally, but the **first line** you typed wasn't echoed
until you pressed Enter. The cause was timing: the client's stdin reader issued
its first `ReadFile` while the console was still in cooked/line mode (raw mode is
only enabled after the connection is established), so that first read stayed
line-buffered until Enter. The client now waits until raw + virtual-terminal
mode is active before its first read, so the first line echoes per keystroke.
Upgrade the Windows `etr` client to 0.6.5 or later.

## Windows: local terminal unusable after a session ends (Enter stops working / mouse wheel prints escapes)

After a Windows `etr` session ended — a clean exit, the `~.` escape, or a hard
drop (remote reboot) — the local terminal could be left broken: typed characters
echoed but Enter didn't submit, the mouse wheel printed escape sequences, or the
cursor was hidden/stuck on an alternate screen.

**Fixed in v0.6.5+.** Two causes: (1) a remote full-screen app (zellij, vim,
less) leaves the local terminal in alternate-screen / mouse-reporting /
bracketed-paste / hidden-cursor modes that aren't undone if the session dies
before the app cleans up — `etr` now emits the corresponding VT resets on exit;
(2) the Windows console was left in virtual-terminal-input mode (which breaks the
local shell's Enter), because crossterm's raw-mode restore doesn't clear that
flag — `etr` now restores the console's exact original modes on exit. Upgrade the
Windows `etr` client to 0.6.5 or later.

Note: in rare cases, if you exit the *remote shell* with `exit` and `etr` shows
"Reconnecting…" instead of quitting, use `~.` to force-quit (the terminal is
restored either way). This has been seen once and could not be reproduced; the
cause is unconfirmed. If you can reproduce it, please attach `etr -vvv` and
`etrs` logs to an issue.

## `etrs` won't die / `kill` seems to do nothing

Fixed in **0.7.8**. Before that, `kill <etrs-pid>` on a server running a remote command
(`etr host 'cmd'`) appeared to do nothing: the server logged `shutting down after signal`
and then stayed alive until the command finished on its own — forever, for a long-running
one. `kill -9` was the only thing that worked.

The signal was never the problem. Two internal tasks only finish when the remote command
exits, and one of them held the pseudo-terminal open, so the command was never hung up —
each waiting on the other. Interactive sessions were unaffected, because a login shell exits
by itself and breaks the cycle, so this only ever showed up with `etr host 'command'`.

Since 0.7.8 the server hangs the command up (`SIGHUP`, escalating to `SIGKILL`) on every
shutdown path, and exits in well under a second.

## Running etr from cron, systemd, CI or a script

Two things used to go wrong when `etr` ran without a terminal attached. Both are fixed;
upgrade the client to **0.7.6 or later** (the stdin half needs **0.7.5 or later**).

**`etr` panicked with `exit 101`** and a message like
`called `Result::unwrap()` on an `Err` value: Os { code: 6, … "No such device or address" }`.
Entering raw mode needs a controlling terminal — it opens `/dev/tty` — and there isn't one
under cron, a systemd unit, a CI job or an agent shell. Since 0.7.6:

- **`etr host 'command'` runs anyway**, without raw mode. This is the supported way to use
  `etr` non-interactively, and its output is plain — no terminal escape sequences are
  emitted, so redirecting to a file or piping into another program gives you clean bytes.
- **`etr host` with no command exits 1** with a message naming the missing terminal. There
  is nothing to interact with, and the remote shell would never exit on its own, so it
  would hang rather than return. Pass the command as arguments instead.

**A command's output went missing** when stdin was redirected — `etr host 'cmd' </dev/null`,
or anything with a pipe on stdin, printed nothing and exited 0. Fixed in 0.7.5.

If you are scripting `etr`, note that a command which *reads* stdin works too:
`printf 'data\n' | etr host 'cat'`. The client relays `VEOF` when your local stdin ends, so
the remote program sees EOF and exits, just as pressing Ctrl-D in a terminal would.

## Checking the server log

The server log is at `~/.local/state/etr/etrs.log` **on the remote host**:

```bash
ssh user@host 'tail -50 ~/.local/state/etr/etrs.log'
```

Run `etrs -vvv` manually to see full stream traces during debugging:

```bash
ssh user@host etrs -vvv
```

Then connect with `etr -vvv user@host` in another terminal.
