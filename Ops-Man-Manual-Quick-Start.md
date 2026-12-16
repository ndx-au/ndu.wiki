<!-- ndx-ste-mode: procedure -->
# Quick Start

> **Historical manual snapshot.** This page describes the earlier standalone Ops Man. Use the [current Ops Man guide](Ops-Man) for workspace guidance. See the [historical manual index](Historical-Product-Manuals) for all chapters.

Run these commands without local daemons to test `ops-man` `v0.1.0-alpha.3`.

1. Print the version JSON (`exit 0`).

```sh
ops-man version --json
```

Expected output:

```json
{"schema_version":1,"command":"version","mode":"live","host":"local","collected_ms":1797304228183,"outcome":"ok","sources":{},"data":{"version":"0.1.0"},"errors":[]}
```

2. Inspect local provider discovery with `doctor --json` (`exit 0`).

```sh
ops-man doctor --json
```

3. Test partial and missing provider exit codes (`exit 3` and `exit 4`).

```sh
ops-man status --fixture partial --json
ops-man status --fixture none --json
```

`partial` exits `3` (`outcome: "partial"`).
`none` exits `4` (`outcome: "unavailable"`).

4. Open the offline demo console.

```sh
ops-man tui --fixture demo
```

Press `Enter` on Overview to inspect why `indexer` waits, `Esc` to return, `?` for help, and `q` to quit.
