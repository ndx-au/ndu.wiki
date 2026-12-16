<!-- ndx-ste-mode: description -->
# CLI

> **Historical manual snapshot.** This page describes the earlier standalone Ops Mon. Use the [current Ops Mon guide](Ops-Mon) for workspace guidance. See the [historical manual index](Historical-Product-Manuals) for all chapters.

`ops-mon` is a single-binary TUI with offline profile validation.

## Flags

| Flag | Behavior |
| --- | --- |
| *(no flags)* | Monitor the local machine using default metrics (`5s` refresh). |
| `--config <FILE>` | Load one UTF-8 JSON profile file. |
| `--check` | Test the profile offline without polling hosts. |
| `-h`, `--help` | Print usage help to `stdout` and exit `0`. |
| `-V`, `--version` | Print `ops-mon 0.1.0` to `stdout` and exit `0`. |

## Exit Codes, `stdout`, and `stderr`

- **Exit `0`:** `--check`, `--help`, `--version`, or normal TUI exit (`q` or `Ctrl+C`).
- **Exit `2`:** Invalid CLI arguments, missing file, or invalid JSON profile (diagnostic on `stderr`, including JSON path such as `$.hosts[1].id`).
- `--check` prints one summary line to `stdout` (for example `Valid Grid profile, 2 hosts, 2s refresh`).
