<!-- ndx-ste-mode: description -->
# Troubleshooting

## Authentication and Membership Errors

- **`Sign in with gh auth login`:** Run `gh auth login --hostname github.com`.
- **`Cannot verify ndx-au membership`:** Run `gh auth refresh -h github.com -s read:org`.
- **`Read access required for ndx-au/<repo>`:** Make sure your GitHub account can read all four component repositories.

## Installer and Checksum Errors

- **`Installer checksum mismatch`:** Stop and do not run the downloaded script. Download again from `https://ndx.au/ndx-dev-utils` or `ndx-au/sleepi` `v0.1.0-alpha.3`.
- **Conflicting files in `~/.local/bin`:** Pass `--replace` to back up unmanaged files into a hidden directory under `~/.local/bin`.
- **Missing Python 3.11+:** Install Python 3.11 or newer with `venv` and `pip`, or install `uv`.

## Service Setup Errors

- **Sleepi skipped during install:** Create `~/.sleepi/config.json` first, then rerun `ndx-dev-utils`.
- **No user systemd or LaunchAgent session:** Start `resource-copd --disable-governor` and `sleepi` manually in a terminal.
- **Service failure during install:** Installed binaries remain usable. Fix the reported unit error and rerun `ndx-dev-utils`.

<!-- ndx-ste-mode: procedure -->
## Safe Recovery and Removal

1. To remove the suite offline while keeping configuration and history, run `-rm`.

```sh
~/.local/bin/ndx-dev-utils -rm
```

2. Answer `y` at the confirmation prompt.
3. Inspect `~/.local/bin` to make sure backed-up commands were restored.

<!-- ndx-ste-mode: description -->
## Upstream Issue Trackers

Report suite bugs in `ndx-au/ndu`, or use each component tracker.

- [Resource Cop open issues](https://github.com/ndx-au/resource-cop/issues) (`#64`, `#65`, `#69`, `#70`).
- [Sleepi open issues](https://github.com/ndx-au/sleepi/issues) (`#22`–`#26`, `#46`–`#49`, `#59`, `#60`, `#66`).
- [Ops Man open issues](https://github.com/ndx-au/ops-man/issues) (`#14`, `#16`, `#23`, `#24`, `#29`, `#30`, `#39`, `#41`, `#47`).
- [Ops Mon open issues](https://github.com/ndx-au/ops-mon/issues) (`#19`, `#20`, `#21`).
