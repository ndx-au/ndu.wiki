<!-- ndx-ste-mode: description -->
# Remote Builds (`ndu build`)

`v0.1.0-alpha.4` adds the `ndu build` client (invoked as `ndu build` or `ndx-dev-utils build`) for remote Rust builds over SSH.

<!-- ndx-ste-mode: procedure -->
## Install the Pinned SSH Client

1. Clone `ndx-au/ndu-build` and inspect the commit signature at revision `8ba04caf8a3bc743480568ddb2bb5565469e65d4`.

```sh
revision=8ba04caf8a3bc743480568ddb2bb5565469e65d4
git verify-commit "$revision"
git show "$revision:scripts/ndu-build-ssh" | shasum -a 256
# Expected: e93521118ba0cfffae2d265e294ed1812e12edc0060fc53818b78ed8be7c562f
```

2. Install `ndu-build-ssh` into `~/.local/bin` on `PATH`.

```sh
mkdir -p "$HOME/.local/bin"
git show "$revision:scripts/ndu-build-ssh" > "$HOME/.local/bin/ndu-build-ssh"
chmod 755 "$HOME/.local/bin/ndu-build-ssh"
```

## Run Remote Builds

Run from a Git checkout against an approved non-interactive SSH worker alias.

```sh
ndu build --help
ndu build check --worker "$APPROVED_BUILD_WORKER"
NDU_BUILD_WORKER="$APPROVED_BUILD_WORKER" ndu build test
ndu build release --worker "$APPROVED_BUILD_WORKER" \
  --include src/new.rs --artifact app --output ./app-remote
```

<!-- ndx-ste-mode: description -->
## Configuration, Precedence, and Exit Codes

`ndu build` has no configuration file of its own.
Worker selection follows this precedence (highest to lowest):

1. **`--worker <SSH_ALIAS>`** CLI flag.
2. **`NDU_BUILD_WORKER`** environment variable.
3. Missing both exits with an error prompting you to set an approved SSH alias.

Exit codes and safety rules:

- **Exit `75`:** Worker slot is occupied. Wait for the active job and retry.
- **Exit `124`:** Worker timed out the job. Inspect `stderr` diagnostics before retrying.
- **No forwarding:** SSH runs without agent, X11, or tunnel forwarding.
- **Review includes:** `ndu build` filters known credential paths, but you must review source files for embedded secrets.
