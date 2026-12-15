<!-- ndx-ste-mode: procedure -->
# Quick Start

Run these commands after installation to test each `v0.1.0-alpha.3` tool safely.

1. Make sure `ndx-dev-utils` is on `PATH`.

```sh
export PATH="$HOME/.local/bin:$PATH"
ndx-dev-utils --help
```

2. Inspect Resource Cop CLI and IPC versions.

```sh
rcop version --json
```

Expected output (`exit 0`):

```json
{"cli_version":"0.1.0","ipc_schema_version":1}
```

3. Test Sleepi with a missing configuration file.

```sh
sleepi --check
```

Expected `stderr` (`exit 1`):

```text
sleepi: config error: configuration file not found: /home/user/.sleepi/config.json
```

4. Test Ops Man offline with the `demo` and `partial` fixtures.

```sh
ops-man capabilities --fixture demo --json
ops-man status --fixture partial --json
ops-man tui --fixture demo
```

`ops-man status --fixture partial --json` exits `3` (`outcome: "partial"`).

5. Test Ops Mon offline and open the local view.

```sh
ops-mon --version
ops-mon --check
ops-mon
```

`ops-mon --check` prints `Valid Grid profile, 1 host, 5s refresh` and exits `0`.
Press `q` to quit `ops-mon` or `ops-man tui`.
