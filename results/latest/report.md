# MUI X Data Grid vs AG Grid vs TanStack Table vs Infinite Table — benchmark report

- Run: `ci` · 2026-12-10T03:23:00.834Z
- MUI X Data Grid 9.19.0 · AG Grid 37.0.0 · TanStack Table 9.3.1 · Infinite Table 12.0.0
- 1,000,000 rows (data checksum `1000000:19e5eebe`) × 20 columns, identical data for every grid
- Chrome 136.0.7103.25 · headless · CPU throttling 1× · viewport 1400×1000
- 5 measured runs per grid per scenario (+1 warmup, discarded), interleaved, fresh browser context per run
- Linux 7.0.0-1020-azure x64 · AMD EPYC 9V74 80-Core Processor × 4
- Served from http://localhost:5560/
- Grid body: 757-758 px high, with the same number of rows in view in every grid (to get there, the setup made the boxes taller: MUI X +14 px, Infinite +22 px)

The "Infinite vs ..." columns compare Infinite Table with one other grid: the ratio of the medians (Infinite / other, so < 1 means Infinite has the lower value), its 95% bootstrap confidence interval, and the grid that does better. A grid is only named when the interval excludes 1; "≈" means no significant difference. When the other grid has zeros among its values (e.g. 0% blank samples) a ratio means nothing, so the difference of the medians (Infinite − other) and its interval are shown instead, and a grid is only named when that interval excludes 0.

# 1,000,000 rows

Scroll range - browsers cap element sizes (Chrome ~16.7M-33.5M px, depending on the version), so a grid has to map the scrollbar onto the rows when the content is taller than that. One that doesn't can't reach its last rows: its scrolling results are for the rows it can reach, and the same wheel gesture goes over fewer rows in it.

| | MUI X | AG Grid | TanStack | Infinite |
|---|---:|---:|---:|---:|
| Last row reachable with the scrollbar | **no** - stops at row 838,860 | yes (1,000,000) | **no** - stops at row 838,860 | yes (1,000,000) |
| Native scroll range | 33,553,620 px | 31,999,242 px | 33,553,632 px | 31,999,242 px |
| Content px per scrollbar px | 1.000 | 1.250 | 1.000 | 1.250 |

## mount - 1,000,000 rows

Mount the grid with all the rows (data already in memory). "Visible" = from setState to the end of the first frame committed with the whole viewport (first/last visible row and column) showing the right content. "Settled" = until the first frame committed after the grid's last DOM mutation. Memory = what the grid retains after GC: the JS heap and the ArrayBuffers it adds (after mount - before mount), plus all of the page's WebAssembly memory - nothing but a grid would use WebAssembly on these pages, so it is all the grid's, rows it copied before the mount included.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Time to first rows painted (lower is better) | 790 ms (±12.5) | 723 ms (±7.51) | 763 ms (±10.0) | 546 ms (±27.1) | 0.69 × (0.63–0.72) **Infinite** | 0.76 × (0.69–0.79) **Infinite** | 0.72 × (0.65–0.75) **Infinite** |
| Time until settled (lower is better) | 790 ms (±12.5) | 826 ms (±7.55) | 763 ms (±10.0) | 546 ms (±18.2) | 0.69 × (0.66–0.72) **Infinite** | 0.66 × (0.63–0.69) **Infinite** | 0.72 × (0.68–0.75) **Infinite** |
| Main thread: scripting (lower is better) | 775 ms (±12.7) | 697 ms (±7.87) | 752 ms (±10.1) | 513 ms (±21.1) | 0.66 × (0.62–0.69) **Infinite** | 0.74 × (0.69–0.77) **Infinite** | 0.68 × (0.64–0.71) **Infinite** |
| Main thread: layout (lower is better) | 5.04 ms (±0.13) | 6.71 ms (±0.11) | 4.60 ms (±0.04) | 5.71 ms (±0.29) | 1.13 × (1.09–1.25) **MUI X** | 0.85 × (0.84–0.94) **Infinite** | 1.24 × (1.22–1.37) **TanStack** |
| Main thread: style recalc (lower is better) | 5.42 ms (±0.10) | 12.4 ms (±0.21) | 1.91 ms (±0.34) | 11.9 ms (±0.50) | 2.20 × (2.08–2.30) **MUI X** | 0.96 × (0.90–1.00) ≈ | 6.26 × (4.50–6.70) **TanStack** |
| Main thread: all tasks (lower is better) | 793 ms (±12.6) | 762 ms (±12.9) | 765 ms (±9.76) | 551 ms (±14.9) | 0.70 × (0.68–0.73) **Infinite** | 0.72 × (0.70–0.76) **Infinite** | 0.72 × (0.70–0.75) **Infinite** |
| Memory retained by grid: total (lower is better) | 145 MB (±0.00) | 202 MB (±0.00) | 302 MB (±0.00) | 90.7 MB (±0.42) | 0.62 × (0.62–0.62) **Infinite** | 0.45 × (0.44–0.45) **Infinite** | 0.30 × (0.30–0.30) **Infinite** |
| JS heap retained by grid (lower is better) | 145 MB (±0.00) | 202 MB (±0.00) | 287 MB (±0.00) | 90.7 MB (±0.42) | 0.62 × (0.62–0.62) **Infinite** | 0.45 × (0.44–0.45) **Infinite** | 0.32 × (0.31–0.32) **Infinite** |
| ArrayBuffers retained by grid (lower is better) | 0.03 MB (±0.00) | 0.06 MB (±0.00) | 15.3 MB (±0.00) | 0.00 MB (±0.00) | 0.12 × (0.12–0.12) **Infinite** | 0.05 × (0.05–0.05) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| WebAssembly memory (lower is better) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| DOM elements in grid (lower is better) | 530 (±0.00) | 634 (±0.00) | 352 (±0.00) | 609 (±0.00) | 1.15 × (1.15–1.15) **MUI X** | 0.96 × (0.96–0.96) **Infinite** | 1.73 × (1.73–1.73) **TanStack** |

