<!-- ndx-ste-mode: description -->
# TUI

> **Historical manual snapshot.** This page describes the earlier standalone Ops Mon. Use the [current Ops Mon guide](Ops-Mon) for workspace guidance. See the [historical manual index](Historical-Product-Manuals) for all chapters.

Ops Mon supports **Grid**, **Slideshow**, and **Focus** views down to **24 columns × 8 rows**.

## Keybindings

- `h` / `l` or `Left` / `Right`: Move to previous or next host.
- `j` / `k` or `Down` / `Up`: Scroll metrics down or up for the selected host.
- `g` / `s`: Switch to **Grid** or **Slideshow**.
- `Space`: Pause or resume automatic slideshow rotation.
- `Enter`: Focus the selected host or return to the previous view.
- `Esc`: Close help or leave Focus view.
- `b` / `f`: Toggle percentage bars or footer.
- `?`: Open or close help.
- `q` or `Ctrl+C`: Quit and restore the terminal.

## Display Modes and Evidence

- **Grid (`Herdr` pattern):** Compares multiple hosts side by side (`columns: 2`), paginates automatically, and marks the selected host with `>`.
- **Slideshow (`Moshi` pattern):** Rotates one host at a time (`slideSeconds`), pauses on Focus or Help, and uses `theme: "mono"` and `glyphs: "ascii"`.
- **Evidence boundary:** Local and isolated SSH PTY benchmarks passed (`Herdr` release budgets verified), while the physical mobile `Moshi` trial remains open (`#19`, `#20`, `#21`).
