<!-- ndx-ste-mode: description -->
# Troubleshooting

## Installer and Authentication

- **GitHub login prompt** — Re-run the [public bootstrap](Installation) to migrate an older installer. No login is needed.
- **Checksum mismatch:** Stop and do not run the binary. Download again from `ndx-au/ndu` release `v0.1.0-alpha.5`.
- **Conflicting files in `~/.local/bin`:** Pass `--replace` to back up unmanaged files into a hidden directory under `~/.local/bin`.

## Per-Tool Diagnostics

- **Resource Cop (`rcop` exits `1`):** Make sure `resource-copd` is running (`systemctl --user status ndx-resource-copd.service` or `rcop ping --json`).
- **Resource Cop (`rcop budget` exits `3`, `io.deferred: true`):** Sustained storage stall. Wait `io.retry_ms` before retrying.
- **Sleepi (`exit 1` missing configuration):** Create `~/.sleepi/config.json` (or run `sleepi init`), then rerun `ndx-dev-utils`.
- **Ops Man (`exit 3` or `4`):** Run `ops-man doctor --json`. For `--host`, make sure `ssh <alias> ops-man version --json` prints no banner text.
- **Ops Man (`exit 5`):** Run `ops-man services --id <ID> --json` before acting. Never retry blindly.
- **Ops Man garbled screen:** Run `stty sane` after an abrupt SSH disconnect.
- **Ops Mon (`OFFLINE`, `FAILED`, `STALE`):** Test `ssh <alias> uname -a` without prompts, or raise `staleSeconds`.
- **`meshd` interface failure:** Make sure `--listen IFACE=IP:PORT` matches an active interface (no wildcards).
- **Remote build `exit 75` or `exit 124`:** Exit `75` means the worker slot is busy (retry later). Exit `124` means timeout.

<!-- ndx-ste-mode: procedure -->
## Rollback and Offline Removal

1. Revert to the previous suite version. Configuration and state stay in place.

```sh
~/.local/bin/ndx-dev-utils --rollback
```

2. Remove the suite offline. Configuration and history stay in place.

```sh
~/.local/bin/ndx-dev-utils -rm
```

<!-- ndx-ste-mode: description -->
## Open `ndx-au/ndu` Qualification Issues

These `ndx-au/ndu` issues track open gates.

- **[`#50`–`#52`](https://github.com/ndx-au/ndu/issues/50):** Native LAN and tailnet fleet sessions, persistence, and uninstall gates.
- **[`#60`–`#63`](https://github.com/ndx-au/ndu/issues/60):** Provenance, public-account clean installs, release decisions, and public beta readiness.
- **[`#67`–`#69`](https://github.com/ndx-au/ndu/issues/67):** Approved Linux and macOS LAN, SSH, and tailnet comparison evidence.

## A peer appears but has no readings

Discovery and telemetry use separate network paths. On an approved LAN, mDNS uses UDP 5353 and telemetry uses TCP 43111. Check that the publisher has local readings and that both hosts are on the intended network. Test each direction separately. A listening socket alone cannot establish that a viewer received data.

- Linux users should check inbound policy for the selected interface and trusted peers.
- On macOS, review any pending application firewall decision for the installed meshd executable. A missing gateway or interface identity is a separate issue.
- Under WSL 2, check `wslinfo --networking-mode`. NAT can give the guest a different network identity from Windows. Guest-local monitoring can work even when physical LAN discovery cannot.

Keep the firewall enabled. NDU does not add firewall exceptions. Restrict sharing to trusted networks. See [Mesh Daemon](Mesh-Daemon) for the available broker commands.
