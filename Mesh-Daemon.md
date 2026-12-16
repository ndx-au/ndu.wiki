<!-- ndx-ste-mode: description -->
# Mesh Daemon (`meshd`)

**Mesh Daemon** (`meshd`) ships in `v0.1.0-alpha.4` as an **opt-in** user-scoped publisher for Mesh v1 host summaries.
Mesh is off by default.
Running `meshd`, `meshd status`, or `meshd peers` never starts a daemon or opens a listening socket.

## Subcommands

| Command | Behavior |
| --- | --- |
| `meshd run [OPTIONS]` | Start a foreground endpoint in an owned `XDG_RUNTIME_DIR`. |
| `meshd status [--json]` | Report interface, state (`disabled`, running, degraded), and address. |
| `meshd peers [--json]` | Report discovered peer route states and conflicts. |
| `meshd enable` / `meshd disable` | Install or remove the persistent Linux user systemd service. |
| `meshd stop` | Stop the active daemon without touching sibling providers. |

## Network Exposure and Opt-In Flags

- **`--listen IFACE=IP:PORT`:** Exposes read-only TCP NDJSON (`next\n`) on an active IPv4 interface (up to 8, no wildcards).
- **`--lan`:** Enables mDNS (`_ndu-mesh._tcp.local`) on the selected interfaces (expires stale routes after 15 s).
- **`--tailnet-directory [IFACE=]IP:PORT`:** Connects to a numeric tailnet directory endpoint from the selected interface.
- **Ephemeral lifecycle:** Foreground `meshd run` stops sampling and exits after the last viewer disconnects (500 ms grace + 1 poll).

> [!WARNING]
> Mesh streams are unauthenticated.
> Any host on the selected interface can read or spoof announcements.
> Keep sharing on trusted networks only, and disable persistence with `meshd disable` when finished.

Controlled Linux namespace tests passed (`scripts/measure_meshd.py`).
Approved LAN and tailnet fleet trials (`#50`–`#52`, `#67`–`#69`) remain open.