## sort-string - 1,000,000 rows

Click the "code" column header (string column, unique-ish values) - first click sorts ascending (cold), second click descending. Measured from pointerdown to the end of the first frame committed with all visible rows sorted (and each row consistent: its cells belong to the same data row).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Ascending: click to sorted rows painted (lower is better) | 4463 ms (±150) | 3812 ms (±68.1) | 4931 ms (±81.7) | 1823 ms (±12.9) | 0.41 × (0.38–0.42) **Infinite** | 0.48 × (0.47–0.49) **Infinite** | 0.37 × (0.36–0.38) **Infinite** |
| Ascending: click to settled (lower is better) | 4463 ms (±150) | 3812 ms (±68.1) | 4931 ms (±81.7) | 1832 ms (±15.5) | 0.41 × (0.38–0.42) **Infinite** | 0.48 × (0.47–0.50) **Infinite** | 0.37 × (0.36–0.38) **Infinite** |
| Descending: click to sorted rows painted (lower is better) | 4586 ms (±110) | 3751 ms (±75.7) | 4830 ms (±83.4) | 2041 ms (±67.0) | 0.45 × (0.43–0.47) **Infinite** | 0.54 × (0.52–0.58) **Infinite** | 0.42 × (0.41–0.45) **Infinite** |
| Descending: click to settled (lower is better) | 4586 ms (±110) | 3751 ms (±75.7) | 4830 ms (±83.4) | 2041 ms (±67.0) | 0.45 × (0.43–0.47) **Infinite** | 0.54 × (0.52–0.58) **Infinite** | 0.42 × (0.41–0.45) **Infinite** |
| Ascending: main thread scripting (lower is better) | 4450 ms (±150) | 3794 ms (±68.1) | 4922 ms (±81.7) | 1808 ms (±12.7) | 0.41 × (0.38–0.41) **Infinite** | 0.48 × (0.47–0.49) **Infinite** | 0.37 × (0.36–0.38) **Infinite** |
| Descending: main thread scripting (lower is better) | 4576 ms (±110) | 3736 ms (±75.3) | 4820 ms (±83.5) | 2025 ms (±67.1) | 0.44 × (0.43–0.47) **Infinite** | 0.54 × (0.52–0.58) **Infinite** | 0.42 × (0.41–0.45) **Infinite** |

## sort-number - 1,000,000 rows

Click the "salary" column header (number column, unique-ish values) - first click sorts ascending (cold), second click descending. Measured from pointerdown to the end of the first frame committed with all visible rows sorted (and each row consistent: its cells belong to the same data row).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Ascending: click to sorted rows painted (lower is better) | 2307 ms (±31.6) | 3147 ms (±37.6) | 4149 ms (±50.5) | 595 ms (±4.72) | 0.26 × (0.25–0.26) **Infinite** | 0.19 × (0.18–0.19) **Infinite** | 0.14 × (0.14–0.15) **Infinite** |
| Ascending: click to settled (lower is better) | 2307 ms (±31.6) | 3147 ms (±37.6) | 4149 ms (±50.5) | 613 ms (±4.43) | 0.27 × (0.26–0.27) **Infinite** | 0.19 × (0.19–0.20) **Infinite** | 0.15 × (0.14–0.15) **Infinite** |
| Descending: click to sorted rows painted (lower is better) | 3245 ms (±67.3) | 3293 ms (±22.3) | 3943 ms (±25.6) | 627 ms (±38.2) | 0.19 × (0.17–0.20) **Infinite** | 0.19 × (0.17–0.20) **Infinite** | 0.16 × (0.14–0.17) **Infinite** |
| Descending: click to settled (lower is better) | 3245 ms (±67.3) | 3293 ms (±22.3) | 3943 ms (±25.6) | 627 ms (±38.2) | 0.19 × (0.17–0.20) **Infinite** | 0.19 × (0.17–0.20) **Infinite** | 0.16 × (0.14–0.17) **Infinite** |
| Ascending: main thread scripting (lower is better) | 2293 ms (±31.1) | 3140 ms (±35.3) | 4139 ms (±50.5) | 580 ms (±3.75) | 0.25 × (0.25–0.26) **Infinite** | 0.18 × (0.18–0.19) **Infinite** | 0.14 × (0.14–0.14) **Infinite** |
| Descending: main thread scripting (lower is better) | 3235 ms (±67.4) | 3278 ms (±22.2) | 3935 ms (±25.6) | 610 ms (±38.2) | 0.19 × (0.17–0.20) **Infinite** | 0.19 × (0.17–0.20) **Infinite** | 0.16 × (0.14–0.16) **Infinite** |

