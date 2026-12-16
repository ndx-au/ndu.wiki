<!-- ndx-ste-mode: description -->
# Remote SSH Targets

> **Historical manual snapshot.** This page describes the earlier standalone Ops Man. Use the [current Ops Man guide](Ops-Man) for workspace guidance. See the [historical manual index](Historical-Product-Manuals) for all chapters.

Ops Man can query other Linux hosts over SSH in read-only mode.
Each remote host needs `ops-man` (v1) on its non-interactive `PATH`.
You also need a trusted SSH alias with a known host key and non-interactive authentication.

<!-- ndx-ste-mode: procedure -->
## CLI Usage

Query one alias per CLI command.

```sh
ops-man capabilities --host east --json
ops-man status --host east --json
ops-man services --host west --id cache --json
ops-man events --host east --source rcop --limit 10 --json
```

<!-- ndx-ste-mode: description -->
Alias rules:

- Start with an ASCII letter or digit and use `[A-Za-z0-9._-]` (up to 63 bytes).
- `local` is reserved.
- SSH mode forbids `--controls`, `--confirm`, `--fixture`, `--export`, `--replay`, and `--samples`.

## Multi-Host TUI (`ops-man tui --host ...`)

Pass up to 8 distinct aliases to `ops-man tui`:

```sh
ops-man tui --host east --host west
```

- Press **[** and **]** to switch between local and remote tabs.
- Each tab keeps its own view, filter, and selection.
- Only the highlighted tab polls (5 s deadline, 1 MiB limit, backoff up to 40 s).

## Troubleshooting

- **Exit `4` (`unavailable`):** Make sure `ssh <alias> ops-man version --json` runs non-interactively without banner text on `stdout`.
- **Clock uncertainty:** Remote events set `data.clock_uncertain` because timestamps across hosts cannot prove causation.
