<!-- ndx-ste-mode: description -->
# Agent Guide

Agents can install, refresh, and query NDU tools noninteractively using explicit flags.

## Noninteractive Installer Flags

- **`--no-services`:** Skip systemd and LaunchAgent setup. Use `--binaries-only` to skip both services and skill refresh.
- **`--replace`:** Back up and replace unmanaged files in `~/.local/bin` without prompting.
- **`--quiet` / `-q`:** Suppress normal stdout. Write errors to `stderr`.
- **`--plain`:** Omit terminal artwork (`NO_COLOR` selects the ASCII mark).
- **`--force`:** Reinstall the current release.
- **`--rollback`:** Restore the previous installed suite files.
- **`-rm` / `--uninstall`:** Always prompts for confirmation before removing the suite (even with `--quiet`).
- **`--install-skills` / `--update-skills` / `--remove-skills` / `--list-skills`:** Manage the seven NDU skills on `main`. Add `--skill-harness <NAME>` (`agents`, `codex`, `claude`, `opencode`, `agy`). See [Agent Skills](Agent-Skills).

> [!NOTE]
> Never pipe tokens into `curl` or store GitHub tokens in repository files.

## JSON Contracts and Agent Rules

- **Resource Cop:** Run `rcop budget --json` (`0` allow, `2` constrained, `3` deny, `1` error) and `rcop status --json`. Use `rcop mcp` or `rcop skill install --target agents`.
- **Sleepi:** Run `sleepi status` and `sleepi --check` (JSON output). Never enable automatic sleep without running onboarding checks.
- **Ops Man:** Run `ops-man status --json`, `ops-man services --json`, and `ops-man doctor --json`. Never automate `ops-man tui` or retry exit `5` blindly.
- **Ops Mon:** Run `ops-mon --check --config <file.json>` (offline test, exit `0` or `2`). Never launch `ops-mon` TUI in a non-interactive shell.
- **Mesh Daemon:** Run `meshd status --json` and `meshd peers --json` (`meshd` is off by default).
