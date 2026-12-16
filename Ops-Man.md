<!-- ndx-ste-mode: description -->
# Ops Man

**Ops Man** (`ops-man/`, binary `ops-man`) is the read-only operations console for the software factory floor.
It aligns [Resource Cop](Resource-Cop) passive history and [Sleepi](Sleepi) status in one terminal and JSON CLI.

## Configuration and Precedence

Ops Man has **no configuration file of its own**.
It discovers `rcop` and `sleepi` on `PATH` and reads configuration in this precedence order (lowest to highest):

1. **Built-in defaults:** Offline Resource Cop history (`OPS_MAN_HISTORY_LIMIT=10`) and `$XDG_RUNTIME_DIR/ndu/meshd.sock`.
2. **Environment variables:**
   - **`OPS_MAN_RCOP_SNAPSHOT`:** Path to an operator-published v1 status JSON file (stale after 15 s).
   - **`OPS_MAN_RCOP_MODE`:** Set to `snapshot` to prefer the snapshot file over `rcop incidents --history`.
   - **`OPS_MAN_HISTORY_LIMIT`** (integer `1`–`1000`, default `10`): Offline Resource Cop history record limit.
   - **`NDU_MESHD_SOCKET`:** Explicit `meshd` Unix socket path (overrides `$XDG_RUNTIME_DIR/ndu/meshd.sock`).
   - **`NO_COLOR`:** Disables color in TUI output.
3. **Existing SSH client configuration (`~/.ssh/config`):** Supplies `--host <ALIAS>` connections.
4. **CLI flags:** `--host`, `--controls`, `--confirm`, `--mesh`, `--fixture`, `--replay`, `--ascii`, `--no-color`, `--samples`.

## CLI Subcommands and Exit Codes

- **`ops-man doctor --json`:** Inspect provider discovery and source errors.
- **`ops-man capabilities --json`:** List supported commands and provider flags.
- **`ops-man status [--fixture demo|partial|none] --json`:** Host overview.
- **`ops-man resources / workloads / services [--id ID] --json`:** Focused provider queries.
- **`ops-man events [--samples 1..120] [--export] [--replay FILE] --json`:** Timeline, capture, and offline replay.
- **`ops-man wake / cancel --id ID --controls [--confirm] --json`:** Opt-in Sleepi actions.
- **`ops-man mesh --json`:** Read-only Mesh v1 peer summary (requires explicit `mesh` or `--mesh`).
- **`ops-man tui [OPTIONS]`:** Keyboard console.

Exit codes: `0` ok, `2` invalid invocation or replay file, `3` partial or stale source, `4` unavailable source, `5` refused, failed, or indeterminate action.

## Terminal UI (`ops-man tui`)

Minimum terminal size is **80×24** (side-by-side detail at **110+** columns).

- **`1`–`6` or `Left` / `Right`:** Overview, Resources, Services, Workloads, Events, Diagnostics.
- **`Tab`, `Up` / `Down`, `Enter`, `s`, `/`:** Switch focus, move selection, inspect by ID, sort, filter.
- **`r`, `w` / `c` (`y` / `Esc`), `[` / `]`, `?`, `q`:** Refresh, preview wake or cancel (`--controls`), switch SSH tabs, help, quit.
- **Recovery:** Run `stty sane` after an abrupt SSH disconnect.

## Safety Boundaries

- **No Resource Cop lease mutation:** Ops Man never calls `rcop status` or `rcop budget` because those paths reap expired leases.
- **No blind retries:** On exit `5` (`indeterminate`), run `ops-man services --id <ID> --json` before acting.

## Mesh (`meshd`) Interaction

Ops Man is an **opt-in consumer** of [Mesh Daemon](Mesh-Daemon) (off by default).

- Run `ops-man mesh --json`, `ops-man status --mesh --json`, or `ops-man tui --mesh` to subscribe.
- Ops Man resolves the socket from `NDU_MESHD_SOCKET` first, then `$XDG_RUNTIME_DIR/ndu/meshd.sock`.
- Discovered peers appear in an isolated `mesh:<peer-id>` namespace with no wake or cancel controls.

## Related Pages

- **[Ops Man Incident Replay](Ops-Man-Incident-Replay):** Linked evidence (`--fixture incident`), `--export`, and `--replay`.
- **[Ops Man Remote SSH](Ops-Man-Remote-SSH):** Read-only `--host` queries and multi-host TUI tabs.
