<!-- ndx-ste-mode: description -->
# Integration

> **Historical manual snapshot.** This page describes the earlier standalone Ops Man. Use the [current Ops Man guide](Ops-Man) for workspace guidance. See the [historical manual index](Historical-Product-Manuals) for all chapters.

## Resource Cop (Passive Reads)

Ops Man reads `rcop incidents --history --last 10 --json` or `OPS_MAN_RCOP_SNAPSHOT`.
It avoids `rcop status` and `rcop budget` because those paths can reap expired leases.
Historical frames carry `historical: true` and never grant build admission.

## Sleepi Controls and Limits

Ops Man reads `sleepi status` (30 s freshness limit).
With `--controls`, it can preview and dispatch `wake` on local Linux services.
Capacity-wait cancellation (`cancel`) is refused until Sleepi exposes structured `can_cancel` permission (`#29`).

## Remote SSH Boundaries

Remote queries (`--host <ALIAS>`) are strictly read-only.
SSH mode forbids `--controls`, `--confirm`, `--fixture`, `--export`, `--replay`, and `--samples`.
See [Remote SSH Targets](Ops-Man-Manual-Remote-SSH-Targets) for details.

---

## Roadmap and Proposed Features (Not in `v0.1.0-alpha.3`)

- **`mesh` / `meshd` v1:** Planned NDU suite telemetry sharing (`--mesh`) is proposed in `ndx-au/ndu` and not released in `v0.1.0-alpha.3`.
- **Open upstream dependencies:** Passive Resource Cop snapshot (`#14`, `#16`), Sleepi `can_cancel` (`#29`), and 1,000-record history (`#39`) remain open.
