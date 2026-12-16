<!-- ndx-ste-mode: description -->
# Integration

> **Historical manual snapshot.** This page describes the earlier standalone Ops Mon. Use the [current Ops Mon guide](Ops-Mon) for workspace guidance. See the [historical manual index](Historical-Product-Manuals) for all chapters.

## Agentless SSH Monitoring

Ops Mon polls remote Linux hosts over OpenSSH batch mode without installing a remote daemon or temporary file.
See [SSH Remote Monitoring](Ops-Mon-Manual-SSH-Remote-Monitoring) for prerequisites and the 256 KiB reply cap.

## Ops Mon Compared with Ops Man

| Aspect | Ops Mon (`ops-mon`) | Ops Man (`ops-man`) |
| --- | --- | --- |
| **Role** | Read-only live telemetry dashboard. | Software factory operations console. |
| **Sources** | Direct `procfs` and agentless SSH. | [Resource Cop](Resource-Cop-Manual-Home) and [Sleepi](Sleepi-Manual-Home). |
| **Actions** | None (strictly read-only). | Opt-in Sleepi wake and cancel (`--controls`). |
| **Output** | Interactive TUI only. | Interactive TUI, `--json` CLI, and replay. |

---

## Roadmap and Proposed Features (Not in `v0.1.0-alpha.3`)

- **`mesh` / `meshd` v1 (`--mesh`):** Ops Mon is planned as the first `meshd` producer and consumer in `ndx-au/ndu` P02–P04.
- **`--mesh` is not in `v0.1.0-alpha.3`:** Plain `ops-mon` never opens network listeners or announces peers.
