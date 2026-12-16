<!-- ndx-ste-mode: description -->
# Installation

> **Historical manual snapshot.** This page describes the earlier standalone Ops Man. Use the [current Ops Man guide](Ops-Man) for workspace guidance. See the [historical manual index](Historical-Product-Manuals) for all chapters.

You can install Ops Man through the NDU suite installer or build it standalone from source.

<!-- ndx-ste-mode: procedure -->
## NDU Suite Install (`v0.1.0-alpha.3`)

1. Run the reviewed suite installer (`--no-services` installs binaries only).

```sh
curl -fsSL https://ndx.au/ndx-dev-utils | sh -s -- --no-services
```

2. Pass `--replace` to back up conflicting files in `~/.local/bin` without prompting.
3. Run `~/.local/bin/ndx-dev-utils -rm` to uninstall offline while keeping configuration and history.

## Standalone Build from Source

1. Build and install with Cargo (Linux, Rust edition 2024).

```sh
prefix="$HOME/.local"
cargo install --locked --path . --root "$prefix"
export PATH="$prefix/bin:$PATH"
ops-man --version
```

2. To remove a standalone install, quit running consoles and delete `"$HOME/.local/bin/ops-man"`.
