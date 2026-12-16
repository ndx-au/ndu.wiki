<!-- ndx-ste-mode: description -->
# Ops Mon

**Ops Mon** (`ops-mon/`, binary `ops-mon`) is a read-only terminal telemetry dashboard.
It samples the local machine through `procfs` and remote Linux hosts through OpenSSH batch mode.
It keeps readings in memory and needs no daemon, database, or remote agent.

## CLI and Profile Checks

| Command | Behavior |
| --- | --- |
| `ops-mon` | Monitor the local machine with default metrics (`5s` refresh). |
| `ops-mon --check --config <FILE>` | Test a `profile-v1.json` file offline (`exit 0` valid, `2` invalid). |
| `ops-mon --config <FILE>` | Run the dashboard with one JSON profile (`1`–`64` hosts). |

## Display Modes and Keys

- **Grid (`g`, `Herdr` pattern):** Compares hosts side by side (`columns: 0`–`8`), paginating automatically.
- **Slideshow (`s`, `Moshi` pattern):** Rotates one host at a time (`slideSeconds`). `Space` pauses rotation. Uses `theme: "mono"` and `glyphs: "ascii"`.
- **Focus (`Enter`):** Zooms into the selected host (`Esc` returns, `?` help, `q` quit).
- **Minimum size:** `24×8` terminal cells. Use `"glyphs": "ascii"` and `"theme": "mono"` (or `NO_COLOR=1`) for plain terminals.
- **Platform notes:** On macOS local hosts, `networkRx`, `networkTx`, `ioPressure`, and `memoryPressure` show `--`. Physical mobile `Moshi` qualification remains open.

See the [Ops Mon Wiki](https://github.com/ndx-au/ops-mon/wiki) for full `profile-v1.json` fields and SSH status labels.
