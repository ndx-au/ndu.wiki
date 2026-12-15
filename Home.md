<!-- ndx-ste-mode: description -->
# NDX Developer Utilities (NDU)

**NDX Developer Utilities (NDU)** coordinates installation and interoperability for four independent developer tools.
Each tool runs alone without NDU or a suite daemon.

## Suite Components

| Component | Role | Wiki |
| --- | --- | --- |
| **Resource Cop** | Workstation memory watchdog, build admission, and incident journal. | [Resource Cop Wiki](https://github.com/ndx-au/resource-cop/wiki) |
| **Sleepi** | Idle HTTP sleep relay and lifecycle manager. | [Sleepi Wiki](https://github.com/ndx-au/sleepi/wiki) |
| **Ops Man** | Read-only operations console and incident replay CLI. | [Ops Man Wiki](https://github.com/ndx-au/ops-man/wiki) |
| **Ops Mon** | Read-only terminal telemetry dashboard for local and SSH hosts. | [Ops Mon Wiki](https://github.com/ndx-au/ops-mon/wiki) |

## Released Version and Tested Platforms

The coordinated prerelease is **`v0.1.0-alpha.3`** (published `2026-12-15`).

| Target | Build Architecture | Status | Notes |
| --- | --- | --- | --- |
| **Linux (glibc)** | `x86_64`, `aarch64` | Alpha prerelease | Tested on Debian and Ubuntu. Desktop tools need a GUI session. |
| **WSL 2 (Linux)** | `x86_64`, `aarch64` | Alpha prerelease | User systemd units work. Live qualification stays open. |
| **macOS 15** | `x86_64`, `aarch64` (`darwin`) | Alpha prerelease | Unnotarized. LaunchAgents work. Live service trials stay open. |

> [!NOTE]
> `init`, `mesh` (`meshd`), the Rust updater, and public beta availability are proposed roadmap items.
> They are not part of `v0.1.0-alpha.3`.
> See [Roadmap and Proposals](Roadmap-and-Proposals) for details.

## Manual Contents

- [Installation](Installation): Reviewed `ndx.au` release compared with GitHub development channel, service setup, `--no-services`, and `-rm`.
- [Quick Start](Quick-Start): First commands across all four tools with expected output.
- [Troubleshooting](Troubleshooting): Login errors, checksum failures, conflicting files, and rollback.
- [Agent Guide](Agent-Guide): Noninteractive flags (`--replace`, `--quiet`, `--no-services`) and exit codes.
- [Roadmap and Proposals](Roadmap-and-Proposals): Proposed `init`, `mesh v1`, Rust installer, and beta gates.
