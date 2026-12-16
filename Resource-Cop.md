<!-- ndx-ste-mode: description -->
# Resource Cop

**Resource Cop** (`resource-cop/`, binaries `rcop`, `resource-copd`, `resource-cop-tray`, `resource-cop-ui`) is a Rust memory watchdog, cgroup v2 governor, and storage hygiene guard.

## Observation Compared with Governance

- **Observation mode (`--disable-governor`):** Records telemetry and `history-v1.ring` frames without throttling, freezing, or killing.
- **Governance mode (default):** Runs the 4-tier ladder (L0 Healthy, L1 Advisory, L2 `memory.high` + `cgroup.freeze`, L3 surgical kill).
- Desktop compositors, display managers, SSH sessions, terminals, and `resource-copd` stay protected.

The NDU suite installer enables `resource-copd --disable-governor` by default.

## Key CLI Commands and Exit Codes

| Command | Purpose |
| --- | --- |
| `rcop status --json` | Pressure level, RAM/zram/PSI headroom, leases, and top groups. |
| `rcop budget --need-ram 2G --need-disk 1G --kind build --json` | Pre-flight admission (`0` allow, `2` constrained, `3` deny, `1` error). |
| `rcop run --profile rust-build --wait-lease -- <CMD>` | Run inside a cgroup v2 scope with `CARGO_BUILD_JOBS` caps. |
| `rcop lease <acquire\|renew\|release\|list>` | Daemon-backed build concurrency slots. |
| `rcop incidents --history --last 10 --json` | Read `history-v1.ring` offline (or `--previous-boot` after a reset). |
| `rcop disk scan --json` / `rcop clean --dry-run --json` | Scan caches and clean allowlisted unopened files (`--yes` deletes). |
| `rcop tui` | Emergency Ratatui TUI (`< 5 MiB` RSS, `f` freeze, `t` thaw, `q` quit). |
| `rcop mcp` / `rcop skill install --target agents` | Stdio MCP server and agent `SKILL.md` installer. |

## Build Volumes and Startup Admission

Pass `--destination`, `--required-mount`, and `--expected-bytes` on `rcop budget` and `rcop run` to reserve space on a dedicated build volume.
Sustained storage stalls (`>= 15%` I/O PSI and `>= 2` in-flight requests) defer new builds (`io.retry_ms`) without triggering memory kills.
On Linux, `resource-copd` also exposes `startup_lease` v1 on `$XDG_RUNTIME_DIR/resource-cop/daemon.sock` for Sleepi.
See the [Resource Cop Wiki](https://github.com/ndx-au/resource-cop/wiki) for full details.
