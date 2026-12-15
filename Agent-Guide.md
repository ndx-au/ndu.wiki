<!-- ndx-ste-mode: description -->
# Agent Guide

Agents can install, refresh, and query NDU tools noninteractively using explicit flags.

## Noninteractive Installer Flags

| Flag | Behavior |
| --- | --- |
| `--no-services` | Install binaries only. Skip systemd and LaunchAgent setup. |
| `--replace` | Back up and replace unmanaged files in `~/.local/bin` without prompting. |
| `--quiet` / `-q` | Suppress normal stdout. Write errors to `stderr`. |
| `--force` | Reinstall the current release and Python dependencies. |
| `-rm` / `--uninstall` | Always prompts for confirmation before removing the suite. |

> [!NOTE]
> `-rm` requires interactive confirmation even when `--quiet` is passed.
> Never pipe tokens into `curl` or store GitHub tokens in repository files.

## Recommended Agent Workflow

1. Install binaries only with `--no-services --replace --quiet` when automating test hosts.
2. Never restart `resource-copd` or refresh `ndx-dev-utils` during an active observation trial.
3. Read component JSON contracts instead of scraping TUI output:
   - `rcop budget --json` and `rcop status --json` (`schema_version: 1`).
   - `sleepi status` and `sleepi --check` (JSON output).
   - `ops-man status --json`, `ops-man services --json`, `ops-man doctor --json` (`schema_version: 1`).
   - `ops-mon --check --config <file.json>` (offline test, exit `0` or `2`).

See each component wiki's **Agent Guide** for tool-specific rules.
