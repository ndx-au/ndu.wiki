<!-- ndx-ste-mode: procedure -->
# Quick Start

> **Historical manual snapshot.** This page describes the earlier standalone Ops Mon. Use the [current Ops Mon guide](Ops-Mon) for workspace guidance. See the [historical manual index](Historical-Product-Manuals) for all chapters.

Run these commands to test `ops-mon` `v0.1.0-alpha.3`.

1. Print the version and test the default local profile offline.

```sh
ops-mon --version
ops-mon --check
```

Expected output (`exit 0`):

```text
ops-mon 0.1.0
Valid Grid profile, 1 host, 5s refresh
```

2. Test the example profiles offline (`examples/` in the repository).

```sh
ops-mon --check --config examples/panes.json
ops-mon --check --config examples/herdr.json
ops-mon --check --config examples/moshi.json
```

Expected output (`exit 0`):

```text
Valid Grid profile, 2 hosts, 2s refresh
Valid Grid profile, 4 hosts, 5s refresh
Valid Slideshow profile, 3 hosts, 10s refresh
```

3. Launch the local dashboard (`q` quits).

```sh
ops-mon
ops-mon --config examples/panes.json
```
