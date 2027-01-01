# hlds-run

**English** | **[Русский](https://github.com/Nord1cWarr1or/hlds-run/blob/main/README.ru.md)**

hlds-run is a bash crash-diagnostics wrapper for the Half-Life dedicated server (`hlds_linux`). It runs the server on a pty, mirrors its console to the operator and a capture file, restarts it after crashes under a crash-loop guard, and on every crash writes a full report: system state, the last 100 console lines and a GDB analysis of the core dump. It is a drop-in replacement for the original Valve `hlds_run` (build 10211 and newer).

## Requirements

- Linux, bash 4+
- `util-linux` `script` and coreutils ≥ 8.31 (`tail`, `env --default-signal`) — for console capture; without them the wrapper falls back to a plain tty with a warning
- `gdb` — only for the GDB section of crash reports
- `coredumpctl` — only if `kernel.core_pattern` is a pipe handler (systemd-coredump)
- `file` — to verify a core dump is a real ELF core; if missing, only the mtime check runs and the report says so
- `elfutils` (`eu-stack`) — optional: adds the Build-ID module registry to crash reports; without it that section is skipped

Verified on Debian 11 (glibc 2.31), Debian 13 (glibc 2.44) and Arch Linux, on real servers.

## Installation

Copy the script into the server root — the directory holding `hlds_linux` — and make it executable:

```bash
cp hlds_run /path/to/serverfiles/ && chmod +x /path/to/serverfiles/hlds_run
```

No other files are needed; helpers are created at runtime and deleted after use.

## Quick start

```bash
./hlds_run -game cstrike -debug +map de_dust2
```

The wrapper starts from the server root. A "maximum radar" session — reports, dumps, heap checking and memory fill at once:

```bash
./hlds_run -game cstrike -debug -malloc-check -malloc-perturb +map de_dust2
```

## Usage

Script-owned arguments (never passed to the server):

| Argument | Action | Default |
|----------|--------|---------|
| `-debug` | Core dumps + a full report on every crash; never touches the heap | off |
| `-malloc-check` | glibc heap checking: `MALLOC_CHECK_=3` + `libc_malloc_debug` preload (see Heap debugging) | off |
| `-malloc-perturb` | Allocation fill: `MALLOC_PERTURB_=170` (see Heap debugging) | off |
| `-debuginfod` | Let GDB fetch debug symbols for system libraries during analysis (network; URLs follow gdb defaults, override via `DEBUGINFOD_URLS`) | off |
| `-norestart` | No restart loop; the server exit code is propagated | restart on |
| `-timeout N` | Delay between restarts, seconds (integer ≥ 1) | 10 |
| `-binary <path>` | Another server binary | `./hlds_linux` |
| `-game <game>` | Game type; the directory is checked for existence | `valve` |

Everything else is passed to the server unchanged — same as Valve `hlds_run`.

## Configuration

Tunables live at the top of the script:

| Constant | Meaning | Default |
|----------|---------|---------|
| `TIMEOUT` | Restart delay when `-timeout` is not given | `10` |
| `STREAK_LIMIT` | Quick crashes in a row before the wrapper gives up | `5` |
| `HEALTHY_UPTIME` | Uptime that resets the crash streak, seconds | `300` |
| `GDB` | GDB binary used for report analysis | `gdb` |
| `GAME` / `HL` | Fallbacks for `-game` / `-binary` | `valve` / `./hlds_linux` |

## Restart loop

After a crash the server restarts with a `-timeout` delay. The crash-loop guard stops the wrapper after `STREAK_LIMIT` crashes in a row where each run lived shorter than `HEALTHY_UPTIME` seconds ("Crash-loop detected"). A single crash after long uptime resets the streak. A clean exit (code 0, Ctrl+C/SIGINT, SIGTERM — a normal systemd stop) ends the loop without a report. SIGTERM or SIGHUP to the wrapper (a systemd stop, a closed tmux/screen/SSH session — LinuxGSM `stop` ends with `tmux kill-session`) stops the server at once: the wrapper sends it SIGTERM, SIGKILL after 10 s, and exits without a restart. SIGINT is left to the server (with `-ignoresigint` it keeps running); the wrapper exits once the server is gone.

## Crash report

Written per crash to `crash_report_<date>.txt` in the server root (the name carries milliseconds, so two crashes in one millisecond never overwrite each other). Contents:

- exit code, signal name (`128+N` → SIGSEGV/SIGABRT/…), full start line
- system state: kernel, load average, memory, swap, disks, top processes by CPU and RSS, TCP/UDP sockets, last 50 kernel messages (`dmesg`; if dmesg is restricted — `journalctl -k` via journal access, e.g. the `adm` group; unavailable sections are honestly marked)
- engine environment by an explicit allowlist (`LD_LIBRARY_PATH`, `LD_PRELOAD`, `MALLOC_CHECK_`, `MALLOC_PERTURB_`, `TERM`, `HOME`); `STEAM_*` and `PATH` never reach the report. The file is created with mode 600 — permissions are set before writing, not after
- md5 sums: the server binary, every `.so` in the server root and in `<game>/dlls` — flags binary or mod tampering
- core dump settings: `ulimit -c`, `kernel.core_pattern`, `kernel.core_uses_pid` (when 1, the kernel appends `.PID` to the core name)
- the last 100 lines of the server stdout+stderr, cleaned of pty `\r`, ANSI colors and `script` annotations
- `Last AMXX plugin` before the stack trace if GDB can read the last plugin filename from `amxx_last_plugin` in the core dump. This is the plugin that most recently started executing, not necessarily the one at fault: the line also appears when the crash is in the engine or another module. To export this symbol, enable the optional [`track-last-amxx-plugin.patch`](https://github.com/goldsrc-dev/gold-forge/blob/main/blueprints/amxmodx/patches/track-last-amxx-plugin.patch) when building AMX Mod X with [Gold Forge](https://github.com/goldsrc-dev/gold-forge)
- GDB analysis of the core in a single batch (`-nx`, no user `~/.gdbinit`), C++ values pretty-printed, split into labeled sections — `Stacktrace` (`thread apply all bt full`), `Registers and frame info`, `Stack memory at $sp` (16 words around the stack pointer), `Disassembly` (32 instructions before `$pc`), `Memory mappings`, `Shared libraries`. Known gdb noise is filtered out (`No symbol table info available`, xstate warnings, deleted-`/dev/shm` mapping warnings, the `[New LWP]` roll call, unused `k0-k7` register lines); stripped `?? ()` frames stay — they are the backtrace
- elfutils pass before GDB: `eu-stack -l` records the Build-ID of every loaded module — the one identification that survives stripping (matches exact library versions post-mortem). The section is skipped when `eu-stack` is absent and honestly marked as skipped when it cannot read the dump
- `-debuginfod` (opt-in): GDB may download debug symbols for system libraries from debuginfod servers during analysis — named frames for libc and friends instead of raw addresses. Costs network access and latency, and the build-ids of your libraries reach those servers; ignored with a startup warning when gdb lacks the support

## Core dumps

Without `-debug` no core dumps or reports are created; behavior stays untouched, heap layout included. The same holds under `-debug`: observability never touches the heap — only the explicit `-malloc-check` / `-malloc-perturb` change it.

With `-debug`:

- `ulimit -c unlimited` (with a warning if the limit did not rise — container or service limits)
- after analysis the core is renamed to `crash_core.<date>.dmp`; dumps rotate, 3 newest kept
- if `kernel.core_pattern` is a pipe handler (systemd-coredump configured, no file on disk), fresh dumps are exported via `coredumpctl dump hlds_linux` (up to 5 attempts with a pause — systemd processes dumps asynchronously) and removed after analysis
- only dumps that did not exist at server start (tracked by device:inode) and pass the ELF-core check (`file`) are analyzed; a `core*` left by an earlier crash or a random `core_*.txt` is ignored with a warning (the same time bound applies to `coredumpctl`)

## Heap debugging (opt-in)

The `-malloc-check` and `-malloc-perturb` flags enable glibc's debug malloc. `-debug` never touches the heap: reports and dumps can be taken without changing server behavior. Both flags add overhead and rearrange the heap — enable them for a diagnostics session, not permanently.

- `-malloc-check` — `MALLOC_CHECK_=3`, strict glibc heap checking: heap corruption produces a loud `abort` instead of quiet fallout. On glibc ≥ 2.34 (Debian 12+, Arch, Ubuntu 22+) it works only with `libc_malloc_debug.so` preloaded — the wrapper finds it via `ldconfig` (the 32-bit one, for the server binary) and passes it as `LD_PRELOAD` to the server process only (through a launcher/`env`; wrapper helpers never see the preload — no `wrong ELF class` noise from 64-bit tools); on older glibc (Debian 11, CentOS) the variable works without a preload. **The debug malloc rearranges the heap:** layout-sensitive corruption fires elsewhere and, in the worst case, disappears entirely (verified on Debian 13: `SteamGameServer_Init` crashes vanished under the preload). A crash that reproduces without `-malloc-check` but not with it is layout-dependent — that alone is a lead
- `-malloc-perturb` — `MALLOC_PERTURB_=170`: fresh allocations are filled with 0xAA, freed memory with ~0xAA (0x55). Makes use-after-free fire almost immediately; adds noticeable overhead to every malloc/free. Works on every glibc, no preload needed

The operator's own `LD_PRELOAD` (e.g. from a systemd unit) is never dropped, in any mode: it is removed from the wrapper's shell scope (so 64-bit helpers stay quiet) and passed to the server — together with the heap-debug library when `-malloc-check` is on; `Operator LD_PRELOAD passed to the server: …` is logged. If its value equals the found heap-debug library, no duplicate is created.

## Console capture

By default the server runs on a pty via `script`: live output goes to the operator's terminal, the typescript goes through a pipe into `tail -n 100`, which keeps only the last 100 lines of both streams in memory and writes them into this run's private temporary directory (`mktemp -d`, mode 700, under `TMPDIR` or `/tmp`) when the server exits — memory stays bounded however long the server runs and however much it prints. There is deliberately no `--output-limit`: when exceeded, `script` sends the server SIGTERM (util-linux behavior), which would kill a healthy server after a long uptime or a console flood. `script` runs with SIGPIPE ignored, so if the `tail` reader dies the server and the operator's live view keep going (the report then says the tail is missing); the launcher restores the default SIGPIPE for the server via `env --default-signal=PIPE`, so capture does not change server behavior. The server command is handed to `script` through a temporary launcher file with a `#!/bin/bash` shebang — arguments are always parsed by bash, not by `$SHELL` (dash, fish and others would mangle quoting and Cyrillic). `script -e` preserves the server exit code. Without `script` — plain-tty fallback with a warning. There are no user-facing capture options — deliberate.

Before launch the wrapper creates the run's private directory under `TMPDIR` (or `/tmp`). An unwritable `TMPDIR` does not stop the server: capture is disabled with a warning and the wrapper continues in plain-tty mode (the server directory itself is never written for capture). In plain-tty mode no private directory is created and `TMPDIR` is not needed.

Leftover hygiene: the run's private directory is removed when the tail is taken, on any wrapper exit, and on session death (SIGHUP — a closed screen/SSH window). Deaths no trap can catch (`kill -9`, power loss) are covered at the next start: each run writes an `owner` file (wrapper PID + process start time) into its directory, and a starting wrapper removes another run's directory only if that owner is gone (a reused PID does not count — the start time differs). Directories without an owner file (older wrapper versions) are removed only if they are older than an hour and no running process names them in its command line. Age alone is not enough: a long-running instance never touches its directory's mtime.

## Files and artifacts

| File | Created | Lifetime |
|------|---------|----------|
| private `hlds-run.XXXXXX` directory | every wrapper run | contains the launcher and console capture; removed by the EXIT trap with mode 700 |
| `crash_report_<date>.txt` | every crash | kept, no rotation — by design |
| `crash_core.<date>.dmp` | every analyzed crash | rotated, 3 newest kept |

Reads: the server binary and libraries (md5 sums), `/proc`, core dumps. `STEAM_*` and `PATH` values are never written anywhere.

## Improvements over the original

- **Full crash reports** instead of three commands (`bt`, `info locals`, `frame`) appended to one `debug.log`: signal and exit code, system state (memory, swap, disks, load, dmesg), engine environment, md5 sums of the binary and all `.so`, core dump settings, console tail, full GDB analysis (`thread apply all bt full`, registers, disassembly around `$pc`, mappings, shared libraries)
- **One report per crash** (`crash_report_<date>.txt`) — the original appends everything into a single growing `debug.log`
- **Console capture over a pty**: the operator sees the console live and the report gets the last 100 lines of stdout+stderr (cleaned of `\r` and ANSI codes) — the original captures no console at all
- **systemd-coredump**: when `core_pattern` is a pipe handler, the dump is exported via `coredumpctl`; the original only knows on-disk cores
- **Core dump management**: rename after analysis and rotation (3 newest) — the original never tracks dumps
- **Crash-loop guard**: stops after a streak of fast crashes; the original restarts forever
- **Opt-in heap diagnostics**: `-debug` raises `ulimit -c unlimited` (the original: 2000 blocks) without touching the heap; `-malloc-check`/`-malloc-perturb` enable heap checking separately — observability is not mixed with behavior changes, and heap corruption gives a loud abort only when the operator asked for it
- **Signal decoding** in the report (exit 139 → SIGSEGV and so on)
- **Strict argument parsing**: script-owned flags never leak to the server; a missing value or a non-numeric `-timeout` is an error, not a silently mangled command line as in the original
- **Honest server exit code** (via `script -e`); some old wrappers always exit 0

## Differences from the original Valve hlds_run (10211)

The core — argument parsing, launch, restart loop — is compatible. Not carried over (obsolete Valve plumbing):

- `-pidfile`, `-gdb`, `-debuglog`; `-debuglog` is replaced by per-crash `crash_report_*.txt` files
- `-autoupdate`, `-steamerr`, `-beta` and the `$FORCE` variable (steamcmd auto-update) — update the server separately, with SteamCMD or LinuxGSM
- `-ignoresigint`, `-notrap` — already dead in build 10211 itself (the trap handler is commented out); not ported
- `-help` is absent; this README stands in its place

In the original, crash diagnostics amount to a `bt` command written into a shared `debug.log`; here it is a full system-state report per crash.

## Tests

`tests/run.sh [path/to/hlds_run] [letters]` — integration tests against a fake server (`tests/fake_hlds`): clean exit, argument quoting, server SIGPIPE disposition and fds, crash report with console tail, 260 MiB of console output (no kill, bounded reader memory), capture reader death (with and without a following crash), operator `LD_PRELOAD`, the crash-loop guard, the stale-directory sweep. Runs in a private work directory with its own `TMPDIR` — safe next to a live server. `TEST_SHELL` picks `$SHELL` for `script` (default: fish if installed, else bash).

## Credits

The Build-ID registry (eu-stack), the stack memory view and the gdb pretty-printing ideas were adopted from [hun1er](https://github.com/hun1er)'s hlds_run variant.

## License

Distributed under the GNU General Public License, version 3. See `LICENSE` for details.

hlds-run is an independent rewrite of the Valve `hlds_run` launcher: it contains no Valve code and is not affiliated with or endorsed by Valve. Half-Life and Valve are trademarks of Valve Corporation.