## scroll-jump - 1,000,000 rows

Programmatic jumps to 10 far-away scroll positions (like dragging the scrollbar thumb). Measured from setting scrollTop to the end of the first frame committed with the first and last visible rows showing the right content, at the right position.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Jump to rows painted (median of jumps) (lower is better) | 24.2 ms (±0.82) | 40.1 ms (±1.65) | 13.5 ms (±0.21) | 39.3 ms (±1.29) | 1.63 × (1.49–1.65) **MUI X** | 0.98 × (0.91–1.03) ≈ | 2.92 × (2.70–2.95) **TanStack** |
| Jump to rows painted (worst jump) (lower is better) | 49.7 ms (±1.31) | 78.5 ms (±7.14) | 39.4 ms (±1.36) | 51.6 ms (±8.96) | 1.04 × (0.99–1.42) ≈ | 0.66 × (0.55–0.90) **Infinite** | 1.31 × (1.24–1.79) **TanStack** |
| Jump to settled (median of jumps) (lower is better) | 24.2 ms (±0.82) | 40.1 ms (±1.65) | 13.5 ms (±0.21) | 39.3 ms (±1.29) | 1.63 × (1.49–1.65) **MUI X** | 0.98 × (0.91–1.03) ≈ | 2.92 × (2.70–2.95) **TanStack** |
| Main thread scripting (all jumps) (lower is better) | 170 ms (±3.42) | 285 ms (±15.6) | 89.8 ms (±7.33) | 227 ms (±9.66) | 1.33 × (1.28–1.42) **MUI X** | 0.80 × (0.72–0.85) **Infinite** | 2.53 × (2.15–2.70) **TanStack** |

## scroll-vertical - 1,000,000 rows

Wheel-scroll down 24000px at 8000px/s (Input.synthesizeScrollGesture - real input pipeline, same gesture for every grid). Frame outcomes come from Chrome's compositor (PipelineReporter): "partial" = frame shown without the main thread's update, "dropped" = no new frame. rAF frame intervals and Long Animation Frames come from the page.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Frames fully presented (higher is better) | 50.3 % (±0.06) | 49.4 % (±0.21) | 50.1 % (±0.33) | 64.9 % (±0.80) | 1.29 × (1.26–1.29) **Infinite** | 1.31 × (1.28–1.32) **Infinite** | 1.29 × (1.26–1.31) **Infinite** |
| Frames presented without main-thread update (lower is better) | 49.5 % (±0.06) | 48.6 % (±0.22) | 49.3 % (±0.34) | 35.1 % (±0.80) | 0.71 × (0.71–0.75) **Infinite** | 0.72 × (0.72–0.76) **Infinite** | 0.71 × (0.71–0.75) **Infinite** |
| Frames dropped (lower is better) | 0.27 % (±0.12) | 1.97 % (±0.43) | 0.55 % (±0.67) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Main thread frame rate (rAF) (higher is better) | 60.0 fps (±0.14) | 58.1 fps (±0.49) | 59.7 fps (±0.77) | 55.2 fps (±0.23) | 0.92 × (0.91–0.92) **MUI X** | 0.95 × (0.93–0.96) **AG Grid** | 0.92 × (0.92–0.95) **TanStack** |
| p95 rAF frame interval (lower is better) | 16.8 ms (±0.05) | 16.8 ms (±0.04) | 16.8 ms (±0.05) | 16.8 ms (±0.00) | 1.00 × (1.00–1.01) **MUI X** | 1.00 × (1.00–1.01) ≈ | 1.00 × (1.00–1.01) **TanStack** |
| Worst rAF frame interval (lower is better) | 16.8 ms (±7.38) | 33.4 ms (±0.00) | 33.4 ms (±39.7) | 117 ms (±7.44) | 6.94 × (3.50–6.95) **MUI X** | 3.49 × (2.99–3.49) **AG Grid** | 3.49 × (1.00–6.94) **TanStack** |
| rAF intervals > 25ms (lower is better) | 0.00 % (±0.24) | 3.33 % (±0.86) | 0.54 % (±0.24) | 3.49 % (±0.50) | +3.49 (+2.92 to +4.12) **MUI X** | 1.05 × (0.88–2.13) ≈ | +2.95 (+2.38 to +3.58) **TanStack** |
| Long animation frames: total blocking (lower is better) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Main thread: scripting (lower is better) | 641 ms (±11.4) | 930 ms (±14.6) | 390 ms (±23.8) | 819 ms (±11.7) | 1.28 × (1.25–1.32) **MUI X** | 0.88 × (0.87–0.91) **Infinite** | 2.10 × (1.96–2.32) **TanStack** |
| Main thread: layout (lower is better) | 69.0 ms (±3.42) | 109 ms (±2.57) | 91.0 ms (±3.55) | 102 ms (±4.06) | 1.47 × (1.32–1.60) **MUI X** | 0.93 × (0.89–1.01) ≈ | 1.12 × (1.04–1.21) **TanStack** |
| Main thread: style recalc (lower is better) | 101 ms (±1.78) | 437 ms (±10.8) | 49.1 ms (±1.12) | 268 ms (±3.76) | 2.66 × (2.60–2.74) **MUI X** | 0.61 × (0.60–0.64) **Infinite** | 5.47 × (5.30–5.65) **TanStack** |
| Main thread: all tasks (lower is better) | 1544 ms (±24.2) | 1951 ms (±31.8) | 1043 ms (±29.6) | 1777 ms (±15.1) | 1.15 × (1.12–1.17) **MUI X** | 0.91 × (0.90–0.94) **Infinite** | 1.70 × (1.66–1.78) **TanStack** |

