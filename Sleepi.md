<!-- ndx-ste-mode: description -->
# Sleepi

**Sleepi** (`sleepi/`, binary `sleepi`) is a native Rust HTTP sleep relay and lifecycle manager.
In `v0.1.0-alpha.4`, Sleepi needs no Python wheel, virtual environment, or `pip`.
Upgrades from `v0.1.0-alpha.3` keep existing `~/.sleepi/config.json` and saved state files.

## Quick Setup and Missing Configuration

- If `~/.sleepi/config.json` is absent, `sleepi --check` prints the missing path to `stderr` and exits `1`.
- Run `sleepi init` to create a Python-free demo configuration on `127.0.0.1:8080`.
- Pass `--config <PATH>` and `--state-dir <DIR>` to select custom files.

## CLI Subcommands

- **`sleepi`:** Start the foreground daemon, bind listeners, and apply `on_boot` rules.
- **`sleepi init`:** Write a demo `~/.sleepi/config.json` and helper scripts (`127.0.0.1:8080`).
- **`sleepi status`:** Print daemon snapshots as JSON (`ns` monotonic timestamps) without probing upstreams.
- **`sleepi --check`:** Preview shutdown decisions (`live` from socket or `offline` probes).
- **`sleepi wake <SERVICE>`:** Request startup. Repeated requests join the same attempt.
- **`sleepi cancel <SERVICE>`:** Cancel a pending capacity wait before `start.argv` runs.
- **`sleepi tui`:** Open the interactive terminal overview (`c` cancels a pending wait, `q` quits).
- **`sleepi dashboard [--listen HOST:PORT]`:** Serve the browser overview (default `127.0.0.1:8765`, forward over SSH with `ssh -N -L 8765:127.0.0.1:8765 operator@host`).

> [!WARNING]
> `sleepi dashboard` has no login and checks the browser `Host` header against its listener.
> Keep it on `127.0.0.1:8765` behind SSH forwarding.

## Cancellation Limits

`sleepi cancel <SERVICE>` cancels only a pending capacity wait before `start.argv` runs.
Once a service starts, `cancel` leaves it running.

## Mesh (`meshd`) Interaction

Sleepi is an **opt-in producer** for [Mesh Daemon](Mesh-Daemon) (off by default).

- Set `"mesh": {"share": true}` in `config.json` to enable local summary sharing.
- Sleepi serves read-only `awake` and `asleep` service counts on `$XDG_RUNTIME_DIR/sleepi-<uid>/mesh-summary.sock`.
- Service names, ports, URLs, queues, and control verbs (`wake`, `cancel`, `sleep`, `stop`, `start`) are forbidden on that socket.
- Sleepi never binds mesh TCP ports or announces peers directly. `meshd` handles network publication.

## Related Pages

- **[Sleepi Configuration](Sleepi-Configuration):** Full `config.json` reference, precedence, defaults, and example.
- **[Sleepi Safe Shutdown and Probes](Sleepi-Safe-Shutdown-and-Probes):** Idle probes, two-stage re-poll, request veto, and `sleepi --check`.
- **[Sleepi Docker Compose](Sleepi-Docker-Compose):** Owned Compose groups and shared dependencies.
- **[Sleepi Systemd and Admission](Sleepi-Systemd-and-Admission):** Systemd setup, rollback, and Resource Cop `startup_lease` v1.
