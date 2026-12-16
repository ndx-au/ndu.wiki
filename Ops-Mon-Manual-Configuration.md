<!-- ndx-ste-mode: description -->
# Configuration

> **Historical manual snapshot.** This page describes the earlier standalone Ops Mon. Use the [current Ops Mon guide](Ops-Mon) for workspace guidance. See the [historical manual index](Historical-Product-Manuals) for all chapters.

A profile is one UTF-8 JSON object matching `schema/profile-v1.json`.
Only `version` (`1`) and `hosts` (`1`–`64` entries) are required.
Unknown keys, duplicate keys, comments, trailing commas, and `null` values exit `2`.

## Top-Level Fields

| Field | Default | Range or Values |
| --- | --- | --- |
| `version` | Required | `1`. |
| `hosts` | Required | `1`–`64` host objects in display order. |
| `title` | `OPS MON` | `1`–`64` printable characters. |
| `mode` | `grid` | `grid` or `slideshow`. |
| `columns` | `0` | `0` (automatic) or `1`–`8`. |
| `slideSeconds` | `10` | `2`–`3600` seconds per slide. |
| `refreshSeconds` | `5` | `1`–`300` seconds between poll starts. |
| `timeoutSeconds` | `3` | `1`–`30` seconds per SSH or local disk probe. |
| `staleSeconds` | `20` | `2`–`3600`, strictly greater than `refreshSeconds` and `timeoutSeconds`. |
| `parallelism` | `4` | `1`–`16` concurrent worker polls. |
| `metrics` | `["cpu","memory","swap","disk","ioPressure","load"]` | Nonempty unique list of metric names. |
| `thresholds` | `{}` | `{"<metric>": {"warn": N, "critical": N}}` (`0 <= warn < critical <= 100`). |
| `theme` | `auto` | `auto`, `dark`, `light`, or `mono` (`NO_COLOR=1` forces monochrome). |
| `glyphs` | `auto` | `auto`, `ascii`, or `unicode`. |
| `bars` | `true` | Show percentage bar meters. |
| `borders` | `true` | Draw pane borders. |
| `footer` | `true` | Show keybinding footer. |

## Host Entries and Metrics

Each entry in `hosts` needs `id` and either `"local": true` or `"ssh": "<alias>"`.
Optional host fields are `label`, `metrics`, `mount` (default `/`), and `interface`.

Supported metrics are `cpu`, `memory`, `swap`, `disk`, `ioPressure`, `memoryPressure`, `load`, `uptime`, `networkRx`, and `networkTx`.
Thresholds apply to the first six percentage metrics (`!` at `warn`, `!!` at `critical`).
On macOS local hosts, `networkRx`, `networkTx`, `ioPressure`, and `memoryPressure` show `--`.
