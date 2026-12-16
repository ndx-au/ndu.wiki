<!-- ndx-ste-mode: description -->
# Incident Review and Replay

> **Historical manual snapshot.** This page describes the earlier standalone Ops Man. Use the [current Ops Man guide](Ops-Man) for workspace guidance. See the [historical manual index](Historical-Product-Manuals) for all chapters.

Ops Man combines local session events with Resource Cop offline history.
It can save redacted event captures (`--export`) and replay them offline (`--replay`).

<!-- ndx-ste-mode: procedure -->
## Try Incident Fixtures

1. Run the `incident` and `coincidence` fixtures.

```sh
ops-man events --fixture incident --json
ops-man events --fixture coincidence --json
```

<!-- ndx-ste-mode: description -->
- In `incident`, Resource Cop contention and a Sleepi wake deferral share `request-42` (`relationship: "shared_id"`).
- In `coincidence`, two events only share a timestamp (`relationship: "coincident"`).
- Equal timestamps alone never prove causation.

<!-- ndx-ste-mode: procedure -->
## Save and Replay Captures

1. Set `umask 077` so saved captures stay private.

```sh
umask 077
ops-man events --fixture incident --export --json > review.json
```

2. Filter the saved capture offline.

```sh
ops-man events --replay review.json --source sleepi --entity indexer --json
ops-man events --replay review.json --since-ms 1699999988000 --until-ms 1699999990000 --limit 2 --json
```

3. Open the capture in the TUI (Events view 5).

```sh
ops-man tui --replay review.json
```

<!-- ndx-ste-mode: description -->
In the TUI, press **/** and type `request-42` to filter.
Press **Enter** to apply, then **Enter** to inspect.
A `?` mark indicates uncertain ordering (`flags` lists `clock_skew`, `boot_change`, `unknown_boot`, `missing_records`, or `id_conflict`).

## Capture Limits and Redaction

- `--export` writes a v1 JSON report (`data.incident_version = 1`, `data.read_only = true`) with events only.
- `--replay` accepts regular local files up to `1 MiB` and `1,128` events.
- Symlinks, pipes, and incompatible schema majors exit `2`.
- `--replay` cannot run with `--export`, `--samples`, `--controls`, or `--fixture`.
