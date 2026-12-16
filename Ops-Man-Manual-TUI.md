<!-- ndx-ste-mode: description -->
# TUI

> **Historical manual snapshot.** This page describes the earlier standalone Ops Man. Use the [current Ops Man guide](Ops-Man) for workspace guidance. See the [historical manual index](Historical-Product-Manuals) for all chapters.

`ops-man tui` is a keyboard console for SSH sessions (minimum **80×24**, side-by-side detail at **110+** columns).
Use `--ascii` for plain characters and `--no-color` (or `NO_COLOR=1`) for monochrome terminals.

## Views (`1`–`6`)

| Key | View | Purpose |
| --- | --- | --- |
| `1` | **Overview** | Host pressure, build slots, provider health, and top items. |
| `2` | **Resources** | Memory, swap, PSI averages, `/`, `/tmp`, and age. |
| `3` | **Services** | Sleepi services, states, and wake or wait reasons. |
| `4` | **Workloads** | Resource Cop workload groups and I/O or memory deltas. |
| `5` | **Events** | Combined timeline of local observations and provider history. |
| `6` | **Diagnostics** | Latest good reading per provider, errors, and backoff state. |

## Keybindings

- `1`–`6` or `Left` / `Right`: Switch views.
- `Tab`: Switch focus between navigation and content.
- `Up` / `Down`: Move selection.
- `Enter`: Inspect the selected item (selection follows ID).
- `s`: Switch sort order in Services, Workloads, or Events.
- `/`: Substring filter (`Enter` applies, `Esc` clears).
- `r`: Refresh now (auto-refresh runs every 5 s).
- `w` / `c`: Preview Sleepi wake or cancel when `--controls` is active (`y` dispatches, `Esc` cancels).
- `[` / `]`: Switch between local host and `--host` SSH tabs.
- `?`, `Esc`, `q`, `Ctrl+C`: Help, back out, quit.

## Status Labels and Recovery

- **`REPLAY` and `READ-ONLY`:** Shown in `--fixture` and `--replay` modes.
- **`HISTORY`:** Readings come from Resource Cop offline journal frames.
- **`N/A`:** Unknown data (never shown as `0`).
- **Garbled screen:** After an abrupt SSH disconnect, run `stty sane`.
