<!-- ndx-ste-mode: description -->
# Installation

`ndx-dev-utils` installs matching `v0.1.0-alpha.3` releases for Resource Cop, Sleepi, Ops Man, and Ops Mon.

## Prerequisites

- An ordinary user account (no `root` needed).
- GitHub CLI (`gh`) signed in with active `ndx-au` membership (`read:org`).
- Python 3.11+ with `venv` and `pip`, or `uv`.

> [!WARNING]
> Review `~/.sleepi/config.json` before you run the installer without `--no-services`.
> Starting Sleepi applies boot policies and can start or stop configured services.

<!-- ndx-ste-mode: procedure -->
## Reviewed `ndx.au` Release compared with GitHub Development

1. Sign in to GitHub CLI and make sure `read:org` scope is active.

```sh
gh auth login --hostname github.com
gh auth refresh -h github.com -s read:org
```

2. Run the reviewed `ndx.au` release installer (or add `--no-services` for binaries only).

```sh
curl -fsSL https://ndx.au/ndx-dev-utils | sh
curl -fsSL https://ndx.au/ndx-dev-utils | sh -s -- --no-services
```

3. If `ndx.au` is unavailable, run the identical `v0.1.0-alpha.3` release script from `sleepi`.

```sh
curl -fsSL https://github.com/ndx-au/sleepi/releases/download/v0.1.0-alpha.3/ndx-dev-utils.sh | sh
```

4. For the unreviewed development installer on `ndx-au/ndu` `main`, run `gh api`.

```sh
gh api --hostname github.com -H 'Accept: application/vnd.github.raw+json' \
  'repos/ndx-au/ndu/contents/scripts/ndx-dev-utils?ref=main' | python3 -I -
```

## Installed Paths and Backups

The installer downloads assets into a private temporary directory and tests each SHA-256 digest.
It activates binaries under `~/.local/share/ndx-dev-utils/current` and links commands into `~/.local/bin`:

`rcop`, `resource-cop`, `resource-copd`, `resource-cop-tray`, `resource-cop-ui`, `sleepi`, `ops-man`, `ops-mon`, `ndx-dev-utils`.

- **Existing unmanaged files:** Answer `y` to back up and replace them, or pass `--replace` noninteractively.
- **Add to `PATH`:** Add `export PATH="$HOME/.local/bin:$PATH"` to your shell profile.

## Service Setup and Deferred Sleepi

Without `--no-services`, the installer enables user units on Linux/WSL 2 (`ndx-resource-copd.service`, `ndx-sleepi.service`).
On macOS GUI logins, it loads `au.ndx.dev-utils.resource-copd` and `au.ndx.dev-utils.sleepi`.
Resource Cop starts with `--disable-governor` (observation only).
If `~/.sleepi/config.json` is absent, Sleepi setup is deferred until you create it and rerun `ndx-dev-utils`.

## Quiet Refresh, Reinstall, and Removal

```sh
ndx-dev-utils --quiet    # Silent on success; errors on stderr
ndx-dev-utils --force    # Reinstall current build and dependencies
ndx-dev-utils -rm        # Prompt to confirm, then remove offline
```

> [!NOTE]
> `ndx-dev-utils` has no automatic background updater.
> Avoid refreshing during active observation trials because `--force` or version updates restart managed daemons.
> Removal (`-rm`) works offline, stops managed services, restores backed-up commands, and retains your configuration and history.
