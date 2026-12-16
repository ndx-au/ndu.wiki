<!-- ndx-ste-mode: description -->
# Troubleshooting

> **Historical manual snapshot.** This page describes the earlier standalone Ops Mon. Use the [current Ops Mon guide](Ops-Mon) for workspace guidance. See the [historical manual index](Historical-Product-Manuals) for all chapters.

## Host and Metric Diagnostics

- **`OFFLINE` or `FAILED`:** Test `ssh <alias> uname -a` non-interactively. Make sure host keys are trusted and no password prompt appears.
- **`STALE`:** Poll age reached `staleSeconds`. Increase `staleSeconds` above `refreshSeconds` and `timeoutSeconds`, or raise `parallelism`.
- **Metric shows `--`:** Make sure `mount` is an exact mount point and `interface` is an exact NIC name. On macOS local hosts, network and PSI metrics always show `--`.
- **Metric shows `?`:** Waiting for the second poll to compute CPU or network rates.
- **256 KiB reply cap:** Hosts with huge mount or interface lists can exceed 256 KiB and fail the poll.

## Open Upstream Qualification Issues

- [`#19`](https://github.com/ndx-au/ops-mon/issues/19): Live Moshi slideshow and mobile reconnect qualification.
- [`#20`](https://github.com/ndx-au/ops-mon/issues/20): Terminal qualification and release readiness review.
- [`#21`](https://github.com/ndx-au/ops-mon/issues/21): Operator checklist for physical Moshi trial.
