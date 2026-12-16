<!-- ndx-ste-mode: description -->
# Agent Guide

Agents can install, refresh, and query NDU tools noninteractively using explicit flags.

## Noninteractive Installer Flags

| Flag | Behavior |
| --- | --- |
| `--no-services` | Install binaries only. Skip systemd and LaunchAgent setup. |
| `--replace` | Back up and replace unmanaged files in `~/.local/bin` without prompting. |
| `--quiet` / `-q` | Suppress normal stdout. Write errors to `stderr`. |
| `--plain` | Omit terminal artwork (`NO_COLOR` selects the ASCII mark). |
| `--force` | Reinstall the current release. |
| `--rollback` | Restore the previous installed suite files. |
| `-rm` / `--uninstall` | Always prompts for confirmation before removing the suite. |

> [!NOTE]
> `-rm` requires interactive confirmation even when `--quiet` is passed.
> Never pipe tokens into `curl` or store GitHub tokens in repository files.

## JSON Contracts and Agent Rules

- **Resource Cop:** Run `rcop budget --json` and `rcop status --json` (`schema_version: 1`, `0`/`2`/`3`/`1`).
- **Sleepi:** Run `sleepi status` and `sleepi --check` (JSON output). Never enable auto-sleep without verification.
- **Ops Man:** Run `ops-man status --json`, `ops-man services --json`, `ops-man doctor --json` (never automate TUI).
- **Ops Mon:** Run `ops-mon --check --config <file.json>` (offline test, exit `0` or `2`).
- **Mesh Daemon:** Run `meshd status --json` and `meshd peers --json` (off by default).
