# MUI X Data Grid vs AG Grid vs TanStack Table vs Infinite Table — benchmark report

- Run: `ci` · 2026-12-10T23:09:01.322Z
- MUI X Data Grid 9.19.0 · AG Grid 37.0.0 · TanStack Table 9.3.1 · Infinite Table 12.1.0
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
| Time to first rows painted (lower is better) | 667 ms (±16.9) | 618 ms (±10.2) | 655 ms (±5.66) | 475 ms (±27.9) | 0.71 × (0.68–0.79) **Infinite** | 0.77 × (0.74–0.86) **Infinite** | 0.73 × (0.69–0.81) **Infinite** |
| Time until settled (lower is better) | 667 ms (±16.9) | 720 ms (±10.2) | 655 ms (±5.66) | 475 ms (±27.9) | 0.71 × (0.68–0.79) **Infinite** | 0.66 × (0.63–0.74) **Infinite** | 0.73 × (0.69–0.81) **Infinite** |
| Main thread: scripting (lower is better) | 654 ms (±16.8) | 595 ms (±10.4) | 646 ms (±5.68) | 450 ms (±26.8) | 0.69 × (0.66–0.77) **Infinite** | 0.76 × (0.72–0.84) **Infinite** | 0.70 × (0.67–0.78) **Infinite** |
| Main thread: layout (lower is better) | 4.53 ms (±0.22) | 5.91 ms (±0.09) | 4.09 ms (±0.15) | 5.19 ms (±0.99) | 1.15 × (1.03–1.61) **MUI X** | 0.88 × (0.83–1.23) ≈ | 1.27 × (1.17–1.78) **TanStack** |
| Main thread: style recalc (lower is better) | 4.80 ms (±0.15) | 10.8 ms (±0.06) | 1.72 ms (±0.06) | 10.0 ms (±0.21) | 2.09 × (1.96–2.15) **MUI X** | 0.93 × (0.90–0.95) **Infinite** | 5.84 × (5.57–6.20) **TanStack** |
| Main thread: all tasks (lower is better) | 670 ms (±16.9) | 665 ms (±16.8) | 657 ms (±5.34) | 479 ms (±24.1) | 0.71 × (0.69–0.80) **Infinite** | 0.72 × (0.71–0.80) **Infinite** | 0.73 × (0.72–0.81) **Infinite** |
| Memory retained by grid: total (lower is better) | 145 MB (±0.00) | 202 MB (±0.01) | 302 MB (±0.00) | 90.7 MB (±0.03) | 0.62 × (0.62–0.62) **Infinite** | 0.45 × (0.45–0.45) **Infinite** | 0.30 × (0.30–0.30) **Infinite** |
| JS heap retained by grid (lower is better) | 145 MB (±0.00) | 202 MB (±0.01) | 287 MB (±0.00) | 90.7 MB (±0.03) | 0.62 × (0.62–0.62) **Infinite** | 0.45 × (0.45–0.45) **Infinite** | 0.32 × (0.32–0.32) **Infinite** |
| ArrayBuffers retained by grid (lower is better) | 0.03 MB (±0.00) | 0.06 MB (±0.00) | 15.3 MB (±0.00) | 0.00 MB (±0.00) | 0.12 × (0.12–0.12) **Infinite** | 0.05 × (0.05–0.05) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| WebAssembly memory (lower is better) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| DOM elements in grid (lower is better) | 530 (±0.00) | 634 (±0.00) | 352 (±0.00) | 609 (±0.00) | 1.15 × (1.15–1.15) **MUI X** | 0.96 × (0.96–0.96) **Infinite** | 1.73 × (1.73–1.73) **TanStack** |

## sort-string - 1,000,000 rows

