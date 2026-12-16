<!-- ndx-ste-mode: procedure -->
# Quick Start

Run these commands after installation to test each `v0.1.0-alpha.4` tool safely.

1. Inspect `ndx-dev-utils` and `ndu build` help.

```sh
export PATH="$HOME/.local/bin:$PATH"
ndx-dev-utils --help
ndx-dev-utils build --help
```

2. Inspect `meshd` status without starting any listener (`exit 0`).

```sh
meshd status --json
```

Expected output:

```json
{"interfaces":[],"persistent":false,"state":"disabled"}
```

3. Inspect Resource Cop CLI and IPC versions (`exit 0`).

```sh
rcop version --json
```

Expected output:

```json
{"cli_version":"0.1.0","ipc_schema_version":1}
```

4. Test Sleepi with a missing configuration file (`exit 1` on `stderr`).

```sh
sleepi --check
```

5. Test Ops Man offline with the `demo` and `partial` fixtures.

```sh
ops-man capabilities --fixture demo --json
ops-man status --fixture partial --json
ops-man tui --fixture demo
```

`ops-man status --fixture partial --json` exits `3` (`outcome: "partial"`).

6. Test Ops Mon offline and open the local view (`exit 0`).

```sh
ops-mon --version
ops-mon --check
ops-mon
```

`ops-mon --check` prints `Valid Grid profile, 1 host, 5s refresh`.
Press `q` to quit `ops-mon` or `ops-man tui`.
