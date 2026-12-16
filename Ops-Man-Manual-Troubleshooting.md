<!-- ndx-ste-mode: description -->
# Troubleshooting

> **Historical manual snapshot.** This page describes the earlier standalone Ops Man. Use the [current Ops Man guide](Ops-Man) for workspace guidance. See the [historical manual index](Historical-Product-Manuals) for all chapters.

## Exit Code Reference

- **Exit `2` (`invalid`):** Inspect `ops-man --help` and command flags. In `--replay`, use only regular files up to `1 MiB` and `1,128` events.
- **Exit `3` (`partial`):** One provider failed or returned stale data. Run `ops-man doctor --json` to inspect source errors.
- **Exit `4` (`unavailable`):** No usable source responded. For `--host`, make sure `ssh <alias> ops-man version --json` runs cleanly with no banner text on `stdout`.
- **Exit `5` (`refused` / `failed` / `indeterminate`):** Run `ops-man services --id <ID> --json` before acting. Never retry blindly.

## Garbled Display Recovery

If an SSH session disconnects while `ops-man tui` is open, run `stty sane` to restore the terminal.

## Open Upstream Qualification Issues

- [`#14`, `#16`](https://github.com/ndx-au/ops-man/issues/14): Resource Cop passivity and disposable host qualification.
- [`#23`, `#24`](https://github.com/ndx-au/ops-man/issues/23): Isolated SSH and M0 read-only console gates.
- [`#29`, `#30`](https://github.com/ndx-au/ops-man/issues/29): Sleepi structured wait cancellation and M1 action safety.
- [`#39`, `#41`, `#47`](https://github.com/ndx-au/ops-man/issues/41): 1,000-record evidence source, M2 package decision, and operator checklist.
