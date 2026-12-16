<!-- ndx-ste-mode: description -->
# Sleepi Configuration

Sleepi reads one UTF-8 JSON file (`config.json`).
It rejects unknown keys, duplicate JSON keys, comments, trailing commas, and invalid types.

## File Locations

- **Default user file:** `~/.sleepi/config.json` (used from any working directory).
- **System service file:** `/etc/sleepi/config.json` (used by `sleepi-system` and `sleepi.service`).
- **Explicit override:** `sleepi --config <PATH>` (legacy `./sleepi.json` is never auto-loaded unless passed explicitly).
- **State directory:** `--state-dir <DIR>` (default `<config-path>.state`, for example `~/.sleepi/config.json.state`).

## Precedence (Single-File Model)

Sleepi never merges multiple configuration files.

1. If `--config <PATH>` is passed multiple times, the **last** `--config` path wins.
2. Otherwise, `~/.sleepi/config.json` is selected.
3. If the selected file is missing, Sleepi prints the full path to `stderr` and exits `1` before binding listeners.
4. Built-in defaults apply only to omitted optional fields inside that single file.

## Full Parameter Reference

### Root Object

- **`services`** (required nonempty array): List of managed service objects.
- **`mesh.share`** (optional boolean, default `false`): Enable local read-only `awake` and `asleep` count sharing for `meshd`.

### Per-Service Fields (`services[]`)

- **`id`** (required string, `[A-Za-z0-9._-]+`): Unique service key and saved-state key. Do not rename after deployment.
- **`listen`** (required string): Listener address (`host:port` or `[IPv6]:port`, port `1`–`65535`).
- **`upstream`** (required string): Absolute `http://` or `https://` URL without a fragment (path acts as prefix).
- **`on_boot`** (required string, `"awake"` | `"restore"` | `"asleep"`): Policy applied only when the host boot UUID changes.
- **`start.argv`** (required nonempty string array): Start command and arguments (use absolute executable paths).
- **`stop.argv`** (required nonempty string array): Stop command and arguments (must block new work before stopping).

### Idle Policy (`services[].idle`)

- **`idle.probe`** (required object): `{"type":"http","url":"..."}` (expects 2xx) or `{"type":"command","argv":["..."]}` (expects exit `0`).
- **`idle.after_seconds`** (nonnegative integer, default `1800`): Seconds of inactivity before shutdown eligibility.
- **`idle.poll_seconds`** (positive integer, default `60`): Interval between idle polls.
- **`idle.timeout_seconds`** (positive integer, default `5`): Deadline for each idle probe.
- **`idle.veto_inflight_requests`** (boolean, default `true`): Defer stop while HTTP uploads, responses, or WebSocket handshakes are active.

### Wake and Readiness (`services[].wake` and `ready`)

- **`wake.min_awake_seconds`** (optional nonnegative integer, defaults to `idle.after_seconds`): Minimum hold time after readiness.
- **`ready.probe`** (required object): HTTP or command readiness probe.
- **`ready.absent_probe`** (optional object `{"argv":["..."]}`): Command that exits `0` only when the service is confirmed down.
- **`ready.deadline_seconds`** (required positive integer): Total deadline covering `start` and readiness polling.

### Optional Linux Startup Admission (`services[].admission`)

- **`admission.socket`** (required string): Absolute path to Resource Cop Unix socket (`$XDG_RUNTIME_DIR/resource-cop/daemon.sock`).
- **`admission.memory_bytes`** (positive integer): Estimated peak RAM in bytes.
- **`admission.destination`** (required string): Existing local directory on the target filesystem.
- **`admission.expected_bytes`** (positive integer): Estimated extra disk bytes needed.
- **`admission.wait_seconds`** (positive integer `1`–`3600`, default `30`): Maximum queue wait time.

## Example `config.json`

```json
{
  "mesh": {"share": false},
  "services": [
    {
      "id": "photos",
      "listen": "127.0.0.1:8080",
      "upstream": "http://127.0.0.1:2283",
      "idle": {
        "probe": {"type": "http", "url": "http://127.0.0.1:2283/idle"},
        "after_seconds": 1800,
        "poll_seconds": 60,
        "timeout_seconds": 5,
        "veto_inflight_requests": true
      },
      "wake": {"min_awake_seconds": 1800},
      "start": {"argv": ["/etc/sleepi/svc/photos/start.sh"]},
      "stop": {"argv": ["/etc/sleepi/svc/photos/stop.sh"]},
      "ready": {
        "probe": {"type": "http", "url": "http://127.0.0.1:2283/health"},
        "absent_probe": {"argv": ["/etc/sleepi/svc/photos/absent.sh"]},
        "deadline_seconds": 120
      },
      "on_boot": "restore"
    }
  ]
}
```
