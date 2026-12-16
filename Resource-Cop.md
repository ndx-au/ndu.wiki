<!-- ndx-ste-mode: description -->
# Resource Cop

**Resource Cop** (`resource-cop/`, binaries `rcop`, `resource-copd`, `resource-cop-tray`, `resource-cop-ui`) is a Rust memory watchdog, cgroup v2 governor, and storage hygiene guard.
It works with [TMOG (Task Manager OG)](https://tmog.org).

## Observation Compared with Governance

- **Observation mode (`--disable-governor`):** Records telemetry and `history-v1.ring` frames without throttling, freezing, or killing.
- **Governance mode (default):** Runs the 4-tier graduated ladder (L0 Healthy, L1 Advisory, L2 `memory.high` plus `cgroup.freeze`, L3 surgical kill).
- **L0 Healthy:** PSI `some avg10 < 10%`, zram `< 70%`, `/tmp < 1 GiB`. Grants leases normally.
- **L1 Advisory:** Elevated PSI, zram `>= 75%`, swap growth, or `/tmp >= 1 GiB`. `rcop budget` returns constrained (`exit 2`).
- **L2 Containment:** Sustained PSI `some` (`--l2-psi-some`, default `20.0`) or high zram. Tightens `memory.high` and freezes idle scopes.
- **L3 Emergency:** Critical PSI `full` near `systemd-oomd` kill thresholds. Stops one top offender and thaws after `--thaw-cooldown-ms` (`30000`).
- Desktop compositors, display managers, SSH sessions, terminals, and `resource-copd` stay protected.

The NDU suite installer enables `resource-copd --disable-governor` by default.

## CLI Subcommands and Exit Codes

- **`rcop ping [--json]`:** Ping `resource-copd`.
- **`rcop status [--json]`:** Query pressure level, headroom, leases, frozen scopes, and top groups.
- **`rcop budget [OPTIONS] [--json]`:** Pre-flight test (`0` allow, `2` constrained, `3` deny, `1` error).
- **`rcop run --profile <PROFILE> [--wait-lease] -- <CMD...>`:** Run inside a cgroup v2 scope with concurrency limits.
- **`rcop lease <acquire|renew|release|list>`:** Manage daemon-backed build concurrency slots.
- **`rcop freeze <TARGET> [--json]` / `thaw`:** Freeze or thaw an unprotected scope, PID, or process name.
- **`rcop incidents [OPTIONS] [--json]`:** View containment snapshots or offline `history-v1.ring` records.
- **`rcop processes [OPTIONS] [--json]`:** List, group (`signature`, `cgroup`, `mcp`), and `freeze` or `reap` processes.
- **`rcop disk <scan|inventory>`:** Scan caches or inventory completed build outputs.
- **`rcop clean [--dry-run] [--yes] [--json]`:** Clean allowlisted unopened targets after open-FD and symlink checks.
- **`rcop audit [--fix] [--dry-run] [--json]`:** Audit OS and toolchain drift (`zram`, `swappiness`, `/tmp`, `oomd`, Cargo, Docker).
- **`rcop tui [--interval-ms 1000]`:** Open the Ratatui emergency TUI (`< 5 MiB` RSS, `k`/`j` move, `f` freeze, `t` thaw, `q` quit).
- **`rcop mcp` / `rcop skill install --target agents`:** Stdio MCP server (5 tools) and agent `SKILL.md` installer.
- **`rcop install-system` / `uninstall-system`:** Manage system systemd units, slices, and Polkit policy.
- **`rcop version [--json]`:** Print CLI and IPC schema versions.

## Desktop Tray and On-Demand UI

- **`resource-cop-tray` (`< 6 MiB` RSS):** Shows a D-Bus StatusNotifierItem icon and an **Open in TMOG** handoff.
- **`resource-cop-ui` (`0 MiB` closed):** Native `egui` panel launched on demand from the tray. Exits on close.

## Mesh (`meshd`) Interaction

Resource Cop is an **opt-in producer** for [Mesh Daemon](Mesh-Daemon) (off by default).

- Enable via `[mesh] enabled = true` in `config.toml` or launch `resource-copd --mesh --mesh-socket "$XDG_RUNTIME_DIR/resource-cop-in.sock"`.
- Pair with `meshd run --resource-cop-ingress "$XDG_RUNTIME_DIR/resource-cop-in.sock"` as the same user.
- Resource Cop sends newline-delimited v1 summary frames (up to 16 KiB).
- Only `below_advisory` maps to public pressure `normal` (omitted after 60 s staleness). Governor mode and capacity never leave the host.

## Related Pages

- **[Resource Cop Configuration](Resource-Cop-Configuration):** Full TOML and `ui-prefs.json` reference, precedence, and all 4 profiles.
- **[Resource Cop Build Storage](Resource-Cop-Build-Storage):** Build volume reservations, I/O pressure deferral, and open-FD cleanup.
- **[Resource Cop Incident History](Resource-Cop-Incident-History):** `history-v1.ring` and `--previous-boot` post-reset diagnostics.
