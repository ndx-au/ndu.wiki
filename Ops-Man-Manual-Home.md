<!-- ndx-ste-mode: description -->
# Ops Man Manual

> **Historical manual snapshot.** This page describes the earlier standalone Ops Man. Use the [current Ops Man guide](Ops-Man) for workspace guidance. See the [historical manual index](Historical-Product-Manuals) for all chapters.

**Ops Man** (`ops-man`) is the operations console for the software factory floor.
It combines [Resource Cop](Resource-Cop-Manual-Home) and [Sleepi](Sleepi-Manual-Home) readings.
You can use the terminal or the JSON CLI.
Either provider can run alone.
Missing data stays `N/A` and never grants build admission.

## Released Version and Tested Platforms

Ops Man is at **`v0.1.0-alpha.3`** (published `2026-12-15`).

| Target | Build Architecture | Status | Notes |
| --- | --- | --- | --- |
| **Linux (glibc)** | `x86_64`, `aarch64` | Alpha prerelease | PTY, SSH, and fixture suites passed. Live qualification open (`#24`). |
| **macOS 15** | `x86_64`, `aarch64` (`darwin`) | Alpha prerelease | Unnotarized. Local Sleepi controls require Linux. |

> [!NOTE]
> Production release remains on hold until upstream passivity (`#14`, `#16`), Sleepi cancellation (`#29`), and M0 qualification (`#24`) pass.

## Manual Contents

- [Installation](Ops-Man-Manual-Installation): NDU suite install (`ndx-dev-utils`), `--no-services`, `-rm`, and Cargo source install.
- [Quick Start](Ops-Man-Manual-Quick-Start): Offline `demo`, `doctor --json`, `partial` (`exit 3`), and `none` (`exit 4`) checks.
- [Configuration](Ops-Man-Manual-Configuration): Provider discovery on `PATH`, `OPS_MAN_RCOP_SNAPSHOT`, `OPS_MAN_HISTORY_LIMIT`, and SSH aliases.
- [CLI](Ops-Man-Manual-CLI): Subcommands, exit codes `0`/`2`/`3`/`4`/`5`, v1 JSON contract, and `--controls --confirm`.
- [TUI](Ops-Man-Manual-TUI): Views 1–6, keys, 80×24 and 120×40 layouts, `--ascii`, `REPLAY`, and `[` / `]` tabs.
- [Integration](Ops-Man-Manual-Integration): Resource Cop passive reads, Sleepi controls, read-only SSH, and proposed `mesh` work.
- [Troubleshooting](Ops-Man-Manual-Troubleshooting): Exit codes `2`–`5`, SSH errors, `stty sane`, and open issues (`#14`–`#47`).
- [Agent Guide](Ops-Man-Manual-Agent-Guide): v1 JSON rules, never automating TUI, and never retrying exit `5` blindly.
- [Incident Review and Replay](Ops-Man-Manual-Incident-Review-and-Replay): Linked evidence (`--fixture incident`), `--export`, and `--replay`.
- [Remote SSH Targets](Ops-Man-Manual-Remote-SSH-Targets): Read-only `--host` queries and multi-host TUI tabs.