Click the "code" column header (string column, unique-ish values) - first click sorts ascending (cold), second click descending. Measured from pointerdown to the end of the first frame committed with all visible rows sorted (and each row consistent: its cells belong to the same data row).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Ascending: click to sorted rows painted (lower is better) | 4290 ms (±71.1) | 3445 ms (±52.1) | 4660 ms (±95.3) | 1695 ms (±55.4) | 0.40 × (0.39–0.42) **Infinite** | 0.49 × (0.48–0.52) **Infinite** | 0.36 × (0.36–0.39) **Infinite** |
| Ascending: click to settled (lower is better) | 4290 ms (±71.1) | 3445 ms (±52.1) | 4660 ms (±95.3) | 1712 ms (±56.0) | 0.40 × (0.39–0.42) **Infinite** | 0.50 × (0.48–0.53) **Infinite** | 0.37 × (0.36–0.39) **Infinite** |
| Descending: click to sorted rows painted (lower is better) | 4278 ms (±126) | 3409 ms (±61.8) | 4707 ms (±146) | 646 ms (±33.0) | 0.15 × (0.14–0.15) **Infinite** | 0.19 × (0.17–0.20) **Infinite** | 0.14 × (0.12–0.14) **Infinite** |
| Descending: click to settled (lower is better) | 4278 ms (±126) | 3409 ms (±61.8) | 4707 ms (±146) | 646 ms (±33.0) | 0.15 × (0.14–0.15) **Infinite** | 0.19 × (0.17–0.20) **Infinite** | 0.14 × (0.12–0.14) **Infinite** |
| Ascending: main thread scripting (lower is better) | 4280 ms (±73.9) | 3429 ms (±53.4) | 4652 ms (±94.8) | 1679 ms (±57.2) | 0.39 × (0.38–0.42) **Infinite** | 0.49 × (0.48–0.52) **Infinite** | 0.36 × (0.35–0.39) **Infinite** |
| Descending: main thread scripting (lower is better) | 4270 ms (±126) | 3396 ms (±61.8) | 4700 ms (±146) | 629 ms (±32.6) | 0.15 × (0.13–0.15) **Infinite** | 0.19 × (0.17–0.19) **Infinite** | 0.13 × (0.12–0.14) **Infinite** |

## sort-number - 1,000,000 rows

Click the "salary" column header (number column, unique-ish values) - first click sorts ascending (cold), second click descending. Measured from pointerdown to the end of the first frame committed with all visible rows sorted (and each row consistent: its cells belong to the same data row).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Ascending: click to sorted rows painted (lower is better) | 2130 ms (±37.8) | 2924 ms (±129) | 3891 ms (±83.9) | 529 ms (±11.2) | 0.25 × (0.24–0.26) **Infinite** | 0.18 × (0.17–0.19) **Infinite** | 0.14 × (0.13–0.14) **Infinite** |
| Ascending: click to settled (lower is better) | 2130 ms (±37.8) | 2924 ms (±129) | 3891 ms (±83.9) | 546 ms (±14.2) | 0.26 × (0.25–0.27) **Infinite** | 0.19 × (0.17–0.19) **Infinite** | 0.14 × (0.14–0.15) **Infinite** |
| Descending: click to sorted rows painted (lower is better) | 2984 ms (±25.8) | 3065 ms (±109) | 3740 ms (±143) | 559 ms (±35.2) | 0.19 × (0.17–0.20) **Infinite** | 0.18 × (0.16–0.20) **Infinite** | 0.15 × (0.14–0.16) **Infinite** |
| Descending: click to settled (lower is better) | 2984 ms (±25.8) | 3065 ms (±109) | 3740 ms (±143) | 559 ms (±35.2) | 0.19 × (0.17–0.20) **Infinite** | 0.18 × (0.16–0.20) **Infinite** | 0.15 × (0.14–0.16) **Infinite** |
| Ascending: main thread scripting (lower is better) | 2118 ms (±38.0) | 2907 ms (±131) | 3883 ms (±83.9) | 513 ms (±11.4) | 0.24 × (0.24–0.25) **Infinite** | 0.18 × (0.16–0.18) **Infinite** | 0.13 × (0.13–0.14) **Infinite** |
| Descending: main thread scripting (lower is better) | 2975 ms (±25.7) | 3043 ms (±113) | 3733 ms (±143) | 543 ms (±35.3) | 0.18 × (0.17–0.20) **Infinite** | 0.18 × (0.16–0.20) **Infinite** | 0.15 × (0.13–0.16) **Infinite** |

## scroll-jump - 1,000,000 rows

Programmatic jumps to 10 far-away scroll positions (like dragging the scrollbar thumb). Measured from setting scrollTop to the end of the first frame committed with the first and last visible rows showing the right content, at the right position.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Jump to rows painted (median of jumps) (lower is better) | 21.7 ms (±1.30) | 35.3 ms (±0.59) | 12.0 ms (±0.32) | 33.9 ms (±1.14) | 1.56 × (1.40–1.67) **MUI X** | 0.96 × (0.93–1.01) ≈ | 2.82 × (2.69–2.99) **TanStack** |
| Jump to rows painted (worst jump) (lower is better) | 42.4 ms (±0.79) | 67.8 ms (±3.14) | 32.3 ms (±2.47) | 51.1 ms (±5.67) | 1.20 × (1.11–1.45) **MUI X** | 0.75 × (0.69–0.92) **Infinite** | 1.58 × (1.40–1.93) **TanStack** |
| Jump to settled (median of jumps) (lower is better) | 21.7 ms (±1.30) | 35.3 ms (±0.59) | 12.0 ms (±0.32) | 33.9 ms (±1.14) | 1.56 × (1.40–1.67) **MUI X** | 0.96 × (0.93–1.01) ≈ | 2.82 × (2.69–2.99) **TanStack** |
| Main thread scripting (all jumps) (lower is better) | 153 ms (±4.99) | 254 ms (±9.29) | 79.2 ms (±1.45) | 210 ms (±3.18) | 1.37 × (1.33–1.44) **MUI X** | 0.83 × (0.77–0.84) **Infinite** | 2.65 × (2.60–2.75) **TanStack** |

