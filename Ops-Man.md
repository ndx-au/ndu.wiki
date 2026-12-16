<!-- ndx-ste-mode: description -->
# Ops Man

**Ops Man** (`ops-man/`, binary `ops-man`) is the read-only operations console for the software factory floor.
It aligns Resource Cop passive history (`rcop incidents --history` or `OPS_MAN_RCOP_SNAPSHOT`) and Sleepi status (`sleepi status`).

## Commands and Exit Codes

| Command | Purpose |
| --- | --- |
| `ops-man doctor --json` | Inspect provider discovery and source errors. |
| `ops-man capabilities --json` | List supported commands and provider flags. |
| `ops-man status [--fixture demo\|partial\|none] --json` | Host overview (`0` ok, `2` invalid, `3` partial, `4` unavailable). |
| `ops-man resources / workloads / services --json` | Focused provider queries (`--id <ID>` selects one item). |
| `ops-man events [--samples 1..120] [--export] [--replay FILE] --json` | Timeline, redacted capture, and offline replay. |
| `ops-man wake --id ID --controls [--confirm] --json` | Opt-in Sleepi wake (`exit 5` on refused or indeterminate). |
| `ops-man tui [--fixture demo] [--ascii] [--no-color]` | Keyboard console (minimum `80×24`, `1`–`6` views, `/` filter, `q` quit). |

## Remote SSH and Safety Boundaries

- **Read-only SSH:** Pass `--host <ALIAS>` to query remote `ops-man` instances (`[` and `]` switch tabs in TUI).
- **No Resource Cop lease mutation:** Ops Man never calls `rcop status` or `rcop budget` because those paths reap expired leases.
- **No blind retries:** On exit `5` (`indeterminate`), inspect `ops-man services --id <ID> --json` before acting.
- **Garbled terminal:** Run `stty sane` after an abrupt SSH disconnect.

See the [Ops Man Wiki](https://github.com/ndx-au/ops-man/wiki) for incident replay and full schema v1 details.
