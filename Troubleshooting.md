<!-- ndx-ste-mode: description -->
# Troubleshooting

## Authentication and Installer Errors

- **`Sign in with gh auth login`:** Run `gh auth login --hostname github.com`.
- **`Cannot verify ndx-au membership`:** Run `gh auth refresh -h github.com -s read:org`.
- **Checksum mismatch:** Stop and do not run the binary. Download again from `ndx-au/ndu` release `v0.1.0-alpha.4`.
- **Conflicting files in `~/.local/bin`:** Pass `--replace` to back up unmanaged files into a hidden directory under `~/.local/bin`.

## Service and Mesh Errors

- **Sleepi skipped during install:** Create `~/.sleepi/config.json` (or run `sleepi init`), then rerun `ndx-dev-utils`.
- **No user systemd or LaunchAgent session:** Start `resource-copd --disable-governor` and `sleepi` manually in a terminal.
- **`meshd` interface failure:** Make sure `--listen IFACE=IP:PORT` matches an active interface (never use wildcards).
- **Remote build `exit 75` or `exit 124`:** Exit `75` means the worker slot is busy (retry later). Exit `124` means timeout.

<!-- ndx-ste-mode: procedure -->
## Rollback and Offline Removal

1. To revert to the previous installed suite version while keeping configuration and state, run `--rollback`.

```sh
~/.local/bin/ndx-dev-utils --rollback
```

2. To remove the suite offline while keeping configuration and history, run `-rm`.

```sh
~/.local/bin/ndx-dev-utils -rm
```

<!-- ndx-ste-mode: description -->
## Open `ndx-au/ndu` Qualification Issues

- [`#50`–`#52`](https://github.com/ndx-au/ndu/issues/50): Approved native LAN/tailnet fleet sessions, headless persistence, and uninstall gates.
- [`#60`–`#63`](https://github.com/ndx-au/ndu/issues/60): Provenance, public-account clean installs, release decisions, and public beta readiness.
- [`#67`–`#69`](https://github.com/ndx-au/ndu/issues/67): Approved Linux and macOS LAN/SSH/tailnet comparison evidence.
