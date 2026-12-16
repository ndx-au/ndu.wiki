<!-- ndx-ste-mode: description -->
# CLI

> **Historical manual snapshot.** This page describes the earlier standalone Ops Man. Use the [current Ops Man guide](Ops-Man) for workspace guidance. See the [historical manual index](Historical-Product-Manuals) for all chapters.

Every `--json` command prints one **v1 JSON report** (`docs/schema-v1.json`) to `stdout` and errors to `stderr`.

## Subcommands

| Command | Purpose |
| --- | --- |
| `ops-man capabilities [--json]` | List supported commands and provider capabilities. |
| `ops-man doctor [--json]` | Inspect installed clients, readable journals, and source errors. |
| `ops-man status [--json]` | Show combined host overview. |
| `ops-man resources [--json]` | Show memory, swap, PSI, and filesystem counters. |
| `ops-man workloads [--id ID] [--json]` | Show Resource Cop workload groups. |
| `ops-man services [--id ID] [--json]` | Show Sleepi services and wake or wait states. |
| `ops-man events [OPTIONS] [--json]` | Show local observations and provider history. |
| `ops-man wake --id ID --controls [--confirm] [--json]` | Preview or run a Sleepi wake. |
| `ops-man cancel --id ID --controls [--confirm] [--json]` | Preview or run a Sleepi wait cancel. |
| `ops-man tui [OPTIONS]` | Open the interactive terminal UI. |
| `ops-man version [--json]` | Print the version. |

## Exit Codes

| Exit | Outcome | Meaning |
| --- | --- | --- |
| `0` | `ok` | Successful read, preview, or accepted action. |
| `2` | `invalid` | Invalid CLI invocation or unreadable replay file. |
| `3` | `partial` | Incomplete or stale data. Inspect `sources`. |
| `4` | `unavailable` | No usable source for this read. |
| `5` | `refused` / `failed` / `indeterminate` | Action did not complete reliably. Never retry blindly. |

## Opt-In Action Confirmation (`--controls`)

1. Preview without dispatching: `ops-man wake --id <ID> --controls --json`.
2. Preview, retest state, and dispatch in one command: `ops-man wake --id <ID> --controls --confirm --json`.
3. `cancel` is refused on pinned Sleepi until Sleepi exposes structured `can_cancel` permission.
