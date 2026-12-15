<!-- ndx-ste-mode: description -->
# Roadmap and Proposals

> [!IMPORTANT]
> Every feature on this page is **proposed or in development**.
> None of these features exist in the `v0.1.0-alpha.3` release.

## Planned Suite Increments (`ndx-au/ndu` M0)

| Phase | Proposed Scope |
| --- | --- |
| **P00–P01** | Separate installer and tool manifests, Rust updater for Linux/macOS/WSL 2, and signed manifests. |
| **P02** | `mesh v1` JSON Schemas, golden vectors, and read-only provider adapters. |
| **P03–P04** | Rust `meshd` daemon with opt-in LAN mDNS and tailnet peer discovery (`--mesh` flag). |
| **P05** | Shared branding assets (`24`, `48`, and `80` cell marks) and wiki navigation. |
| **P06** | Public beta readiness: anonymous public installs without `gh auth login`, license audit, and redaction review. |

## Draft `mesh v1` Exposure and Disablement Rules

From `protocol/README.md` (draft only, not in `v0.1.0-alpha.3`).

- **Off by default:** Running a plain command or installer never starts `meshd` or opens network listeners.
- **Opt-in only:** Explicit `--mesh` starts ephemeral sharing that stops when the last subscriber exits.
- **Persistent disablement:** `meshd enable` and `meshd disable` will control headless persistence, and `meshd stop` will stop sharing.
- **Privacy boundary:** Draft payloads omit hostnames, IP addresses, process names, `argv`, paths, journals, and raw logs.

## Proposed `init` and Public Beta

- **`init`:** Proposed unified initialization ergonomics remain unimplemented in `v0.1.0-alpha.3`.
- **Public availability:** `ndu`, `ops-man`, and `ops-mon` remain private repositories until P06 beta sign-off.
