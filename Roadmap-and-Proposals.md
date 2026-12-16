<!-- ndx-ste-mode: description -->
# Roadmap and Proposals

> [!IMPORTANT]
> Workspace `main` (`39a9678`) consolidates all four product crates (`sleepi/`, `resource-cop/`, `ops-man/`, `ops-mon/`).
> Open qualification gates remain before public beta sign-off.

## Consolidated Workspace (`39a9678`) compared with `v0.1.0-alpha.4`

- **`v0.1.0-alpha.4`:** Published prerelease with native Rust `ndx-dev-utils`, `meshd`, `ndu build`, and native Rust `sleepi`.
- **Workspace `main` (`39a9678`):** Adds signed workspace consolidation (`P12`) uniting 13 first-party MIT crates and 11 binary targets on Rust `1.97.1`.
- **Next consolidated release:** Remains separate from `P12` candidate verification until release approval.

## Open Qualification Gates

| Phase | Open Issues | Gate |
| --- | --- | --- |
| **P04** | `#50`–`#52` | Approved native LAN/tailnet fleet sessions, headless persistence, and data-preserving uninstall. |
| **P06** | `#60`–`#63` | Public-source clean-account install, provenance, visibility decisions, and coordinated public beta. |
| **P08** | `#67`–`#69` | Matched Linux and macOS LAN, SSH, and tailnet comparison evidence. |

## Contributor Product Maps

Contributors select product roadmaps in `ndx-au/ndu` with `map:sleepi`, `map:resource-cop`, `map:ops-man`, or `map:ops-mon`.
Historical issue numbers belong to their original repositories (`docs/native-workspace-import.md`).
`ndu` remains private until P06 public beta sign-off (`#60`–`#63`).
