<!-- ndx-ste-mode: description -->
# Ops Mon Manual

> **Historical manual snapshot.** This page describes the earlier standalone Ops Mon. Use the [current Ops Mon guide](Ops-Mon) for workspace guidance. See the [historical manual index](Historical-Product-Manuals) for all chapters.

**Ops Mon** (`ops-mon`) is a read-only terminal telemetry dashboard.
It compares up to 64 hosts in a **grid** or rotates through them in a **slideshow**.
One executable polls the local machine and remote Linux hosts through SSH aliases.
It keeps readings in memory and needs no daemon, database, or remote agent.

## Released Version and Tested Platforms

Ops Mon is at **`v0.1.0-alpha.3`** (published `2026-12-15`).

| Target | Build Architecture | Status | Notes |
| --- | --- | --- | --- |
| **Linux (glibc)** | `x86_64`, `aarch64` | Alpha prerelease | Local `procfs` and SSH polling work. Physical Moshi trial open (`#19`, `#20`). |
| **macOS 15** | `x86_64`, `aarch64` (`darwin`) | Alpha prerelease | Unnotarized. Omits local network and PSI metrics. Polls remote Linux via SSH. |

## Manual Contents

- [Installation](Ops-Mon-Manual-Installation): NDU suite install (`ndx-dev-utils`), `--no-services`, `-rm`, and Cargo release build.
- [Quick Start](Ops-Mon-Manual-Quick-Start): Bare local launch, `--check`, and `panes.json`, `herdr.json`, and `moshi.json` checks.
- [Configuration](Ops-Mon-Manual-Configuration): `profile-v1.json` fields, local and SSH targets, metrics, thresholds, and themes.
- [CLI](Ops-Mon-Manual-CLI): `--config`, `--check`, `--help`, `--version`, stdout, stderr, and exit codes `0` and `2`.
- [TUI](Ops-Mon-Manual-TUI): Grid, Slideshow, Focus mode, keys, `24×8` minimum, and Herdr compared with Moshi evidence.
- [Integration](Ops-Mon-Manual-Integration): Agentless SSH, boundaries compared with [Ops Man](Ops-Man-Manual-Home), and proposed `mesh` work.
- [Troubleshooting](Ops-Mon-Manual-Troubleshooting): `OFFLINE`, `FAILED`, `STALE`, `--` metrics, 256 KiB cap, and open issues (`#19`–`#21`).
- [Agent Guide](Ops-Mon-Manual-Agent-Guide): Offline `--check --config` validation and profile rules.
- [SSH Remote Monitoring](Ops-Mon-Manual-SSH-Remote-Monitoring): Batch-mode OpenSSH polling and status labels.