## scroll-vertical - 1,000,000 rows

Wheel-scroll down 24000px at 8000px/s (Input.synthesizeScrollGesture - real input pipeline, same gesture for every grid). Frame outcomes come from Chrome's compositor (PipelineReporter): "partial" = frame shown without the main thread's update, "dropped" = no new frame. rAF frame intervals and Long Animation Frames come from the page.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Frames fully presented (higher is better) | 50.3 % (±0.00) | 50.1 % (±0.19) | 50.3 % (±0.08) | 63.5 % (±1.27) | 1.26 × (1.23–1.29) **Infinite** | 1.27 × (1.24–1.30) **Infinite** | 1.26 × (1.23–1.29) **Infinite** |
| Frames presented without main-thread update (lower is better) | 49.5 % (±0.00) | 49.3 % (±0.19) | 49.4 % (±0.08) | 36.0 % (±1.27) | 0.73 × (0.71–0.77) **Infinite** | 0.73 × (0.71–0.77) **Infinite** | 0.73 × (0.71–0.77) **Infinite** |
| Frames dropped (lower is better) | 0.27 % (±0.00) | 0.55 % (±0.38) | 0.28 % (±0.15) | 0.00 % (±0.25) | 0.00 × (0.00–2.06) ≈ | 0.00 × (0.00–1.02) ≈ | 0.00 × (0.00–2.05) ≈ |
| Main thread frame rate (rAF) (higher is better) | 60.0 fps (±0.00) | 59.7 fps (±0.43) | 60.0 fps (±0.18) | 56.1 fps (±0.49) | 0.94 × (0.93–0.95) **MUI X** | 0.94 × (0.94–0.96) **AG Grid** | 0.94 × (0.93–0.95) **TanStack** |
| p95 rAF frame interval (lower is better) | 16.7 ms (±0.05) | 16.8 ms (±0.05) | 16.7 ms (±0.05) | 16.8 ms (±0.00) | 1.01 × (1.00–1.01) **MUI X** | 1.00 × (1.00–1.01) **AG Grid** | 1.01 × (1.00–1.01) ≈ |
| Worst rAF frame interval (lower is better) | 16.8 ms (±0.00) | 33.4 ms (±7.40) | 16.8 ms (±9.04) | 100 ms (±16.7) | 5.95 × (4.96–6.95) **MUI X** | 2.99 × (2.49–5.95) **AG Grid** | 5.95 × (2.50–6.95) **TanStack** |
| rAF intervals > 25ms (lower is better) | 0.00 % (±0.00) | 0.54 % (±0.73) | 0.00 % (±0.30) | 2.89 % (±0.71) | +2.89 (+1.70 to +3.47) **MUI X** | +2.35 (+1.16 to +2.93) **AG Grid** | +2.89 (+1.70 to +3.47) **TanStack** |
| Long animation frames: total blocking (lower is better) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Main thread: scripting (lower is better) | 616 ms (±22.8) | 861 ms (±17.5) | 367 ms (±9.60) | 767 ms (±20.3) | 1.25 × (1.15–1.30) **MUI X** | 0.89 × (0.87–0.94) **Infinite** | 2.09 × (1.98–2.19) **TanStack** |
| Main thread: layout (lower is better) | 65.2 ms (±2.05) | 102 ms (±8.65) | 83.7 ms (±1.90) | 95.8 ms (±5.74) | 1.47 × (1.41–1.65) **MUI X** | 0.94 × (0.79–1.06) ≈ | 1.14 × (1.11–1.28) **TanStack** |
| Main thread: style recalc (lower is better) | 92.5 ms (±2.03) | 391 ms (±8.20) | 49.5 ms (±4.38) | 252 ms (±7.23) | 2.72 × (2.67–2.90) **MUI X** | 0.64 × (0.62–0.69) **Infinite** | 5.09 × (4.55–5.67) **TanStack** |
| Main thread: all tasks (lower is better) | 1502 ms (±36.5) | 1806 ms (±41.5) | 941 ms (±21.6) | 1678 ms (±9.38) | 1.12 × (1.09–1.16) **MUI X** | 0.93 × (0.90–0.95) **Infinite** | 1.78 × (1.70–1.80) **TanStack** |

