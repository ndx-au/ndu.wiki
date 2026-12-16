<!-- ndx-ste-mode: description -->
# Agent Guide

> **Historical manual snapshot.** This page describes the earlier standalone Ops Mon. Use the [current Ops Mon guide](Ops-Mon) for workspace guidance. See the [historical manual index](Historical-Product-Manuals) for all chapters.

`ops-mon` is an interactive TUI with no `--json` telemetry output.
Agents can write and test profiles offline for human operators.

## Profile Rules for Agents

1. Test every profile with `ops-mon --check --config <file.json>`.
2. Expect exit `0` on valid profiles and exit `2` with the failing JSON path on `stderr` for invalid profiles.
3. Never write comments, trailing commas, unknown keys, duplicate keys, or `null` values in JSON profiles.
4. Keep `staleSeconds` strictly greater than both `refreshSeconds` and `timeoutSeconds`.
5. Never launch `ops-mon` TUI in a non-interactive agent shell.
