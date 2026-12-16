<!-- ndx-ste-mode: description -->
# Configuration

> **Historical manual snapshot.** This page describes the earlier standalone Ops Man. Use the [current Ops Man guide](Ops-Man) for workspace guidance. See the [historical manual index](Historical-Product-Manuals) for all chapters.

Ops Man needs no configuration file of its own.
It discovers `rcop` and `sleepi` on `PATH` and reads passive outputs.

## Provider Discovery and Environment Variables

- **Resource Cop history (default):** Runs `rcop incidents --history --last 10 --json` against the user journal.
- **`OPS_MAN_RCOP_SNAPSHOT`:** Path to an operator-published v1 status JSON file on a local filesystem (stale after 15 s).
- **`OPS_MAN_HISTORY_LIMIT`:** Number of offline history records to request (default `10`, range `1`–`1000`, 1 MiB cap).
- **Sleepi:** Runs `sleepi status` (stale after 30 s, missing `~/.sleepi/config.json` reports `unsupported`).

## SSH Alias Rules

For remote queries (`--host <ALIAS>`), Ops Man uses your existing SSH client configuration.

- Aliases must start with an ASCII letter or digit and use `[A-Za-z0-9._-]` (up to 63 bytes).
- `local` is reserved.
- Host keys must already be trusted for non-interactive SSH.