## scroll-horizontal - 1,000,000 rows

Wheel-scroll right/left over all columns, 4 sweeps at 4000px/s (Input.synthesizeScrollGesture - real input pipeline, same gesture for every grid). Frame outcomes come from Chrome's compositor (PipelineReporter): "partial" = frame shown without the main thread's update, "dropped" = no new frame. rAF frame intervals and Long Animation Frames come from the page.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Frames fully presented (higher is better) | 80.1 % (±3.96) | 90.9 % (±3.06) | 80.3 % (±5.68) | 88.8 % (±5.21) | 1.11 × (1.03–1.27) **Infinite** | 0.98 × (0.93–1.08) ≈ | 1.11 × (1.03–1.31) **Infinite** |
| Frames presented without main-thread update (lower is better) | 19.1 % (±3.44) | 8.26 % (±3.42) | 19.0 % (±5.43) | 11.2 % (±4.78) | 0.58 × (0.21–0.83) **Infinite** | 1.35 × (0.40–1.52) ≈ | 0.59 × (0.18–0.84) **Infinite** |
| Frames dropped (lower is better) | 0.71 % (±0.52) | 0.83 % (±0.37) | 0.70 % (±0.29) | 0.00 % (±0.57) | 0.00 × (0.00–1.80) ≈ | -0.83 (-0.83 to +0.45) ≈ | 0.00 × (0.00–1.81) ≈ |
| Main thread frame rate (rAF) (higher is better) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ |
| p95 rAF frame interval (lower is better) | 16.7 ms (±0.00) | 16.7 ms (±0.04) | 16.7 ms (±0.04) | 16.8 ms (±0.05) | 1.01 × (1.00–1.01) ≈ | 1.01 × (1.00–1.01) ≈ | 1.01 × (1.00–1.01) ≈ |
| Worst rAF frame interval (lower is better) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ |
| rAF intervals > 25ms (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Long animation frames: total blocking (lower is better) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Main thread: scripting (lower is better) | 354 ms (±21.0) | 252 ms (±7.94) | 154 ms (±3.72) | 165 ms (±3.22) | 0.47 × (0.42–0.48) **Infinite** | 0.66 × (0.62–0.68) **Infinite** | 1.07 × (1.03–1.11) **TanStack** |
| Main thread: layout (lower is better) | 45.0 ms (±2.50) | 65.7 ms (±4.21) | 47.6 ms (±1.38) | 11.6 ms (±0.95) | 0.26 × (0.23–0.30) **Infinite** | 0.18 × (0.16–0.20) **Infinite** | 0.24 × (0.23–0.28) **Infinite** |
| Main thread: style recalc (lower is better) | 23.3 ms (±0.80) | 41.4 ms (±1.07) | 13.4 ms (±0.39) | 47.7 ms (±1.13) | 2.05 × (1.95–2.16) **MUI X** | 1.15 × (1.10–1.19) **AG Grid** | 3.57 × (3.39–3.67) **TanStack** |
| Main thread: all tasks (lower is better) | 735 ms (±36.3) | 749 ms (±26.2) | 404 ms (±10.6) | 491 ms (±10.1) | 0.67 × (0.61–0.70) **Infinite** | 0.66 × (0.62–0.69) **Infinite** | 1.21 × (1.17–1.26) **TanStack** |

## correctness-vertical - 1,000,000 rows

Same kind of vertical wheel gesture, faster (20000px/s). After every painted frame, samples points across the body and checks the cell there is the one that should be there for the current scroll position: "blank" = no cell, "wrong" = a cell for another row/column (stale content, or position lagging behind the scroll). This is the main thread's view of the frame; it reads layout, so it is never combined with the timing passes.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Blank samples (lower is better) | 0.00 % (±0.00) | 1.88 % (±0.27) | 2.05 % (±0.65) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Wrong/stale samples (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 76.8 % (±1.83) | +76.8 (+73.4 to +78.3) **MUI X** | +76.8 (+73.4 to +78.3) **AG Grid** | +76.8 (+73.4 to +78.3) **TanStack** |
| Frames with any blank/wrong sample (lower is better) | 0.00 % (±0.00) | 9.38 % (±1.34) | 10.3 % (±3.24) | 82.5 % (±1.15) | +82.5 (+82.1 to +84.6) **MUI X** | 8.80 × (7.54–10.4) **AG Grid** | 8.04 × (4.95–9.31) **TanStack** |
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
| Captured frames with blank rows (lower is better) | 0.00 % (±0.00) | 42.5 % (±8.73) | 6.25 % (±1.69) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Blank body area (avg over frames) (lower is better) | 0.00 % (±0.00) | 18.1 % (±2.34) | 2.32 % (±0.45) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Worst frame: blank rows (lower is better) | 0.00 rows (±0.00) | 18.0 rows (±0.00) | 12.0 rows (±3.05) | 0.00 rows (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Captured frames (higher is better) | 64.0 (±1.14) | 42.0 (±2.28) | 64.0 (±0.84) | 69.0 (±1.82) | 1.08 × (1.03–1.11) **Infinite** | 1.64 × (1.52–1.77) **Infinite** | 1.08 × (1.03–1.10) **Infinite** |

## updates-low - 1,000,000 rows

Live updates, low frequency. The grid shows the rows in the order of the data. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 445 ms (±16.3) | 73.6 ms (±0.33) | 462 ms (±13.3) | 310 ms (±26.1) | 0.69 × (0.64–0.80) **Infinite** | 4.21 × (3.98–4.82) **AG Grid** | 0.67 × (0.63–0.77) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 627 ms (±25.5) | 90.4 ms (±1.00) | 717 ms (±3.04) | 428 ms (±23.6) | 0.68 × (0.62–0.74) **Infinite** | 4.73 × (4.27–4.95) **AG Grid** | 0.60 × (0.54–0.61) **Infinite** |
| Update to settled (median of updates) (lower is better) | 445 ms (±16.3) | 73.6 ms (±0.33) | 462 ms (±13.3) | 310 ms (±26.1) | 0.69 × (0.64–0.80) **Infinite** | 4.21 × (3.98–4.82) **AG Grid** | 0.67 × (0.63–0.77) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 3.01 ms (±2.63) | 2.96 ms (±0.08) | 4.41 ms (±0.29) | 2.68 ms (±0.13) | 0.89 × (0.30–0.92) **Infinite** | 0.90 × (0.81–0.92) **Infinite** | 0.61 × (0.55–0.69) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 1.93 ms (±0.06) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.29 ms (±0.05) | 0.15 × (0.11–0.17) **Infinite** | +0.29 (+0.22 to +0.33) **AG Grid** | +0.29 (+0.22 to +0.33) **TanStack** |
| Main thread: all tasks (all updates) (lower is better) | 2496 ms (±101) | 533 ms (±5.06) | 2605 ms (±42.9) | 1648 ms (±98.0) | 0.66 × (0.63–0.74) **Infinite** | 3.09 × (2.99–3.39) **AG Grid** | 0.63 × (0.60–0.69) **Infinite** |

## updates-low-sorted - 1,000,000 rows

Live updates, low frequency. The grid shows sorted by salary, highest first - the updates change the salaries, so rows move. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 2368 ms (±82.7) | 3793 ms (±82.4) | 5012 ms (±123) | 506 ms (±22.0) | 0.21 × (0.20–0.23) **Infinite** | 0.13 × (0.13–0.14) **Infinite** | 0.10 × (0.09–0.11) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 2851 ms (±103) | 3869 ms (±119) | 5420 ms (±136) | 663 ms (±20.7) | 0.23 × (0.21–0.24) **Infinite** | 0.17 × (0.16–0.18) **Infinite** | 0.12 × (0.12–0.13) **Infinite** |
| Update to settled (median of updates) (lower is better) | 2368 ms (±82.7) | 3793 ms (±82.4) | 5012 ms (±123) | 506 ms (±22.0) | 0.21 × (0.20–0.23) **Infinite** | 0.13 × (0.13–0.14) **Infinite** | 0.10 × (0.09–0.11) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 5.56 ms (±0.15) | 4.64 ms (±0.10) | 7.64 ms (±0.27) | 10.4 ms (±0.64) | 1.86 × (1.77–2.08) **MUI X** | 2.23 × (2.13–2.49) **AG Grid** | 1.36 × (1.28–1.52) **TanStack** |
| Main thread: style recalc (all updates) (lower is better) | 13.6 ms (±0.58) | 11.8 ms (±1.01) | 5.90 ms (±0.57) | 0.27 ms (±0.01) | 0.02 × (0.02–0.02) **Infinite** | 0.02 × (0.02–0.03) **Infinite** | 0.05 × (0.04–0.05) **Infinite** |
| Main thread: all tasks (all updates) (lower is better) | 12683 ms (±433) | 19021 ms (±516) | 25965 ms (±726) | 2649 ms (±72.2) | 0.21 × (0.20–0.22) **Infinite** | 0.14 × (0.13–0.14) **Infinite** | 0.10 × (0.10–0.11) **Infinite** |

## updates-low-filtered - 1,000,000 rows

Live updates, low frequency. The grid shows filtered to a salary of at least 115,000 (about half of the rows) - the updates change the salaries, so rows go in and out of the filter. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 658 ms (±10.6) | 266 ms (±2.13) | 1683 ms (±12.1) | 258 ms (±15.8) | 0.39 × (0.37–0.43) **Infinite** | 0.97 × (0.93–1.06) ≈ | 0.15 × (0.15–0.17) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 809 ms (±7.76) | 300 ms (±8.31) | 2106 ms (±54.6) | 355 ms (±7.64) | 0.44 × (0.43–0.45) **Infinite** | 1.18 × (1.12–1.21) **AG Grid** | 0.17 × (0.16–0.17) **Infinite** |
| Update to settled (median of updates) (lower is better) | 658 ms (±10.6) | 266 ms (±2.13) | 1683 ms (±12.1) | 260 ms (±16.3) | 0.40 × (0.37–0.43) **Infinite** | 0.98 × (0.93–1.07) ≈ | 0.15 × (0.15–0.17) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 4.15 ms (±0.06) | 4.48 ms (±0.17) | 4.18 ms (±0.31) | 4.41 ms (±0.27) | 1.06 × (1.01–1.16) **MUI X** | 0.99 × (0.92–1.10) ≈ | 1.06 × (0.98–1.22) ≈ |
| Main thread: style recalc (all updates) (lower is better) | 3.57 ms (±0.12) | 1.79 ms (±0.03) | 1.32 ms (±0.13) | 0.43 ms (±0.02) | 0.12 × (0.11–0.12) **Infinite** | 0.24 × (0.22–0.25) **Infinite** | 0.33 × (0.28–0.35) **Infinite** |
| Main thread: all tasks (all updates) (lower is better) | 3420 ms (±40.8) | 1471 ms (±12.7) | 8331 ms (±88.4) | 1387 ms (±64.3) | 0.41 × (0.39–0.43) **Infinite** | 0.94 × (0.91–1.01) ≈ | 0.17 × (0.16–0.18) **Infinite** |

## updates-low-grouped - 1,000,000 rows

Live updates, low frequency. The grid shows grouped by department (10 collapsed groups), with the sum of the salaries of each group - the updates change the salaries, so the sums change. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | Infinite median (sd) | Infinite vs TanStack |
|---|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 1755 ms (±43.0) | 951 ms (±26.2) | 0.54 × (0.52–0.57) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 2772 ms (±62.2) | 1142 ms (±41.1) | 0.41 × (0.40–0.44) **Infinite** |
| Update to settled (median of updates) (lower is better) | 1755 ms (±43.0) | 951 ms (±26.2) | 0.54 × (0.52–0.57) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 2.03 ms (±0.10) | 1.32 ms (±0.11) | 0.65 × (0.62–0.77) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 0.00 ms (±0.00) | 0.37 ms (±2.27) | +0.37 (+0.36 to +5.44) **TanStack** |
| Main thread: all tasks (all updates) (lower is better) | 10042 ms (±99.5) | 4970 ms (±201) | 0.49 × (0.48–0.54) **Infinite** |

## updates-high - 1,000,000 rows

Live updates, high frequency. The grid shows the rows in the order of the data. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 872 ms (±101) | 129 ms (±21.4) | 749 ms (±49.1) | 359 ms (±86.5) | 0.41 × (0.35–0.62) **Infinite** | 2.78 × (2.49–4.55) **AG Grid** | 0.48 × (0.43–0.72) **Infinite** |
| Update delay, p95 (lower is better) | 522 ms (±17.0) | 67.8 ms (±2.65) | 652 ms (±14.2) | 323 ms (±24.8) | 0.62 × (0.55–0.68) **Infinite** | 4.76 × (4.24–5.23) **AG Grid** | 0.49 × (0.44–0.54) **Infinite** |
| Frames committed per second (higher is better) | 3.09 fps (±0.06) | 14.3 fps (±0.22) | 1.91 fps (±0.08) | 5.54 fps (±0.47) | 1.79 × (1.55–1.94) **Infinite** | 0.39 × (0.33–0.42) **AG Grid** | 2.90 × (2.51–3.13) **Infinite** |
| Gap between frames, p95 (lower is better) | 669 ms (±29.5) | 90.1 ms (±17.2) | 765 ms (±12.6) | 378 ms (±20.0) | 0.57 × (0.53–0.62) **Infinite** | 4.20 × (3.04–4.71) **AG Grid** | 0.49 × (0.46–0.53) **Infinite** |
| Longest gap between frames (lower is better) | 765 ms (±67.9) | 155 ms (±3.57) | 796 ms (±18.9) | 462 ms (±50.3) | 0.60 × (0.53–0.72) **Infinite** | 2.97 × (2.59–3.49) **AG Grid** | 0.58 × (0.50–0.68) **Infinite** |
| Long tasks: total blocking time (lower is better) | 4234 ms (±102) | 1106 ms (±46.2) | 4252 ms (±49.2) | 3527 ms (±105) | 0.83 × (0.81–0.89) **Infinite** | 3.19 × (2.93–3.38) **AG Grid** | 0.83 × (0.82–0.88) **Infinite** |
| Main thread: layout (lower is better) | 2.83 ms (±0.11) | 35.0 ms (±1.62) | 6.72 ms (±0.16) | 6.34 ms (±0.35) | 2.24 × (2.00–2.36) **MUI X** | 0.18 × (0.16–0.19) **Infinite** | 0.94 × (0.84–0.99) **Infinite** |
| Main thread: style recalc (lower is better) | 1.89 ms (±0.02) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.29 ms (±0.01) | 0.15 × (0.15–0.16) **Infinite** | +0.29 (+0.27 to +0.29) **AG Grid** | +0.29 (+0.27 to +0.29) **TanStack** |
| Main thread: all tasks (lower is better) | 4853 ms (±101) | 4107 ms (±21.3) | 4744 ms (±53.5) | 4340 ms (±88.8) | 0.89 × (0.87–0.93) **Infinite** | 1.06 × (1.05–1.10) **AG Grid** | 0.91 × (0.90–0.95) **Infinite** |

## updates-high-sorted - 1,000,000 rows

Live updates, high frequency. The grid shows sorted by salary, highest first - the updates change the salaries, so rows move. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 3241 ms (±204) | 7681 ms (±177) | 5905 ms (±375) | 795 ms (±107) | 0.25 × (0.20–0.28) **Infinite** | 0.10 × (0.08–0.12) **Infinite** | 0.13 × (0.10–0.15) **Infinite** |
| Update delay, p95 (lower is better) | 2363 ms (±96.7) | 3760 ms (±135) | 5040 ms (±253) | 553 ms (±11.6) | 0.23 × (0.22–0.25) **Infinite** | 0.15 × (0.14–0.15) **Infinite** | 0.11 × (0.10–0.12) **Infinite** |
| Frames committed per second (higher is better) | 0.55 fps (±0.02) | 0.26 fps (±0.00) | 0.21 fps (±0.04) | 3.10 fps (±0.23) | 5.59 × (4.84–5.81) **Infinite** | 12.0 × (10.4–12.5) **Infinite** | 14.9 × (10.4–16.3) **Infinite** |
| Gap between frames, p95 (lower is better) | 2579 ms (±88.7) | 7322 ms (±161) | 5212 ms (±245) | 657 ms (±19.6) | 0.25 × (0.24–0.27) **Infinite** | 0.09 × (0.09–0.09) **Infinite** | 0.13 × (0.12–0.13) **Infinite** |
| Longest gap between frames (lower is better) | 2581 ms (±95.5) | 7697 ms (±179) | 5261 ms (±253) | 693 ms (±35.3) | 0.27 × (0.26–0.29) **Infinite** | 0.09 × (0.09–0.10) **Infinite** | 0.13 × (0.12–0.14) **Infinite** |
| Long tasks: total blocking time (lower is better) | 6952 ms (±203) | 11453 ms (±182) | 9770 ms (±374) | 4237 ms (±107) | 0.61 × (0.58–0.64) **Infinite** | 0.37 × (0.35–0.38) **Infinite** | 0.43 × (0.41–0.45) **Infinite** |
| Main thread: layout (lower is better) | 3.25 ms (±0.11) | 3.19 ms (±0.13) | 4.12 ms (±1.27) | 15.9 ms (±0.21) | 4.88 × (4.77–5.23) **MUI X** | 4.97 × (4.77–5.30) **AG Grid** | 3.85 × (2.37–4.39) **TanStack** |
| Main thread: style recalc (lower is better) | 5.98 ms (±0.42) | 7.89 ms (±0.72) | 3.18 ms (±0.76) | 0.30 ms (±0.04) | 0.05 × (0.05–0.06) **Infinite** | 0.04 × (0.03–0.05) **Infinite** | 0.10 × (0.07–0.12) **Infinite** |
| Main thread: all tasks (lower is better) | 7222 ms (±204) | 11662 ms (±177) | 9887 ms (±375) | 4776 ms (±107) | 0.66 × (0.64–0.70) **Infinite** | 0.41 × (0.39–0.42) **Infinite** | 0.48 × (0.45–0.50) **Infinite** |

## updates-high-filtered - 1,000,000 rows

Live updates, high frequency. The grid shows filtered to a salary of at least 115,000 (about half of the rows) - the updates change the salaries, so rows go in and out of the filter. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 810 ms (±35.2) | 372 ms (±38.5) | 2279 ms (±55.5) | 409 ms (±119) | 0.51 × (0.30–0.71) **Infinite** | 1.10 × (0.65–1.55) ≈ | 0.18 × (0.11–0.25) **Infinite** |
| Update delay, p95 (lower is better) | 664 ms (±3.92) | 257 ms (±4.97) | 1822 ms (±10.4) | 281 ms (±15.2) | 0.42 × (0.40–0.46) **Infinite** | 1.09 × (1.04–1.20) **AG Grid** | 0.15 × (0.15–0.17) **Infinite** |
| Frames committed per second (higher is better) | 2.09 fps (±0.02) | 3.68 fps (±0.03) | 0.64 fps (±0.01) | 6.38 fps (±0.47) | 3.06 × (2.63–3.18) **Infinite** | 1.73 × (1.49–1.81) **Infinite** | 9.98 × (8.58–10.4) **Infinite** |
| Gap between frames, p95 (lower is better) | 734 ms (±6.02) | 372 ms (±6.95) | 1977 ms (±7.63) | 339 ms (±8.43) | 0.46 × (0.45–0.48) **Infinite** | 0.91 × (0.87–0.95) **Infinite** | 0.17 × (0.17–0.18) **Infinite** |
| Longest gap between frames (lower is better) | 739 ms (±7.42) | 666 ms (±8.79) | 2029 ms (±6.98) | 413 ms (±27.8) | 0.56 × (0.53–0.63) **Infinite** | 0.62 × (0.59–0.70) **Infinite** | 0.20 × (0.19–0.23) **Infinite** |
| Long tasks: total blocking time (lower is better) | 4294 ms (±36.9) | 3529 ms (±39.0) | 6043 ms (±55.2) | 3467 ms (±105) | 0.81 × (0.79–0.85) **Infinite** | 0.98 × (0.96–1.04) ≈ | 0.57 × (0.56–0.60) **Infinite** |
| Main thread: layout (lower is better) | 5.06 ms (±0.21) | 10.6 ms (±0.21) | 3.10 ms (±0.20) | 10.4 ms (±0.61) | 2.05 × (1.84–2.23) **MUI X** | 0.97 × (0.87–1.02) ≈ | 3.34 × (2.82–3.56) **TanStack** |
| Main thread: style recalc (lower is better) | 4.11 ms (±0.18) | 2.77 ms (±0.12) | 1.11 ms (±0.02) | 0.81 ms (±0.03) | 0.20 × (0.19–0.21) **Infinite** | 0.29 × (0.28–0.31) **Infinite** | 0.73 × (0.70–0.77) **Infinite** |
| Main thread: all tasks (lower is better) | 5075 ms (±33.8) | 4352 ms (±38.5) | 6260 ms (±55.5) | 4392 ms (±118) | 0.87 × (0.83–0.90) **Infinite** | 1.01 × (0.97–1.05) ≈ | 0.70 × (0.68–0.73) **Infinite** |

## updates-high-grouped - 1,000,000 rows

Live updates, high frequency. The grid shows grouped by department (10 collapsed groups), with the sum of the salaries of each group - the updates change the salaries, so the sums change. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | Infinite median (sd) | Infinite vs TanStack |
|---|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 3461 ms (±75.3) | 1190 ms (±464) | 0.34 × (0.32–0.64) **Infinite** |
| Update delay, p95 (lower is better) | 1926 ms (±63.0) | 981 ms (±25.9) | 0.51 × (0.48–0.54) **Infinite** |
| Frames committed per second (higher is better) | 0.54 fps (±0.01) | 1.38 fps (±0.18) | 2.56 × (2.49–3.26) **Infinite** |
| Gap between frames, p95 (lower is better) | 2096 ms (±50.7) | 1126 ms (±49.4) | 0.54 × (0.52–0.59) **Infinite** |
| Longest gap between frames (lower is better) | 2147 ms (±63.2) | 1188 ms (±66.0) | 0.55 × (0.54–0.62) **Infinite** |
| Long tasks: total blocking time (lower is better) | 7231 ms (±75.3) | 4884 ms (±437) | 0.68 × (0.66–0.81) **Infinite** |
| Main thread: layout (lower is better) | 1.63 ms (±0.06) | 1.51 ms (±0.13) | 0.93 × (0.76–1.00) ≈ |
| Main thread: style recalc (lower is better) | 0.00 ms (±0.00) | 0.24 ms (±0.02) | +0.24 (+0.22 to +0.27) **TanStack** |
| Main thread: all tasks (lower is better) | 7489 ms (±436) | 5184 ms (±461) | 0.69 × (0.62–0.83) **Infinite** |
