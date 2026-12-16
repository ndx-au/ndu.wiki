<!-- ndx-ste-mode: description -->
# Resource Cop Configuration

`resource-copd` uses TOML configuration files (`config.toml` and `policy.toml`).
`resource-cop-ui` stores its window scale in `ui-prefs.json`.
Unknown TOML keys are rejected (`deny_unknown_fields`).

## File Locations

- **User configuration:** `$XDG_CONFIG_HOME/resource-cop/config.toml` (fallback `~/.config/resource-cop/config.toml`).
- **System policy override:** `/etc/resource-cop/policy.toml`.
- **Explicit daemon file:** `resource-copd --config <PATH>` (fails if missing).
- **Desktop UI preferences:** `$XDG_CONFIG_HOME/resource-cop/ui-prefs.json` (fallback `~/.config/resource-cop/ui-prefs.json`).

## Precedence (Lowest to Highest)

1. Hardware-proportional defaults for the resolved `[general].profile`.
2. User `config.toml` (if present).
3. System `/etc/resource-cop/policy.toml` (if present). It overrides user values, including `profile`.
4. Explicit `resource-copd --config <PATH>` (replaces both user and system file lookup).
5. `resource-copd` CLI flags (`--socket`, `--incidents-dir`, `--watch-cgroup`, `--disable-governor`, `--thaw-cooldown-ms`, `--l2-psi-some`, `--mesh`, `--mesh-socket`).

## Built-In Profiles (`[general].profile`)

- **`balanced` (default):** `containers` 45%, `builds` 50%, `max_concurrent_builds` 2, `cpu_quota_percent` 100, `io_weight` 100, `freeze_background_apps` `false`, `pause_background_indexers` `false`, `max_mcp_dupes` 4, `auto_freeze_idle_minutes` unset.
- **`agent-swarm`:** `containers` 40%, `builds` 35%, `max_concurrent_builds` 1, `cpu_quota_percent` 100, `io_weight` 100, `freeze_background_apps` `false`, `pause_background_indexers` `false`, `max_mcp_dupes` 2, `auto_freeze_idle_minutes` `15`.
- **`build-sprint`:** `containers` 35%, `builds` 70%, `max_concurrent_builds` 2, `cpu_quota_percent` 100, `io_weight` 200, `freeze_background_apps` `true`, `pause_background_indexers` `true`, `max_mcp_dupes` 4, `auto_freeze_idle_minutes` `10`.
- **`quiet-battery`:** `containers` 30%, `builds` 40%, `max_concurrent_builds` 1, `cpu_quota_percent` 50, `io_weight` 25, `freeze_background_apps` `false`, `pause_background_indexers` `true`, `max_mcp_dupes` 3, `auto_freeze_idle_minutes` `10`.

## Full Parameter Reference (`config.toml` / `policy.toml`)

### `[general]`

- **`profile`** (`"balanced"` | `"agent-swarm"` | `"build-sprint"` | `"quiet-battery"`, default `"balanced"`): Active resource profile.

### `[cargo]`

- **`jobs`** (positive integer, hardware default `clamp(ram_gib / 3, min(2, cores - 2), max(1, cores - 2))`): Default Cargo build job count.

### `[containers]`

- **`memory_max_percent`** (integer `1`–`95`, profile default): Hard memory cap for container slices as a percentage of host RAM.

### `[builds]`

- **`memory_high_percent`** (integer `1`–`95`, profile default): Soft `memory.high` throttle for build slices as a percentage of host RAM.
- **`max_concurrent_builds`** (positive integer, profile default): Maximum concurrent build leases.
- **`cpu_quota_percent`** (integer `1`–`100`, profile default): CPU quota limit for build slices.
- **`io_weight`** (integer `1`–`10000`, profile default): Block I/O weight for build slices.
- **`freeze_background_apps`** (boolean, profile default): Freeze idle background applications during builds.
- **`pause_background_indexers`** (boolean, profile default): Pause background indexers during builds.

### `[agents]`

- **`max_mcp_dupes`** (positive integer, profile default): Duplicate MCP/LSP instance threshold before containment flags them.
- **`auto_freeze_idle_minutes`** (optional positive integer, profile default): Minutes of inactivity before idle agent scopes freeze.

### `[tmpfs]`

- **`warn_gib`** (positive float, default `min(1.5, 10% of host RAM)`): `tmpfs` usage warning threshold in GiB.

### `[mesh]`

- **`enabled`** (boolean, default `false`): Opt-in local passive `meshd` IPC publication.
- **`meshd_socket`** (optional path string, default `None`): Producer ingress socket path (such as `$XDG_RUNTIME_DIR/resource-cop-in.sock`).
- **`export_interval_ms`** (positive integer, default `5000`): Publication interval in milliseconds.

## UI Preferences (`ui-prefs.json`)

- **`ui_scale`** (float, default `1.25`, clamped to `0.85`–`2.50`): Scale factor for `resource-cop-ui`.

## Example `config.toml`

```toml
[general]
profile = "balanced"

[cargo]
jobs = 4

[builds]
memory_high_percent = 50
max_concurrent_builds = 2

[agents]
max_mcp_dupes = 3

[mesh]
enabled = false
export_interval_ms = 5000
```
