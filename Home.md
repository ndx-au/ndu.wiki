<!-- ndx-ste-mode: description -->
# NDX Developer Utilities (NDU)

**NDX Developer Utilities (NDU)** is the unified Rust workspace for NDX developer and operations tools.
Resource Cop, Sleepi, Ops Man, Ops Mon, `ndx-dev-utils`, and `meshd` live in `ndx-au/ndu`.
Each tool still runs alone without NDU or `meshd`.

## Suite Components

- **[Resource Cop](Resource-Cop):** Workstation memory watchdog, build admission, and incident journal.
- **[Sleepi](Sleepi):** Native Rust HTTP sleep relay and lifecycle manager.
- **[Ops Man](Ops-Man):** Read-only operations console and incident replay CLI.
- **[Ops Mon](Ops-Mon):** Read-only terminal telemetry dashboard for local and SSH hosts.
- **[Mesh Daemon](Mesh-Daemon):** Opt-in `meshd` v1 summary publisher and LAN or tailnet listener.
- **[Remote Builds](Remote-Builds):** `ndu build` client for pinned `ndu-build-ssh` workers.

## Released Version and Tested Platforms

Install the public alpha from any directory. See [Installation](Installation) for upgrades and service options.

```sh
curl -fsSL https://raw.githubusercontent.com/ndx-au/ndu/main/install.sh | sh
```

- **Linux (`x86_64` and `aarch64`, glibc):** Alpha prerelease. Native Rust installer, native Sleepi, and `meshd` run here.
- **WSL 2 (`x86_64` and `aarch64`, Linux):** Alpha prerelease. Uses Linux binaries and user systemd units. Qualification stays open.
- **macOS 15 (`x86_64` and `aarch64`, `darwin`):** Alpha prerelease. Unnotarized. LaunchAgent support awaits live qualification. Live fleet trials stay open.

> [!NOTE]
> `v0.1.0-alpha.5` ships the native Rust installer, native Rust Sleepi, `ndu build`, and opt-in `meshd`.
> Live fleet trials (`#50`–`#52`, `#67`–`#69`) and public beta (`#60`–`#63`) remain open.
> See [Roadmap and Proposals](Roadmap-and-Proposals) for details.

## Configuration Files at a Glance

- **Resource Cop:** TOML at `$XDG_CONFIG_HOME/resource-cop/config.toml` and `/etc/resource-cop/policy.toml`, plus `--config`. See [Resource Cop Configuration](Resource-Cop-Configuration).
- **Sleepi:** JSON at `~/.sleepi/config.json` and `/etc/sleepi/config.json`, plus `--config`. See [Sleepi Configuration](Sleepi-Configuration).
- **Ops Mon:** JSON profile passed with `--config <FILE>`. Fleet-capable `--sample-all` uses `${XDG_CONFIG_HOME:-$HOME/.config}/ndu/hosts.json` by default. See [Ops Mon Configuration](Ops-Mon-Configuration).
- **Ops Man:** No configuration file of its own. Configured via environment variables, `~/.ssh/config`, and CLI flags. See [Ops Man](Ops-Man).
- **Mesh Daemon (`meshd`):** No configuration file of its own. Configured via CLI flags, `XDG_RUNTIME_DIR`, and systemd unit flags. See [Mesh Daemon](Mesh-Daemon).
- **NDU Installer (`ndx-dev-utils`):** No configuration file of its own. Configured via CLI flags and environment variables. See [Installation](Installation).

## Manual Contents

- **[Installation](Installation):** Native Rust installer (`v0.1.0-alpha.5`), `--rollback`, `--no-services`, `-rm`, and workspace build.
- **[Quick Start](Quick-Start):** First commands across `ndx-dev-utils`, `meshd`, `rcop`, `sleepi`, `ops-man`, and `ops-mon`.
- **[Troubleshooting](Troubleshooting):** Auth, checksums, `--rollback`, `-rm`, service errors, and open `ndx-au/ndu` issues.
- **[Agent Skills](Agent-Skills):** Fleet observation, specialist workflows, and installer skill management.
- **[Agent Guide](Agent-Guide):** Noninteractive flags (`--replace`, `--quiet`, `--plain`, `--no-services`) and JSON contracts.
- **[Roadmap and Proposals](Roadmap-and-Proposals):** Qualification and release history, beta gates, and `map:<product>`.