## scroll-horizontal - 1,000,000 rows

Wheel-scroll right/left over all columns, 4 sweeps at 4000px/s (Input.synthesizeScrollGesture - real input pipeline, same gesture for every grid). Frame outcomes come from Chrome's compositor (PipelineReporter): "partial" = frame shown without the main thread's update, "dropped" = no new frame. rAF frame intervals and Long Animation Frames come from the page.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Frames fully presented (higher is better) | 67.1 % (±8.44) | 88.0 % (±1.34) | 80.3 % (±0.00) | 95.1 % (±4.89) | 1.42 × (1.13–1.64) **Infinite** | 1.08 × (0.99–1.12) ≈ | 1.19 × (1.08–1.20) **Infinite** |
| Frames presented without main-thread update (lower is better) | 31.8 % (±8.20) | 11.2 % (±0.73) | 19.0 % (±0.00) | 4.86 % (±4.54) | 0.15 × (0.10–0.56) **Infinite** | 0.43 × (0.31–1.12) ≈ | 0.26 × (0.18–0.65) **Infinite** |
| Frames dropped (lower is better) | 1.35 % (±0.38) | 0.80 % (±0.68) | 0.70 % (±0.00) | 0.00 % (±0.57) | 0.00 × (0.00–0.94) **Infinite** | 0.00 × (0.00–1.58) ≈ | 0.00 × (0.00–1.80) ≈ |
| Main thread frame rate (rAF) (higher is better) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ |
| p95 rAF frame interval (lower is better) | 16.7 ms (±0.04) | 16.8 ms (±0.04) | 16.8 ms (±0.04) | 16.7 ms (±0.04) | 1.00 × (0.99–1.01) ≈ | 0.99 × (0.99–1.00) ≈ | 0.99 × (0.99–1.00) ≈ |
| Worst rAF frame interval (lower is better) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ |
| rAF intervals > 25ms (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Long animation frames: total blocking (lower is better) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Main thread: scripting (lower is better) | 360 ms (±13.2) | 263 ms (±5.76) | 154 ms (±2.97) | 180 ms (±7.74) | 0.50 × (0.46–0.53) **Infinite** | 0.68 × (0.64–0.72) **Infinite** | 1.17 × (1.09–1.23) **TanStack** |
| Main thread: layout (lower is better) | 48.3 ms (±0.87) | 66.4 ms (±0.86) | 47.6 ms (±1.03) | 12.5 ms (±1.88) | 0.26 × (0.25–0.34) **Infinite** | 0.19 × (0.18–0.25) **Infinite** | 0.26 × (0.25–0.35) **Infinite** |
| Main thread: style recalc (lower is better) | 24.5 ms (±0.48) | 43.7 ms (±0.38) | 13.5 ms (±0.40) | 49.8 ms (±1.26) | 2.03 × (1.94–2.09) **MUI X** | 1.14 × (1.09–1.17) **AG Grid** | 3.68 × (3.46–3.78) **TanStack** |
| Main thread: all tasks (lower is better) | 765 ms (±20.6) | 779 ms (±8.79) | 408 ms (±7.55) | 523 ms (±3.66) | 0.68 × (0.65–0.69) **Infinite** | 0.67 × (0.66–0.68) **Infinite** | 1.28 × (1.24–1.30) **TanStack** |

## correctness-vertical - 1,000,000 rows

Same kind of vertical wheel gesture, faster (20000px/s). After every painted frame, samples points across the body and checks the cell there is the one that should be there for the current scroll position: "blank" = no cell, "wrong" = a cell for another row/column (stale content, or position lagging behind the scroll). This is the main thread's view of the frame; it reads layout, so it is never combined with the timing passes.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Blank samples (lower is better) | 0.00 % (±0.00) | 2.35 % (±0.82) | 2.47 % (±0.51) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Wrong/stale samples (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 74.9 % (±1.56) | +74.9 (+72.2 to +76.3) **MUI X** | +74.9 (+72.2 to +76.3) **AG Grid** | +74.9 (+72.2 to +76.3) **TanStack** |
| Frames with any blank/wrong sample (lower is better) | 0.00 % (±0.00) | 11.8 % (±4.12) | 12.3 % (±2.54) | 80.0 % (±2.09) | +80.0 (+77.8 to +82.9) **MUI X** | 6.80 × (4.71–13.1) **AG Grid** | 6.49 × (5.00–9.03) **TanStack** |
| Worst frame: correct samples (higher is better) | 100 % (±0.00) | 80.0 % (±0.00) | 80.0 % (±0.00) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **MUI X** | 0.00 × (0.00–0.00) **AG Grid** | 0.00 × (0.00–0.00) **TanStack** |

## correctness-horizontal - 1,000,000 rows

Same kind of horizontal wheel gesture. After every painted frame, samples points across the body and checks the cell there is the one that should be there for the current scroll position: "blank" = no cell, "wrong" = a cell for another row/column (stale content, or position lagging behind the scroll). This is the main thread's view of the frame; it reads layout, so it is never combined with the timing passes.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Blank samples (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Wrong/stale samples (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Frames with any blank/wrong sample (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Worst frame: correct samples (higher is better) | 100 % (±0.00) | 100 % (±0.00) | 100 % (±0.00) | 100 % (±0.00) | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ |

## visual-blank-vertical - 1,000,000 rows

Fast vertical wheel gesture (20000px/s) while recording what the compositor actually displays (CDP screencast). Each frame is checked for blank areas: vertical runs of the body with no text where rows should be. Unlike the correctness probe, this also catches the compositor scrolling ahead of the main thread. Screencast capture skips frames under load and adds overhead - compare the grids, not absolute numbers.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Captured frames with blank rows (lower is better) | 0.00 % (±0.00) | 79.3 % (±2.30) | 10.2 % (±2.06) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Blank body area (avg over frames) (lower is better) | 0.00 % (±0.00) | 39.3 % (±1.71) | 4.66 % (±1.68) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Worst frame: blank rows (lower is better) | 0.00 rows (±0.00) | 18.0 rows (±0.00) | 18.0 rows (±0.00) | 0.00 rows (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Captured frames (higher is better) | 53.0 (±1.34) | 29.0 (±1.10) | 58.0 (±1.14) | 58.0 (±1.48) | 1.09 × (1.06–1.18) **Infinite** | 2.00 × (2.00–2.19) **Infinite** | 1.00 × (0.97–1.03) ≈ |

## updates-low - 1,000,000 rows

Live updates, low frequency. The grid shows the rows in the order of the data. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 522 ms (±6.74) | 112 ms (±4.74) | 550 ms (±14.6) | 329 ms (±6.50) | 0.63 × (0.61–0.65) **Infinite** | 2.94 × (2.81–3.12) **AG Grid** | 0.60 × (0.58–0.63) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 699 ms (±11.5) | 133 ms (±8.00) | 863 ms (±9.69) | 453 ms (±13.2) | 0.65 × (0.61–0.67) **Infinite** | 3.40 × (3.22–3.83) **AG Grid** | 0.52 × (0.50–0.54) **Infinite** |
| Update to settled (median of updates) (lower is better) | 522 ms (±6.74) | 112 ms (±4.74) | 550 ms (±14.6) | 329 ms (±6.50) | 0.63 × (0.61–0.65) **Infinite** | 2.94 × (2.81–3.12) **AG Grid** | 0.60 × (0.58–0.63) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 3.99 ms (±0.28) | 4.06 ms (±0.81) | 5.09 ms (±0.41) | 3.02 ms (±0.16) | 0.76 × (0.70–0.85) **Infinite** | 0.74 × (0.54–0.89) **Infinite** | 0.59 × (0.53–0.67) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 2.36 ms (±0.11) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.32 ms (±0.03) | 0.14 × (0.11–0.15) **Infinite** | +0.32 (+0.27 to +0.34) **AG Grid** | +0.32 (+0.27 to +0.34) **TanStack** |
| Main thread: all tasks (all updates) (lower is better) | 2805 ms (±25.4) | 734 ms (±25.1) | 3098 ms (±53.7) | 1784 ms (±34.8) | 0.64 × (0.61–0.65) **Infinite** | 2.43 × (2.28–2.50) **AG Grid** | 0.58 × (0.55–0.59) **Infinite** |

## updates-low-sorted - 1,000,000 rows

Live updates, low frequency. The grid shows sorted by salary, highest first - the updates change the salaries, so rows move. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 2502 ms (±25.0) | 4179 ms (±69.0) | 4889 ms (±37.9) | 538 ms (±9.10) | 0.22 × (0.21–0.22) **Infinite** | 0.13 × (0.13–0.13) **Infinite** | 0.11 × (0.11–0.11) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 2911 ms (±34.9) | 4202 ms (±86.6) | 5569 ms (±65.5) | 680 ms (±42.7) | 0.23 × (0.22–0.26) **Infinite** | 0.16 × (0.15–0.18) **Infinite** | 0.12 × (0.12–0.14) **Infinite** |
| Update to settled (median of updates) (lower is better) | 2502 ms (±25.0) | 4179 ms (±69.0) | 4889 ms (±37.9) | 538 ms (±9.10) | 0.22 × (0.21–0.22) **Infinite** | 0.13 × (0.13–0.13) **Infinite** | 0.11 × (0.11–0.11) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 6.18 ms (±0.08) | 5.14 ms (±0.09) | 8.81 ms (±0.54) | 11.7 ms (±1.01) | 1.89 × (1.73–2.18) **MUI X** | 2.27 × (2.08–2.62) **AG Grid** | 1.32 × (1.22–1.53) **TanStack** |
| Main thread: style recalc (all updates) (lower is better) | 14.8 ms (±0.47) | 13.7 ms (±3.20) | 7.79 ms (±0.78) | 0.38 ms (±0.03) | 0.03 × (0.02–0.03) **Infinite** | 0.03 × (0.02–0.03) **Infinite** | 0.05 × (0.04–0.06) **Infinite** |
| Main thread: all tasks (all updates) (lower is better) | 12910 ms (±81.1) | 21015 ms (±340) | 25442 ms (±557) | 2852 ms (±62.7) | 0.22 × (0.22–0.23) **Infinite** | 0.14 × (0.13–0.14) **Infinite** | 0.11 × (0.11–0.12) **Infinite** |

## updates-low-filtered - 1,000,000 rows

Live updates, low frequency. The grid shows filtered to a salary of at least 115,000 (about half of the rows) - the updates change the salaries, so rows go in and out of the filter. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 789 ms (±21.8) | 317 ms (±9.70) | 2054 ms (±66.4) | 307 ms (±11.9) | 0.39 × (0.37–0.42) **Infinite** | 0.97 × (0.92–1.04) ≈ | 0.15 × (0.14–0.16) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 977 ms (±31.5) | 368 ms (±7.03) | 2553 ms (±74.8) | 431 ms (±9.85) | 0.44 × (0.42–0.46) **Infinite** | 1.17 × (1.13–1.22) **AG Grid** | 0.17 × (0.16–0.17) **Infinite** |
| Update to settled (median of updates) (lower is better) | 789 ms (±21.8) | 317 ms (±9.70) | 2054 ms (±66.4) | 310 ms (±10.4) | 0.39 × (0.37–0.42) **Infinite** | 0.98 × (0.93–1.04) ≈ | 0.15 × (0.14–0.16) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 5.06 ms (±7.37) | 5.38 ms (±0.10) | 4.94 ms (±0.32) | 4.66 ms (±0.45) | 0.92 × (0.22–1.11) ≈ | 0.87 × (0.83–1.04) ≈ | 0.94 × (0.91–1.16) ≈ |
| Main thread: style recalc (all updates) (lower is better) | 4.18 ms (±0.16) | 2.12 ms (±0.07) | 1.47 ms (±0.04) | 0.55 ms (±0.03) | 0.13 × (0.12–0.14) **Infinite** | 0.26 × (0.23–0.28) **Infinite** | 0.38 × (0.33–0.40) **Infinite** |
| Main thread: all tasks (all updates) (lower is better) | 4167 ms (±102) | 1767 ms (±22.8) | 10073 ms (±188) | 1701 ms (±45.9) | 0.41 × (0.39–0.42) **Infinite** | 0.96 × (0.92–0.99) **Infinite** | 0.17 × (0.16–0.17) **Infinite** |

## updates-low-grouped - 1,000,000 rows

Live updates, low frequency. The grid shows grouped by department (10 collapsed groups), with the sum of the salaries of each group - the updates change the salaries, so the sums change. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | Infinite median (sd) | Infinite vs TanStack |
|---|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 2007 ms (±16.2) | 1059 ms (±8.24) | 0.53 × (0.52–0.54) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 3941 ms (±131) | 1303 ms (±26.5) | 0.33 × (0.32–0.35) **Infinite** |
| Update to settled (median of updates) (lower is better) | 2007 ms (±16.2) | 1059 ms (±8.24) | 0.53 × (0.52–0.54) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 2.61 ms (±0.11) | 1.56 ms (±0.06) | 0.60 × (0.56–0.67) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 0.00 ms (±0.00) | 0.50 ms (±0.02) | +0.50 (+0.47 to +0.51) **TanStack** |
| Main thread: all tasks (all updates) (lower is better) | 12984 ms (±188) | 5549 ms (±45.2) | 0.43 × (0.42–0.44) **Infinite** |

## updates-high - 1,000,000 rows

Live updates, high frequency. The grid shows the rows in the order of the data. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 1105 ms (±59.2) | 165 ms (±34.8) | 1101 ms (±93.3) | 411 ms (±24.7) | 0.37 × (0.34–0.42) **Infinite** | 2.49 × (2.23–4.47) **AG Grid** | 0.37 × (0.34–0.44) **Infinite** |
| Update delay, p95 (lower is better) | 581 ms (±3.36) | 98.1 ms (±5.41) | 782 ms (±19.7) | 365 ms (±21.2) | 0.63 × (0.60–0.69) **Infinite** | 3.72 × (3.58–4.43) **AG Grid** | 0.47 × (0.44–0.51) **Infinite** |
| Frames committed per second (higher is better) | 2.56 fps (±0.03) | 10.4 fps (±0.56) | 1.57 fps (±0.03) | 4.78 fps (±0.21) | 1.87 × (1.84–2.06) **Infinite** | 0.46 × (0.44–0.51) **AG Grid** | 3.04 × (2.94–3.34) **Infinite** |
| Gap between frames, p95 (lower is better) | 747 ms (±9.88) | 130 ms (±16.5) | 908 ms (±13.2) | 465 ms (±14.6) | 0.62 × (0.60–0.65) **Infinite** | 3.58 × (3.04–4.16) **AG Grid** | 0.51 × (0.49–0.53) **Infinite** |
| Longest gap between frames (lower is better) | 836 ms (±29.0) | 209 ms (±14.6) | 935 ms (±9.51) | 493 ms (±35.9) | 0.59 × (0.54–0.66) **Infinite** | 2.36 × (2.15–2.78) **AG Grid** | 0.53 × (0.50–0.59) **Infinite** |
| Long tasks: total blocking time (lower is better) | 4461 ms (±58.6) | 1938 ms (±133) | 4645 ms (±92.5) | 3657 ms (±33.9) | 0.82 × (0.81–0.84) **Infinite** | 1.89 × (1.73–2.02) **AG Grid** | 0.79 × (0.77–0.81) **Infinite** |
| Main thread: layout (lower is better) | 3.35 ms (±0.10) | 29.9 ms (±1.11) | 7.17 ms (±2.33) | 6.55 ms (±0.05) | 1.96 × (1.94–2.09) **MUI X** | 0.22 × (0.21–0.23) **Infinite** | 0.91 × (0.53–0.93) **Infinite** |
| Main thread: style recalc (lower is better) | 2.12 ms (±0.02) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.32 ms (±0.03) | 0.15 × (0.13–0.16) **Infinite** | +0.32 (+0.28 to +0.35) **AG Grid** | +0.32 (+0.28 to +0.35) **TanStack** |
| Main thread: all tasks (lower is better) | 5086 ms (±59.3) | 4141 ms (±33.8) | 5083 ms (±90.0) | 4392 ms (±24.9) | 0.86 × (0.85–0.88) **Infinite** | 1.06 × (1.05–1.08) **AG Grid** | 0.86 × (0.85–0.89) **Infinite** |

## updates-high-sorted - 1,000,000 rows

Live updates, high frequency. The grid shows sorted by salary, highest first - the updates change the salaries, so rows move. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 3512 ms (±51.7) | 8452 ms (±180) | 6487 ms (±51.2) | 742 ms (±62.1) | 0.21 × (0.21–0.25) **Infinite** | 0.09 × (0.08–0.10) **Infinite** | 0.11 × (0.11–0.13) **Infinite** |
| Update delay, p95 (lower is better) | 2495 ms (±22.0) | 3771 ms (±1.73) | 5363 ms (±74.7) | 574 ms (±59.2) | 0.23 × (0.22–0.27) **Infinite** | 0.15 × (0.14–0.18) **Infinite** | 0.11 × (0.10–0.13) **Infinite** |
| Frames committed per second (higher is better) | 0.53 fps (±0.00) | 0.24 fps (±0.00) | 0.19 fps (±0.00) | 2.76 fps (±0.14) | 5.17 × (5.02–5.58) **Infinite** | 11.4 × (11.1–12.4) **Infinite** | 14.4 × (14.0–15.6) **Infinite** |
| Gap between frames, p95 (lower is better) | 2678 ms (±18.0) | 7805 ms (±107) | 5556 ms (±69.9) | 730 ms (±47.4) | 0.27 × (0.25–0.29) **Infinite** | 0.09 × (0.09–0.10) **Infinite** | 0.13 × (0.12–0.14) **Infinite** |
| Longest gap between frames (lower is better) | 2714 ms (±21.4) | 8204 ms (±112) | 5590 ms (±74.9) | 770 ms (±40.5) | 0.28 × (0.25–0.29) **Infinite** | 0.09 × (0.08–0.10) **Infinite** | 0.14 × (0.12–0.14) **Infinite** |
| Long tasks: total blocking time (lower is better) | 7217 ms (±60.1) | 12223 ms (±176) | 10348 ms (±50.8) | 4233 ms (±99.3) | 0.59 × (0.57–0.60) **Infinite** | 0.35 × (0.33–0.36) **Infinite** | 0.41 × (0.40–0.42) **Infinite** |
| Main thread: layout (lower is better) | 3.67 ms (±0.07) | 3.12 ms (±0.09) | 4.68 ms (±0.35) | 16.1 ms (±11.8) | 4.39 × (4.29–11.0) **MUI X** | 5.15 × (4.83–12.9) **AG Grid** | 3.44 × (3.18–8.61) **TanStack** |
| Main thread: style recalc (lower is better) | 7.53 ms (±0.57) | 7.92 ms (±0.48) | 3.50 ms (±0.52) | 0.38 ms (±0.06) | 0.05 × (0.04–0.06) **Infinite** | 0.05 × (0.03–0.05) **Infinite** | 0.11 × (0.08–0.14) **Infinite** |
| Main thread: all tasks (lower is better) | 7493 ms (±51.7) | 12434 ms (±180) | 10469 ms (±51.3) | 4725 ms (±62.1) | 0.63 × (0.63–0.65) **Infinite** | 0.38 × (0.37–0.39) **Infinite** | 0.45 × (0.45–0.46) **Infinite** |

## updates-high-filtered - 1,000,000 rows

Live updates, high frequency. The grid shows filtered to a salary of at least 115,000 (about half of the rows) - the updates change the salaries, so rows go in and out of the filter. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 896 ms (±37.4) | 596 ms (±75.9) | 3319 ms (±129) | 485 ms (±76.7) | 0.54 × (0.37–0.56) **Infinite** | 0.81 × (0.55–1.11) ≈ | 0.15 × (0.10–0.15) **Infinite** |
| Update delay, p95 (lower is better) | 789 ms (±2.78) | 319 ms (±3.48) | 2207 ms (±139) | 338 ms (±15.5) | 0.43 × (0.39–0.45) **Infinite** | 1.06 × (0.97–1.10) ≈ | 0.15 × (0.14–0.16) **Infinite** |
| Frames committed per second (higher is better) | 1.85 fps (±0.01) | 3.06 fps (±0.05) | 0.55 fps (±0.01) | 5.36 fps (±0.15) | 2.90 × (2.86–3.05) **Infinite** | 1.75 × (1.72–1.85) **Infinite** | 9.77 × (9.60–10.2) **Infinite** |
| Gap between frames, p95 (lower is better) | 869 ms (±9.73) | 503 ms (±15.2) | 2347 ms (±121) | 415 ms (±20.9) | 0.48 × (0.45–0.51) **Infinite** | 0.82 × (0.77–0.88) **Infinite** | 0.18 × (0.16–0.19) **Infinite** |
| Longest gap between frames (lower is better) | 874 ms (±12.9) | 815 ms (±14.3) | 2409 ms (±134) | 467 ms (±15.5) | 0.53 × (0.51–0.56) **Infinite** | 0.57 × (0.54–0.59) **Infinite** | 0.19 × (0.17–0.20) **Infinite** |
| Long tasks: total blocking time (lower is better) | 4490 ms (±39.9) | 3850 ms (±53.0) | 7080 ms (±129) | 3605 ms (±47.7) | 0.80 × (0.78–0.81) **Infinite** | 0.94 × (0.91–0.96) **Infinite** | 0.51 × (0.49–0.52) **Infinite** |
| Main thread: layout (lower is better) | 4.52 ms (±0.11) | 10.8 ms (±0.31) | 3.92 ms (±0.22) | 10.8 ms (±0.99) | 2.39 × (2.24–2.81) **MUI X** | 1.00 × (0.93–1.17) ≈ | 2.76 × (2.58–3.24) **TanStack** |
| Main thread: style recalc (lower is better) | 4.07 ms (±0.03) | 2.86 ms (±0.11) | 1.30 ms (±0.16) | 0.85 ms (±0.08) | 0.21 × (0.19–0.24) **Infinite** | 0.30 × (0.27–0.34) **Infinite** | 0.66 × (0.54–0.78) **Infinite** |
| Main thread: all tasks (lower is better) | 4877 ms (±37.4) | 4577 ms (±76.3) | 7301 ms (±127) | 4473 ms (±78.2) | 0.92 × (0.88–0.92) **Infinite** | 0.98 × (0.94–1.01) ≈ | 0.61 × (0.59–0.62) **Infinite** |

## updates-high-grouped - 1,000,000 rows

Live updates, high frequency. The grid shows grouped by department (10 collapsed groups), with the sum of the salaries of each group - the updates change the salaries, so the sums change. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | Infinite median (sd) | Infinite vs TanStack |
|---|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 2607 ms (±104) | 1621 ms (±110) | 0.62 × (0.59–0.72) **Infinite** |
| Update delay, p95 (lower is better) | 2259 ms (±54.6) | 1084 ms (±21.1) | 0.48 × (0.46–0.50) **Infinite** |
| Frames committed per second (higher is better) | 0.46 fps (±0.01) | 1.25 fps (±0.02) | 2.74 × (2.62–2.79) **Infinite** |
| Gap between frames, p95 (lower is better) | 2444 ms (±48.4) | 1240 ms (±16.9) | 0.51 × (0.49–0.52) **Infinite** |
| Longest gap between frames (lower is better) | 2482 ms (±54.8) | 1308 ms (±15.8) | 0.53 × (0.51–0.54) **Infinite** |
| Long tasks: total blocking time (lower is better) | 6427 ms (±104) | 5313 ms (±110) | 0.83 × (0.81–0.87) **Infinite** |
| Main thread: layout (lower is better) | 1.51 ms (±0.10) | 1.48 ms (±0.09) | 0.98 × (0.90–1.15) ≈ |
| Main thread: style recalc (lower is better) | 0.00 ms (±0.00) | 0.28 ms (±0.06) | +0.28 (+0.19 to +0.33) **TanStack** |
| Main thread: all tasks (lower is better) | 6588 ms (±104) | 5616 ms (±108) | 0.85 × (0.84–0.89) **Infinite** |
