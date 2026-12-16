<!-- ndx-ste-mode: description -->
# NDX Developer Utilities (NDU)

**NDX Developer Utilities (NDU)** is the unified Rust workspace for NDX developer and operations tools.
Resource Cop, Sleepi, Ops Man, Ops Mon, `ndx-dev-utils`, and `meshd` now live in `ndx-au/ndu`.
Each tool still runs alone without NDU or `meshd`.

## Suite Components

| Component | Role | Manual |
| --- | --- | --- |
| **Resource Cop** | Workstation memory watchdog, build admission, and incident journal. | [Resource Cop](Resource-Cop) |
| **Sleepi** | Native Rust HTTP sleep relay and lifecycle manager. | [Sleepi](Sleepi) |
| **Ops Man** | Read-only operations console and incident replay CLI. | [Ops Man](Ops-Man) |
| **Ops Mon** | Read-only terminal telemetry dashboard for local and SSH hosts. | [Ops Mon](Ops-Mon) |
| **Mesh Daemon** | Opt-in `meshd` v1 summary publisher and LAN/tailnet listener. | [Mesh Daemon](Mesh-Daemon) |
| **Remote Builds** | `ndu build` client for pinned `ndu-build-ssh` workers. | [Remote Builds](Remote-Builds) |

## Released Version and Tested Platforms

The latest published prerelease is **`v0.1.0-alpha.4`** (published `2026-12-16`).
Workspace `main` (`39a9678`) consolidates all four products into one Cargo workspace.

| Target | Build Architecture | Status | Notes |
| --- | --- | --- | --- |
| **Linux (glibc)** | `x86_64`, `aarch64` | Alpha prerelease | Native Rust installer, native Sleepi, and `meshd` run here. |
| **WSL 2 (Linux)** | `x86_64`, `aarch64` | Alpha prerelease | Uses Linux binaries and user systemd units. Qualification open. |
| **macOS 15** | `x86_64`, `aarch64` (`darwin`) | Alpha prerelease | Unnotarized. LaunchAgents work. Live fleet trials remain open. |

> [!NOTE]
> `v0.1.0-alpha.4` ships the native Rust installer, native Rust Sleepi, `ndu build`, and opt-in `meshd`.
> Live fleet trials (`#50`–`#52`, `#67`–`#69`) and public beta (`#60`–`#63`) remain open.
> See [Roadmap and Proposals](Roadmap-and-Proposals) for details.

## Manual Contents

- [Installation](Installation): Native Rust installer (`v0.1.0-alpha.4`), `--rollback`, `--no-services`, `-rm`, and workspace build.
- [Quick Start](Quick-Start): First commands across `ndx-dev-utils`, `rcop`, `sleepi`, `ops-man`, `ops-mon`, and `meshd`.
- [Troubleshooting](Troubleshooting): Auth, checksums, `--rollback`, `-rm`, service errors, and open `ndx-au/ndu` issues.
- [Agent Guide](Agent-Guide): Noninteractive flags (`--replace`, `--quiet`, `--plain`, `--no-services`) and JSON contracts.
- [Roadmap and Proposals](Roadmap-and-Proposals): Workspace `main` (`39a9678`) compared with `v0.1.0-alpha.4`, beta gates, and `map:<product>`.

## Historical product manuals

The [historical product manuals](Historical-Product-Manuals) preserve the standalone Sleepi, Resource Cop, Ops Man and Ops Mon manuals while the beta documentation is refreshed.
