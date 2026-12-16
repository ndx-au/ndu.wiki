<!-- ndx-ste-mode: description -->
# Installation

`ndx-dev-utils` installs matching NDU executables for Linux, WSL 2, and macOS.
In `v0.1.0-alpha.4`, both `ndx-dev-utils` and `sleepi` are native Rust executables.
No Sleepi Python wheel, virtual environment, or `pip` dependency is needed.

## Prerequisites

- An ordinary user account (no `root` needed).
- GitHub CLI (`gh`) signed in with active `ndx-au` membership (`read:org`).
- Linux (`x86_64` or `aarch64`), WSL 2, or macOS 15 (`x86_64` or `aarch64`).

> [!WARNING]
> Review `~/.sleepi/config.json` before you run the installer without `--no-services`.
> Starting Sleepi applies boot policies and can start or stop configured services.

<!-- ndx-ste-mode: procedure -->
## Install `v0.1.0-alpha.4` from GitHub

1. Sign in to GitHub CLI and make sure `read:org` scope is active.

```sh
gh auth login --hostname github.com
gh auth refresh -h github.com -s read:org
```

2. Run `install.sh` from `ndx-au/ndu`.

```sh
gh api --hostname github.com -H 'Accept: application/vnd.github.raw+json' \
  'repos/ndx-au/ndu/contents/install.sh?ref=main' | sh
```

3. For binaries only without service setup, pass `--no-services`.

```sh
gh api --hostname github.com -H 'Accept: application/vnd.github.raw+json' \
  'repos/ndx-au/ndu/contents/install.sh?ref=main' | sh -s -- --no-services
```

<!-- ndx-ste-mode: description -->
The optional Python fallback (`NDU_INSTALLER_MODE=python`) needs Python 3.11+ and installs the same Rust Sleepi executable.
Historical `v0.1.0-alpha.3` remains available at `https://ndx.au/ndx-dev-utils`.

## Installed Paths, Backups, and Services

The installer tests each SHA-256 digest and activates binaries under `~/.local/share/ndx-dev-utils/current`.
It links commands into `~/.local/bin` (`export PATH="$HOME/.local/bin:$PATH"`).
For unmanaged files in `~/.local/bin`, answer `y` to back them up, or pass `--replace` noninteractively.

Without `--no-services`, the installer enables `ndx-resource-copd.service` (`--disable-governor`) and `ndx-sleepi.service` on Linux/WSL 2.
On macOS GUI logins, it loads `au.ndx.dev-utils.resource-copd` and `au.ndx.dev-utils.sleepi`.
If `~/.sleepi/config.json` is absent, Sleepi setup is deferred until you create it and rerun `ndx-dev-utils`.

## Environment Variables and Precedence

`ndx-dev-utils` has no configuration file of its own.
Precedence order from highest to lowest is: CLI flags, environment variables, built-in defaults.

- **`NDU_CHANNEL`** (default `dev`): Release channel (`dev` or `release`). Overridden by `--channel`.
- **`NDU_REPO_VISIBILITY`** (default `private`): Repository access mode (`private` or `public`). Overridden by `--visibility`.
- **`NDU_RELEASE_TAG`** (default latest matching): Pin a specific release tag.
- **`NDU_INSTALLER_MODE`** (default Rust binary): Set to `python` in `install.sh` for Python fallback.
- **`NDU_INSTALLER_SHA256`** (optional): Trusted lowercase SHA-256 digest for pinned Rust bootstrap.
- **`NO_COLOR`** (optional): Selects ASCII artwork (`--plain` omits artwork).

<!-- ndx-ste-mode: procedure -->
## Refresh, Rollback, and Removal

```sh
ndx-dev-utils --quiet     # Silent on success; errors on stderr
ndx-dev-utils --force     # Reinstall current build
ndx-dev-utils --rollback  # Restore previous installed suite files
ndx-dev-utils -rm         # Prompt to confirm, then remove offline
```

<!-- ndx-ste-mode: description -->
`--rollback` restores the previous binary hashes and links while keeping Sleepi configuration and state.
Removal (`-rm`) works offline, stops managed services, restores backed-up commands, and retains your configuration and history.

<!-- ndx-ste-mode: procedure -->
## Build the Workspace from Source

1. Install the Rust toolchain pinned in `rust-toolchain.toml` (`1.97.1`).
2. Run the full locked workspace test suite or test one crate.

```sh
cargo test --workspace --locked
cargo test --locked -p ops-mon
```
