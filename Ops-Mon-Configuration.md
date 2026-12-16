<!-- ndx-ste-mode: description -->
# Ops Mon Configuration

Ops Mon reads one UTF-8 JSON profile matching `schema/profile-v1.json`.
Unknown keys, duplicate JSON keys, comments, trailing commas, and `null` values exit `2`.

## File Locations and Precedence

Ops Mon has **no auto-loaded configuration file on disk**.

1. **Built-in embedded default:** Bare `ops-mon` runs `{"version":1,"hosts":[{"id":"local","local":true}]}` with schema defaults.
2. **Explicit `--config <FILE>`:** Overrides the embedded profile. Missing or invalid files exit `2` with no fallback.
3. **Per-host `hosts[].metrics`:** Replaces the top-level `metrics` array for that host.
4. **CLI and environment overrides:** `--mesh` enables mesh subscription even when the profile omits `"mesh": true`. `NO_COLOR` forces monochrome over any `theme`.

Test any profile offline with `ops-mon --check --config <FILE>`.

## Top-Level Fields

- **`version`** (required integer): Must be `1`.
- **`hosts`** (required array of `1`–`64` host objects): Hosts in display order.
- **`$schema`** (optional string): Editor schema reference (ignored at runtime).
- **`title`** (string `1`–`64` chars, default `"OPS MON"`): Top-row title.
- **`mode`** (`"grid"` | `"slideshow"`, default `"grid"`): Initial view mode.
- **`columns`** (integer `0`–`8`, default `0`): Maximum grid columns (`0` = automatic).
- **`slideSeconds`** (integer `2`–`3600`, default `10`): Seconds per slide in slideshow mode.
- **`refreshSeconds`** (integer `1`–`300`, default `5`): Seconds between host poll starts.
- **`timeoutSeconds`** (integer `1`–`30`, default `3`): Per-host SSH or local disk probe timeout.
- **`staleSeconds`** (integer `2`–`3600`, default `20`): Must be strictly greater than both `refreshSeconds` and `timeoutSeconds`.
- **`parallelism`** (integer `1`–`16`, default `4`): Concurrent worker polls.
- **`metrics`** (nonempty unique array, default `["cpu","memory","swap","disk","ioPressure","load"]`): Default metrics per host.
- **`theme`** (`"auto"` | `"dark"` | `"light"` | `"mono"`, default `"auto"`): Color palette.
- **`glyphs`** (`"auto"` | `"ascii"` | `"unicode"`, default `"auto"`): Border and bar character set.
- **`bars` / `borders` / `footer`** (booleans, default `true`): Toggle percentage bars, borders, and footer hints.
- **`mesh`** (boolean, default `false`): Opt in to user-scoped `meshd` subscription.

## `collection` Object (Optional)

- **`profile`** (`"default"` | `"constrained"`, default `"default"`): Collection resource profile.
- **`retryBaseSeconds`** (integer `1`–`300`): Initial SSH retry backoff.
- **`retryMaxSeconds`** (integer `1`–`3600`): Maximum SSH retry backoff.
- **`retryMaxAttempts`** (integer `1`–`16`): Maximum retry attempts.
- **`sshReuse`** (boolean): Reuse SSH control connections.
- **`controlPersistSeconds`** (integer `5`–`600`): SSH `ControlPersist` duration.
- **`compact` / `compression`** (booleans): Compact output and SSH compression toggles.

## `hosts[]` Entries and Metrics

Each entry requires `id` (`[A-Za-z0-9][A-Za-z0-9._-]{0,62}`) and **either** `"local": true` **or** `"ssh": "<alias>"`:

- **`label`** (string `1`–`64` chars, defaults to `id`): Display name.
- **`metrics`** (nonempty unique array): Per-host metric override.
- **`mount`** (absolute path without `..`, default `"/"`): Exact mount point for `disk`.
- **`interface`** (identifier): Exact NIC name for `networkRx` and `networkTx` (omit to sum all non-`lo` NICs).

Valid metric names: `cpu`, `memory`, `swap`, `disk`, `ioPressure`, `memoryPressure`, `load`, `uptime`, `networkRx`, `networkTx`.
`thresholds` (`{"<metric>": {"warn": N, "critical": N}}`, `0 <= warn < critical <= 100`) apply to `cpu`, `memory`, `swap`, `disk`, `ioPressure`, and `memoryPressure` (`!` at `warn`, `!!` at `critical`).

## Example Profile

```json
{
  "version": 1,
  "title": "Build floor",
  "mode": "grid",
  "columns": 2,
  "refreshSeconds": 5,
  "staleSeconds": 20,
  "metrics": ["cpu", "memory", "disk", "ioPressure"],
  "thresholds": {"memory": {"warn": 80, "critical": 95}},
  "hosts": [
    {"id": "desk", "label": "Workspace", "local": true},
    {"id": "build-a", "ssh": "builder-a", "mount": "/work"}
  ]
}
```
