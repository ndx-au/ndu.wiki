<!-- ndx-ste-mode: description -->
# Agent Guide

> **Historical manual snapshot.** This page describes the earlier standalone Ops Man. Use the [current Ops Man guide](Ops-Man) for workspace guidance. See the [historical manual index](Historical-Product-Manuals) for all chapters.

Agents must use the `--json` CLI and never automate `ops-man tui`.

## v1 JSON Contract Rules

1. Run `ops-man capabilities --json` and `ops-man doctor --json` first to inspect available providers.
2. Make sure `schema_version` has major `1` and inspect the process exit code (`0`, `2`, `3`, `4`, `5`).
3. Treat `null` and missing keys as unknown, never as zero.
4. Never infer build admission from Resource Cop `historical: true` frames.
5. Never parse human prose for action permissions. Inspect `can_wake` and `can_cancel`.
6. Never retry exit code `5` (`indeterminate`) blindly. Run `ops-man services --id <ID> --json` first.
