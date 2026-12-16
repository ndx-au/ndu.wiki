<!-- ndx-ste-mode: description -->
# Ops Mon

**Ops Mon** (`ops-mon/`, binary `ops-mon`) is a read-only terminal telemetry dashboard.
It samples the local machine through `procfs` and remote Linux hosts through OpenSSH batch mode.
It keeps readings in memory and needs no daemon, database, or remote agent.

## CLI Flags and Exit Codes

- **`ops-mon`:** Monitor the local machine using the embedded default profile (`5s` refresh).
- **`ops-mon --config <FILE>`:** Load one UTF-8 JSON profile (`1`–`64` hosts).
- **`ops-mon --check [--config <FILE>]`:** Test the profile offline without polling hosts (`exit 0` valid, `exit 2` invalid).
- **`ops-mon --sample [--config <FILE>]`:** Emit one versioned JSON local reading to `stdout` and exit.
- **`ops-mon --sample-all [--config <FILE>]`:** Emit one versioned JSON snapshot of local and configured SSH hosts (`main` `866b595`). Uses `${XDG_CONFIG_HOME:-$HOME/.config}/ndu/hosts.json` by default. See [Agent Skills](Agent-Skills).
- **`ops-mon --mesh [--config <FILE>]`:** Subscribe to a running user-scoped `meshd`.
- **`ops-mon --help` / `--version`:** Print usage help or version (`ops-mon 0.1.0`) and exit `0`.

## Display Modes and Keybindings

Minimum terminal size is **24 columns × 8 rows**.

- **`h` / `l` or `Left` / `Right`:** Move to previous or next host.
- **`j` / `k` or `Down` / `Up`:** Scroll metrics down or up for the selected host.
- **`g` / `s`:** Switch to **Grid** (`Herdr` pattern) or **Slideshow** (`Moshi` pattern).
- **`Space`:** Pause or resume automatic slideshow rotation.
- **`Enter` / `Esc`:** Focus the selected host, or leave Focus and close help.
- **`b` / `f` / `?` / `q`:** Toggle bars, toggle footer, open help, or quit.

Use `"glyphs": "ascii"` and `"theme": "mono"` (or `NO_COLOR=1`) for plain terminals.
On mobile SSH clients, run `ops-mon` inside `tmux` on the Linux host.
On macOS local hosts, `networkRx`, `networkTx`, `ioPressure`, and `memoryPressure` show `--`.
Physical mobile `Moshi` qualification remains open.

## Mesh (`meshd`) Interaction

Ops Mon interacts with [Mesh Daemon](Mesh-Daemon) in two ways (both off by default).

- **Viewer (Consumer):** Pass `--mesh` on the CLI or set `"mesh": true` in the profile JSON. Ops Mon subscribes to `$XDG_RUNTIME_DIR/ndu/meshd.sock` and appends mesh peers after static hosts in Grid and Slideshow views. Mesh peers never become SSH targets.
- **Local Sampler (Producer):** `ops-mon --sample` emits one validated local JSON reading to `stdout`.

## Related Pages

- **[Ops Mon Configuration](Ops-Mon-Configuration):** Full `profile-v1.json` reference, precedence, `collection`, metrics, and thresholds.
- **[Ops Mon SSH Monitoring](Ops-Mon-SSH-Monitoring):** Batch-mode OpenSSH polling, 256 KiB cap, and host status labels.
