<!-- ndx-ste-mode: description -->
# Mesh Daemon (`meshd`)

## What `meshd` Is For and Why It Is Useful

Developer teams often run builds, containers, and local services across several workstations.
Without `meshd`, watching that fleet means maintaining static SSH host lists in every tool and running duplicate samplers per viewer.

**Mesh Daemon (`meshd`)** solves this with one lightweight, user-scoped publisher.

- **One shared summary:** `meshd` collects minimal host telemetry (`cpu_percent`, `memory_available_bytes`, Resource Cop `pressure`, and Sleepi `awake` and `asleep` counts).
- **Local IPC for viewers:** `ops-mon` and `ops-man` subscribe over an owner-only Unix socket (`$XDG_RUNTIME_DIR/ndu/meshd.sock`).
- **Opt-in fleet discovery:** With explicit flags, `meshd` shares summaries over trusted LAN mDNS or a tailnet directory without SSH keys on every viewer.
- **Privacy and safety:** Payloads never contain hostnames, IP addresses, process names, `argv`, paths, logs, or control commands.
- **Off by default:** Running plain commands or installing NDU never starts `meshd` or opens network ports.

```mermaid
flowchart LR
    RCop["resource-copd ([mesh] enabled / --mesh)"] -->|"pressure (normal)"| Ingress["--resource-cop-ingress sock"]
    Sleepi["sleepi (mesh.share: true)"] -->|"awake / asleep counts"| SleepiSock["mesh-summary.sock"]
    OpsMonProd["ops-mon --sample"] -->|"CPU & RAM"| Meshd["meshd (user-scoped)"]
    Ingress --> Meshd
    SleepiSock --> Meshd
    Meshd -->|"Local IPC ($XDG_RUNTIME_DIR/ndu/meshd.sock)"| Viewers["ops-mon --mesh / ops-man --mesh"]
    Meshd <-->|"Opt-in --listen + --lan / --tailnet-directory"| Peers["Peer meshd Nodes"]
```

## Subcommands

- **`meshd run [OPTIONS]`:** Start a foreground endpoint in an owned `XDG_RUNTIME_DIR`.
- **`meshd status [--json]`:** Report selected interfaces, state (`disabled`, running, degraded), and listening address.
- **`meshd peers [--json]`:** Report discovered peer route states and conflicts.
- **`meshd enable`:** Install and enable the persistent Linux user systemd service (`ndx-meshd.service`).
- **`meshd disable`:** Remove the managed opt-in unit and stop `meshd`.
- **`meshd stop`:** Stop the active daemon without touching sibling providers.

## Configuration and Runtime Paths

`meshd` has **no configuration file of its own**.
It is configured solely through CLI flags, environment variables, and the systemd user unit:

- **Viewer IPC socket:** `$XDG_RUNTIME_DIR/ndu/meshd.sock` (owner-only `0700` directory).
- **Resource Cop producer socket:** Set explicitly via `--resource-cop-ingress <PATH>` (mode `0600`, same user).
- **Sleepi producer socket:** Auto-discovered at `$XDG_RUNTIME_DIR/sleepi-<uid>/mesh-summary.sock` when Sleepi enables `mesh.share`.
- **Persistent systemd unit:** `$XDG_CONFIG_HOME/systemd/user/ndx-meshd.service` (managed by `meshd enable` and `disable`).

## Network Exposure and Opt-In Flags

- **`--listen IFACE=IP:PORT`:** Expose read-only TCP NDJSON (`next\n`) on an active IPv4 interface (up to 8, no wildcards).
- **`--lan`:** Enable mDNS (`_ndu-mesh._tcp.local`) on selected interfaces (expires stale routes after 15 s).
- **`--tailnet-directory [IFACE=]IP:PORT`:** Connect to a numeric tailnet directory endpoint from the selected interface.
- **`--fixture-dir DIR` / `--fixture-interval-ms N`:** Supply deterministic fixture inputs for testing.
- **Ephemeral lifecycle:** Foreground `meshd run` stops sampling and exits after the last viewer disconnects (500 ms grace plus 1 poll).

> [!WARNING]
> Mesh streams are unauthenticated.
> Any host on the selected interface can read or spoof announcements.
> Keep sharing on trusted networks only, and disable persistence with `meshd disable` when finished.

Controlled Linux namespace tests passed (`scripts/measure_meshd.py`).
Approved LAN and tailnet fleet trials (`#50`–`#52`, `#67`–`#69`) remain open.
