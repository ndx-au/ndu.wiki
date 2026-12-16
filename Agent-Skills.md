<!-- ndx-ste-mode: description -->
# Agent Skills

NDU includes seven agent skills on `main` (`866b595`).
Use `$ndu` for a fleet health report, targeted diagnosis, or timed monitoring.
Use a specialist skill for a task that concerns one tool.

> [!NOTE]
> These skills live in the `ndx-au/ndu` repository checkout at `main` (`866b595`).
> The skill manager flags and `ops-mon --sample-all` need a build from `main`.
> No new release has been published since `v0.1.0-alpha.4`.
> Live macOS, WSL, and constrained-network qualification remain open under `#138`.

## Seven NDU Skills

- **`$ndu`:** Fleet-wide health report, comparisons, time-bounded monitoring, contextual commands, and prioritized recommendations.
- **`$ndu-rcop`:** Resource Cop pressure snapshots, service counters, incident history, and guarded builds.
- **`$ndu-sleepi`:** Sleepi service activity, configuration testing, and resource conservation steps.
- **`$ndu-ops-man`:** Local and configured remote operational diagnostics and provider observations.
- **`$ndu-ops-mon`:** Host profiles, JSON telemetry samples, and terminal dashboard views.
- **`$ndu-build`:** Remote build suitability and Rust work on approved `ndu-build-ssh` workers.
- **`$ndu-install`:** Installation, repair, rollback, updates, and skill ownership management.

## Discover and Manage Skills

In an `ndx-au/ndu` checkout, all seven skills are available through `.agents/skills` and `.claude/skills`.
Outside the checkout, a suite build with skill management installs them into supported agent harnesses.
Inspect `ndx-dev-utils --help` first because earlier alpha binaries lack these flags.

```sh
ndx-dev-utils --help
ndx-dev-utils --install-skills
ndx-dev-utils --list-skills
ndx-dev-utils --update-skills
ndx-dev-utils --remove-skills
```

### Installer Skill Flags

- **`--install-skills`:** Install the seven skills and opt in to suite skill refresh.
- **`--list-skills`:** Show available skills and their ownership state.
- **`--update-skills`:** Refresh managed skills on opted-in harnesses.
- **`--remove-skills`:** Remove unmodified managed skills and opt out.
- **`--skill-harness <NAME>`:** Select a target harness (`agents`, `codex`, `claude`, `opencode`, or `agy`). Repeat this flag for multiple targets.

Installation is opt-in.
With no `--skill-harness` flag, `ndx-dev-utils` inspects existing harness directories (`~/.agents/skills`, `~/.codex/skills`, `~/.claude/skills`, `~/.config/opencode/skills`, and `~/.gemini/antigravity-cli/skills`).
The skill manager tracks ownership with SHA-256 digests in `manifest.json`.
It preserves unowned files and locally modified skill directories.
A standalone Resource Cop installation can still install `ndu-rcop` with `rcop skill install`.

## Observe the Local Host and Configured Fleet

```text
$ndu Report fleet health, then show useful details for the hosts that need attention.
$ndu Compare the local machine and my named lab profile.
$ndu Monitor the configured hosts for two minutes and flag persistent I/O pressure.
$ndu Inspect this machine only and explain why its fans spin up during builds.
```

`ops-mon --sample-all` reads the local machine and configured remote SSH hosts in one JSON snapshot.
The default v1 profile path is `${XDG_CONFIG_HOME:-$HOME/.config}/ndu/hosts.json`.
With no default file, `ops-mon --sample-all` returns one local reading.
Test a profile file with `ops-mon --check --config <FILE>`, and select it with `ops-mon --sample-all --config <FILE>`.
Use `ops-mon --sample` for a local-only JSON reading.
These commands use configured OpenSSH connections, while `meshd` stays a separate opt-in.

For remote provider details, run `ops-man status --host <ALIAS> --json` when `ops-man` is installed on the host.
Provider support varies by installed release.
`ops-man doctor --json` can read offline Resource Cop history even when an older `rcop` lacks `snapshot`.
A missing Sleepi configuration gives no live service evidence.
Keep measured zeroes as zeroes, and report stale, missing, or unsupported readings separately.

Passive diagnosis never starts `meshd`, changes configuration, restarts services, or submits builds.
Network rates measure live traffic, not link bandwidth.
Host telemetry alone cannot measure fan speed or hardware temperature.

## Verification Status

On `main` (`866b595`), all nine GitHub CI workflows passed.

- **Ops Mon suite:** `67` Ops Mon tests passed.
- **Installer suite:** `29` installer tests passed.
- **Skill checks:** All seven skills passed structure and evaluation tests.
- **Ownership safety:** Independent agent evaluation and ownership preservation tests passed.
- **Open gate (`#138`):** Live macOS, WSL, and constrained-network qualification remain open.

## Related Pages

- **[Home](Home):** NDU suite overview and configuration paths.
- **[Installation](Installation):** Native Rust installer, `--rollback`, and `-rm`.
- **[Ops Mon](Ops-Mon):** CLI flags, `--sample-all`, and TUI controls.
- **[Agent Guide](Agent-Guide):** Noninteractive installer flags and JSON contracts.
- **[Remote Builds](Remote-Builds):** `ndu build` client and `ndu-build-ssh` workers.
