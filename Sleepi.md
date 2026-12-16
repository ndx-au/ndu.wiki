<!-- ndx-ste-mode: description -->
# Sleepi

**Sleepi** (`sleepi/`, binary `sleepi`) is a native Rust HTTP sleep relay and lifecycle manager.
In `v0.1.0-alpha.4`, Sleepi no longer needs a Python wheel, virtual environment, or `pip`.
Upgrades from `v0.1.0-alpha.3` keep existing `~/.sleepi/config.json` and saved state files.

## Quick Setup and Missing Configuration

- If `~/.sleepi/config.json` is absent, `sleepi --check` prints the missing path to `stderr` and exits `1`.
- Run `sleepi init` to create a Python-free demo configuration on `127.0.0.1:8080`.
- Pass `--config <PATH>` and `--state-dir <DIR>` to select custom files.

## Configuration and Safety Rules

- **`on_boot`:** Applies `awake`, `restore`, or `asleep` only when the host boot UUID changes. Same-boot daemon restarts adopt live state.
- **In-flight transfer veto (`idle.veto_inflight_requests: true`):** Active HTTP uploads, responses, and pending WebSocket handshakes defer shutdown.
- **Two-stage stop:** Sleepi runs a fresh idle re-poll before calling `stop.argv` and `ready.absent_probe`.
- **Fail-safe probes:** A failed, timed-out, or malformed probe keeps the service awake.
- **Startup admission (`admission`):** Optional Linux Resource Cop `startup_lease` v1 integration (off by default).

## Commands and TUI

| Command | Behavior |
| --- | --- |
| `sleepi` | Start the foreground daemon and bind configured listeners. |
| `sleepi status` | Print daemon snapshots as JSON (`ns` monotonic timestamps). |
| `sleepi --check` | Preview shutdown decisions (`live` or `offline`). |
| `sleepi wake <SERVICE>` | Request startup (joins active start attempts). |
| `sleepi cancel <SERVICE>` | Cancel a pending capacity wait before launch. |
| `sleepi tui` / `sleepi dashboard` | Interactive SSH TUI and loopback browser overview (`127.0.0.1:8765`). |

See the [Sleepi Wiki](https://github.com/ndx-au/sleepi/wiki) for Compose groups, systemd units, and rollback steps.
