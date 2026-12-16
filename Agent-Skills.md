<!-- ndx-ste-mode: description -->
# NDU agent skills

Use `$ndu` for a fleet health report, targeted diagnosis or timed monitoring. The skill summarizes fresh readings, identifies hosts that need attention, and gives the commands needed to check its observations. Use a specialist for a task that concerns one tool.

## Discover and manage the skills

In the NDU checkout, the same seven skills are available through `.agents/skills` and `.claude/skills`. Outside the checkout, a suite build with skill management can install them for a supported harness. Check the installed help first. Earlier alpha binaries can lack these options.

```sh
ndx-dev-utils --help
ndx-dev-utils --install-skills
ndx-dev-utils --list-skills
ndx-dev-utils --update-skills
ndx-dev-utils --remove-skills
```

The installation is opt-in. With no harness selector it considers existing supported configuration directories. Choose a specific harness with `--skill-harness codex`, or repeat `--skill-harness` for the intended targets. The skill manager preserves unowned files and locally modified copies. A standalone Resource Cop installation can still use `rcop skill install` for `ndu-rcop`.

| Skill | When to use it |
| --- | --- |
| `ndu` | Fleet status, comparisons, time-bounded monitoring and diagnosis |
| `ndu-rcop` | Resource Cop snapshots, service counters, incidents and requested guarded builds |
| `ndu-sleepi` | Sleepi status, config validation and requested lifecycle steps |
| `ndu-ops-man` | Local or configured remote service and provider observations |
| `ndu-ops-mon` | Host profiles, JSON samples and terminal dashboard |
| `ndu-build` | Rust work on an approved remote build worker |
| `ndu-install` | Installer access, updates, rollback and skill ownership |

## Observe the local host and configured fleet

```text
$ndu Report fleet health, then show useful details for the hosts that need attention.
$ndu Compare the local machine and my named lab profile.
$ndu Monitor the configured hosts for two minutes and flag persistent I/O pressure.
$ndu Check this machine only and explain why its fans spin up during builds.
```

With a supporting Ops Mon version, `ops-mon --sample-all` includes the local machine and configured SSH aliases. The default v1 profile file is `${XDG_CONFIG_HOME:-$HOME/.config}/ndu/hosts.json`. With no default file there is one local result. Keep named profile files under the operator's profiles directory or another chosen location. Validate a file with `ops-mon --check --config FILE` and select it with `ops-mon --sample-all --config FILE`. Local JSON sampling is `ops-mon --sample` where supported. These samples use configured SSH connections. Mesh is a separate opt-in.

For configured remote provider details, use `ops-man status --host ALIAS --json` when the remote tool is installed. Provider capabilities vary by release. `ops-man doctor --json` can expose offline Resource Cop history even while the installed `rcop` lacks `snapshot`. Use supported passive reads and state the coverage gap. A missing Sleepi configuration provides no live service evidence. Keep measured zeroes, and report stale, missing or unsupported readings separately.

The read-only workflow can detect a repeat pattern and suggest next steps. Network rates are measured traffic, not a bandwidth benchmark. Host metrics alone cannot identify fan speed or temperature. Installing tools, changing config or services, submitting builds and enabling mesh require the operator's intended scope.

[Back to NDU Home](Home) · [Installation](Installation) · [Remote builds](Remote-Builds) · [Troubleshooting](Troubleshooting)
