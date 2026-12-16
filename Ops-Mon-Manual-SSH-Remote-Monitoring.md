<!-- ndx-ste-mode: description -->
# SSH Remote Monitoring

> **Historical manual snapshot.** This page describes the earlier standalone Ops Mon. Use the [current Ops Mon guide](Ops-Mon) for workspace guidance. See the [historical manual index](Historical-Product-Manuals) for all chapters.

Ops Mon monitors remote Linux hosts without a remote agent, daemon, or temporary file.
Each remote poll runs `ssh` in batch mode against a configured alias.

## Prerequisites

1. **Trusted SSH alias:** Host keys must be known (`StrictHostKeyChecking`), and authentication must run without prompts.
2. **Remote tools:** The remote host needs Linux `procfs`, a POSIX shell, `head`, `cat`, and `df -aPk`.

## Isolation and Bounds

- Ops Mon disables connection sharing, forwarding, host-key updates, local commands, and stdin.
- Each poll runs in a private process group with a `timeoutSeconds` deadline (default `3` s).
- Each reply has a 256 KiB `stdout` cap.
- Oversized replies, bad output, or hung filesystems fail that poll and retain prior readings until `staleSeconds`.
- Local disk checks run a short-lived `/proc/self/exe` helper so a hung mount never blocks `procfs` reads.

## Host Status Labels

| Status | Meaning |
| --- | --- |
| `WAIT` | Initial poll has not finished yet. |
| `OK` | Current fresh reading (independent of threshold marks). |
| `FAILED` | Latest poll failed. The pane retains prior readings and age. |
| `STALE` | Age reached `staleSeconds`. Retained readings are historical. |
| `BACK` | First successful reading after a failure. |
| `OFFLINE` | Poll failed before any successful reading arrived. |
