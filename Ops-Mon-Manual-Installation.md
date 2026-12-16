<!-- ndx-ste-mode: description -->
# Installation

> **Historical manual snapshot.** This page describes the earlier standalone Ops Mon. Use the [current Ops Mon guide](Ops-Mon) for workspace guidance. See the [historical manual index](Historical-Product-Manuals) for all chapters.

You can install Ops Mon through the NDU suite installer or build it standalone from source.

<!-- ndx-ste-mode: procedure -->
## NDU Suite Install (`v0.1.0-alpha.3`)

1. Run the reviewed suite installer (`--no-services` installs binaries only).

```sh
curl -fsSL https://ndx.au/ndx-dev-utils | sh -s -- --no-services
```

2. Pass `--replace` to back up conflicting files in `~/.local/bin` without prompting.
3. Run `~/.local/bin/ndx-dev-utils -rm` to uninstall offline.

## Standalone Build from Source

1. Build and install with Cargo on Linux (or macOS).

```sh
cargo build --release --locked
install -Dm755 "${CARGO_TARGET_DIR:-target}/release/ops-mon" "$HOME/.local/bin/ops-mon"
export PATH="$HOME/.local/bin:$PATH"
ops-mon --version
```

2. To remove a standalone install, quit running instances and delete `"$HOME/.local/bin/ops-mon"`.
