# MUI X Data Grid vs AG Grid vs TanStack Table vs Infinite Table — benchmark report

- Run: `ci` · 2026-12-03T07:51:14.550Z
- MUI X Data Grid 9.18.0 · AG Grid 36.3.0 · TanStack Table 9.3.1 · Infinite Table 11.1.0
- 1,000,000 rows (data checksum `1000000:19e5eebe`) × 20 columns, identical data for every grid
- Chrome 136.0.7103.25 · headless · CPU throttling 1× · viewport 1400×1000
- 5 measured runs per grid per scenario (+1 warmup, discarded), interleaved, fresh browser context per run
- Linux 7.0.0-1018-aws x64 · Intel(R) Xeon(R) 6975P-C × 4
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

Mount the grid with all the rows (data already in memory). "Visible" = from setState to the end of the first frame committed with the whole viewport (first/last visible row and column) showing the right content. "Settled" = until the first frame committed after the grid's last DOM mutation. Memory is the JS heap retained by the grid after GC (heap after mount - heap before mount).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Time to first rows painted (lower is better) | 614 ms (±18.9) | 712 ms (±13.5) | 582 ms (±12.6) | 433 ms (±7.82) | 0.71 × (0.68–0.74) **Infinite** | 0.61 × (0.59–0.63) **Infinite** | 0.74 × (0.71–0.77) **Infinite** |
| Time until settled (lower is better) | 614 ms (±18.9) | 814 ms (±13.6) | 582 ms (±12.6) | 433 ms (±7.82) | 0.71 × (0.68–0.74) **Infinite** | 0.53 × (0.52–0.55) **Infinite** | 0.74 × (0.71–0.77) **Infinite** |
| Main thread: scripting (lower is better) | 601 ms (±18.6) | 689 ms (±13.3) | 574 ms (±12.4) | 410 ms (±6.68) | 0.68 × (0.65–0.71) **Infinite** | 0.59 × (0.58–0.61) **Infinite** | 0.71 × (0.68–0.74) **Infinite** |
| Main thread: layout (lower is better) | 4.38 ms (±0.17) | 7.30 ms (±0.95) | 3.95 ms (±0.16) | 4.53 ms (±0.22) | 1.04 × (1.01–1.14) **MUI X** | 0.62 × (0.50–0.68) **Infinite** | 1.15 × (1.11–1.26) **TanStack** |
| Main thread: style recalc (lower is better) | 4.11 ms (±0.07) | 9.95 ms (±0.24) | 1.34 ms (±0.19) | 8.51 ms (±0.87) | 2.07 × (2.00–2.54) **MUI X** | 0.85 × (0.82–1.05) ≈ | 6.33 × (4.87–7.79) **TanStack** |
| Main thread: all tasks (lower is better) | 618 ms (±19.1) | 717 ms (±25.4) | 585 ms (±12.6) | 473 ms (±10.2) | 0.77 × (0.73–0.80) **Infinite** | 0.66 × (0.62–0.67) **Infinite** | 0.81 × (0.77–0.82) **Infinite** |
| JS heap retained by grid (lower is better) | 150 MB (±0.00) | 213 MB (±0.02) | 287 MB (±0.00) | 90.6 MB (±0.00) | 0.60 × (0.60–0.60) **Infinite** | 0.42 × (0.42–0.42) **Infinite** | 0.32 × (0.32–0.32) **Infinite** |
| DOM elements in grid (lower is better) | 529 (±0.00) | 637 (±0.00) | 352 (±0.00) | 609 (±0.00) | 1.15 × (1.15–1.15) **MUI X** | 0.96 × (0.96–0.96) **Infinite** | 1.73 × (1.73–1.73) **TanStack** |

## sort-string - 1,000,000 rows

Click the "code" column header (string column, unique-ish values) - first click sorts ascending (cold), second click descending. Measured from pointerdown to the end of the first frame committed with all visible rows sorted (and each row consistent: its cells belong to the same data row).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Ascending: click to sorted rows painted (lower is better) | 3147 ms (±156) | 2965 ms (±147) | 3792 ms (±193) | 1301 ms (±64.3) | 0.41 × (0.37–0.44) **Infinite** | 0.44 × (0.41–0.48) **Infinite** | 0.34 × (0.31–0.37) **Infinite** |
| Ascending: click to settled (lower is better) | 3147 ms (±156) | 2965 ms (±147) | 3792 ms (±193) | 1313 ms (±63.8) | 0.42 × (0.37–0.44) **Infinite** | 0.44 × (0.41–0.49) **Infinite** | 0.35 × (0.32–0.37) **Infinite** |
| Descending: click to sorted rows painted (lower is better) | 3351 ms (±207) | 2962 ms (±166) | 3814 ms (±153) | 1305 ms (±41.3) | 0.39 × (0.34–0.41) **Infinite** | 0.44 × (0.42–0.51) **Infinite** | 0.34 × (0.33–0.38) **Infinite** |
| Descending: click to settled (lower is better) | 3351 ms (±207) | 2962 ms (±166) | 3814 ms (±153) | 1305 ms (±41.3) | 0.39 × (0.34–0.41) **Infinite** | 0.44 × (0.42–0.51) **Infinite** | 0.34 × (0.33–0.38) **Infinite** |
| Ascending: main thread scripting (lower is better) | 3136 ms (±157) | 2950 ms (±149) | 3785 ms (±194) | 1284 ms (±64.9) | 0.41 × (0.36–0.44) **Infinite** | 0.44 × (0.41–0.48) **Infinite** | 0.34 × (0.31–0.36) **Infinite** |
| Descending: main thread scripting (lower is better) | 3343 ms (±207) | 2949 ms (±166) | 3808 ms (±154) | 1290 ms (±42.0) | 0.39 × (0.34–0.41) **Infinite** | 0.44 × (0.42–0.50) **Infinite** | 0.34 × (0.33–0.38) **Infinite** |

## sort-number - 1,000,000 rows

Click the "salary" column header (number column, unique-ish values) - first click sorts ascending (cold), second click descending. Measured from pointerdown to the end of the first frame committed with all visible rows sorted (and each row consistent: its cells belong to the same data row).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Ascending: click to sorted rows painted (lower is better) | 1867 ms (±88.7) | 2880 ms (±96.4) | 3218 ms (±230) | 516 ms (±9.43) | 0.28 × (0.25–0.29) **Infinite** | 0.18 × (0.17–0.18) **Infinite** | 0.16 × (0.14–0.17) **Infinite** |
| Ascending: click to settled (lower is better) | 1867 ms (±88.7) | 2880 ms (±96.4) | 3218 ms (±230) | 529 ms (±9.04) | 0.28 × (0.26–0.29) **Infinite** | 0.18 × (0.17–0.19) **Infinite** | 0.16 × (0.14–0.17) **Infinite** |
| Descending: click to sorted rows painted (lower is better) | 2486 ms (±103) | 2989 ms (±44.7) | 3191 ms (±186) | 482 ms (±34.6) | 0.19 × (0.18–0.22) **Infinite** | 0.16 × (0.16–0.19) **Infinite** | 0.15 × (0.14–0.17) **Infinite** |
| Descending: click to settled (lower is better) | 2486 ms (±103) | 2989 ms (±44.7) | 3191 ms (±186) | 482 ms (±34.6) | 0.19 × (0.18–0.22) **Infinite** | 0.16 × (0.16–0.19) **Infinite** | 0.15 × (0.14–0.17) **Infinite** |
| Ascending: main thread scripting (lower is better) | 1856 ms (±88.6) | 2863 ms (±96.4) | 3210 ms (±230) | 499 ms (±9.67) | 0.27 × (0.25–0.28) **Infinite** | 0.17 × (0.16–0.18) **Infinite** | 0.16 × (0.14–0.16) **Infinite** |
| Descending: main thread scripting (lower is better) | 2477 ms (±103) | 2976 ms (±42.5) | 3184 ms (±186) | 467 ms (±34.6) | 0.19 × (0.18–0.22) **Infinite** | 0.16 × (0.15–0.18) **Infinite** | 0.15 × (0.13–0.17) **Infinite** |

## scroll-jump - 1,000,000 rows

Programmatic jumps to 10 far-away scroll positions (like dragging the scrollbar thumb). Measured from setting scrollTop to the end of the first frame committed with the first and last visible rows showing the right content, at the right position.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Jump to rows painted (median of jumps) (lower is better) | 21.3 ms (±0.41) | 30.0 ms (±0.34) | 10.5 ms (±0.30) | 29.1 ms (±0.78) | 1.36 × (1.34–1.44) **MUI X** | 0.97 × (0.95–1.02) ≈ | 2.77 × (2.62–2.90) **TanStack** |
| Jump to rows painted (worst jump) (lower is better) | 42.7 ms (±1.91) | 65.5 ms (±3.21) | 28.7 ms (±1.04) | 45.0 ms (±1.63) | 1.05 × (0.96–1.11) ≈ | 0.69 × (0.64–0.75) **Infinite** | 1.56 × (1.46–1.65) **TanStack** |
| Jump to settled (median of jumps) (lower is better) | 21.3 ms (±0.41) | 30.0 ms (±0.34) | 10.5 ms (±0.30) | 29.1 ms (±0.78) | 1.36 × (1.34–1.44) **MUI X** | 0.97 × (0.95–1.02) ≈ | 2.77 × (2.62–2.90) **TanStack** |
| Main thread scripting (all jumps) (lower is better) | 147 ms (±2.83) | 206 ms (±5.48) | 71.4 ms (±0.75) | 181 ms (±4.12) | 1.23 × (1.21–1.31) **MUI X** | 0.88 × (0.86–0.92) **Infinite** | 2.54 × (2.49–2.65) **TanStack** |

## scroll-vertical - 1,000,000 rows

Wheel-scroll down 24000px at 8000px/s (Input.synthesizeScrollGesture - real input pipeline, same gesture for every grid). Frame outcomes come from Chrome's compositor (PipelineReporter): "partial" = frame shown without the main thread's update, "dropped" = no new frame. rAF frame intervals and Long Animation Frames come from the page.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Frames fully presented (higher is better) | 50.3 % (±0.00) | 50.3 % (±1.80) | 69.3 % (±17.9) | 62.1 % (±1.05) | 1.24 × (1.21–1.26) **Infinite** | 1.24 × (1.14–1.26) **Infinite** | 0.90 × (0.62–1.24) ≈ |
| Frames presented without main-thread update (lower is better) | 49.5 % (±0.00) | 49.4 % (±1.95) | 30.3 % (±17.7) | 37.9 % (±1.05) | 0.77 × (0.74–0.79) **Infinite** | 0.77 × (0.74–0.84) **Infinite** | +7.55 (-11.6 to +37.9) ≈ |
| Frames dropped (lower is better) | 0.27 % (±0.00) | 0.28 % (±0.15) | 0.38 % (±0.16) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | -0.38 (-0.38 to 0.00) ≈ |
| Main thread frame rate (rAF) (higher is better) | 60.0 fps (±0.00) | 60.0 fps (±0.18) | 60.0 fps (±0.00) | 57.1 fps (±0.76) | 0.95 × (0.95–0.98) **MUI X** | 0.95 × (0.95–0.98) **AG Grid** | 0.95 × (0.95–0.98) **TanStack** |
| p95 rAF frame interval (lower is better) | 16.7 ms (±0.04) | 16.7 ms (±0.04) | 16.7 ms (±0.04) | 16.7 ms (±0.04) | 1.00 × (1.00–1.01) ≈ | 1.00 × (1.00–1.01) ≈ | 1.00 × (1.00–1.01) ≈ |
| Worst rAF frame interval (lower is better) | 16.8 ms (±0.00) | 16.8 ms (±9.04) | 16.8 ms (±0.00) | 100 ms (±22.4) | 5.95 × (2.97–5.96) **MUI X** | 5.95 × (2.97–5.96) **AG Grid** | 5.95 × (2.97–5.96) **TanStack** |
| rAF intervals > 25ms (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.30) | 0.00 % (±0.00) | 1.70 % (±0.02) | +1.70 (+1.65 to +1.70) **MUI X** | +1.70 (+1.15 to +1.70) **AG Grid** | +1.70 (+1.65 to +1.70) **TanStack** |
| Long animation frames: total blocking (lower is better) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Main thread: scripting (lower is better) | 434 ms (±36.2) | 629 ms (±13.2) | 284 ms (±21.5) | 631 ms (±13.9) | 1.46 × (1.26–1.51) **MUI X** | 1.00 × (0.97–1.05) ≈ | 2.23 × (1.99–2.44) **TanStack** |
| Main thread: layout (lower is better) | 49.3 ms (±1.87) | 86.8 ms (±3.52) | 67.5 ms (±2.83) | 79.3 ms (±3.92) | 1.61 × (1.46–1.70) **MUI X** | 0.91 × (0.85–0.99) **Infinite** | 1.17 × (1.08–1.28) **TanStack** |
| Main thread: style recalc (lower is better) | 75.1 ms (±4.12) | 362 ms (±5.44) | 32.1 ms (±1.32) | 198 ms (±9.46) | 2.64 × (2.38–2.91) **MUI X** | 0.55 × (0.53–0.60) **Infinite** | 6.17 × (5.68–6.73) **TanStack** |
| Main thread: all tasks (lower is better) | 1150 ms (±48.7) | 1601 ms (±35.4) | 798 ms (±28.3) | 1395 ms (±42.7) | 1.21 × (1.11–1.26) **MUI X** | 0.87 × (0.84–0.92) **Infinite** | 1.75 × (1.64–1.84) **TanStack** |

## scroll-horizontal - 1,000,000 rows

Wheel-scroll right/left over all columns, 4 sweeps at 4000px/s (Input.synthesizeScrollGesture - real input pipeline, same gesture for every grid). Frame outcomes come from Chrome's compositor (PipelineReporter): "partial" = frame shown without the main thread's update, "dropped" = no new frame. rAF frame intervals and Long Animation Frames come from the page.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Frames fully presented (higher is better) | 65.5 % (±1.11) | 100 % (±3.70) | 80.3 % (±0.00) | 88.8 % (±3.90) | 1.36 × (1.26–1.43) **Infinite** | 0.89 × (0.84–0.97) **AG Grid** | 1.11 × (1.05–1.16) **Infinite** |
| Frames presented without main-thread update (lower is better) | 32.8 % (±0.98) | 0.00 % (±3.33) | 19.0 % (±0.00) | 11.2 % (±3.90) | 0.34 × (0.20–0.49) **Infinite** | +11.2 (+3.75 to +16.1) **AG Grid** | 0.59 × (0.34–0.85) **Infinite** |
| Frames dropped (lower is better) | 1.68 % (±0.24) | 0.00 % (±0.37) | 0.70 % (±0.00) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 (-0.83 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** |
| Main thread frame rate (rAF) (higher is better) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ |
| p95 rAF frame interval (lower is better) | 16.7 ms (±0.04) | 16.7 ms (±0.05) | 16.7 ms (±0.05) | 16.8 ms (±0.04) | 1.01 × (1.00–1.01) ≈ | 1.01 × (1.00–1.01) ≈ | 1.01 × (1.00–1.01) ≈ |
| Worst rAF frame interval (lower is better) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ |
| rAF intervals > 25ms (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Long animation frames: total blocking (lower is better) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Main thread: scripting (lower is better) | 401 ms (±51.6) | 237 ms (±14.9) | 163 ms (±15.8) | 169 ms (±15.5) | 0.42 × (0.38–0.57) **Infinite** | 0.71 × (0.64–0.83) **Infinite** | 1.04 × (0.93–1.28) ≈ |
| Main thread: layout (lower is better) | 47.6 ms (±4.70) | 64.3 ms (±5.97) | 51.1 ms (±3.46) | 13.0 ms (±1.70) | 0.27 × (0.22–0.34) **Infinite** | 0.20 × (0.16–0.24) **Infinite** | 0.25 × (0.21–0.30) **Infinite** |
| Main thread: style recalc (lower is better) | 25.2 ms (±1.95) | 40.8 ms (±1.27) | 14.9 ms (±1.63) | 50.9 ms (±7.48) | 2.02 × (1.66–2.43) **MUI X** | 1.25 × (1.02–1.50) **AG Grid** | 3.42 × (2.81–4.27) **TanStack** |
| Main thread: all tasks (lower is better) | 819 ms (±77.4) | 566 ms (±44.2) | 456 ms (±49.8) | 526 ms (±50.0) | 0.64 × (0.55–0.79) **Infinite** | 0.93 × (0.80–1.04) ≈ | 1.15 × (1.00–1.45) ≈ |

## correctness-vertical - 1,000,000 rows

Same kind of vertical wheel gesture, faster (20000px/s). After every painted frame, samples points across the body and checks the cell there is the one that should be there for the current scroll position: "blank" = no cell, "wrong" = a cell for another row/column (stale content, or position lagging behind the scroll). This is the main thread's view of the frame; it reads layout, so it is never combined with the timing passes.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Blank samples (lower is better) | 0.00 % (±0.00) | 2.32 % (±0.67) | 2.28 % (±0.53) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Wrong/stale samples (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 53.0 % (±3.42) | +53.0 (+51.6 to +60.1) **MUI X** | +53.0 (+51.6 to +60.1) **AG Grid** | +53.0 (+51.6 to +60.1) **TanStack** |
| Frames with any blank/wrong sample (lower is better) | 0.00 % (±0.00) | 11.6 % (±3.37) | 11.4 % (±2.66) | 88.5 % (±0.97) | +88.5 (+86.5 to +88.9) **MUI X** | 7.64 × (5.24–10.3) **AG Grid** | 7.77 × (5.83–9.99) **TanStack** |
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
| Captured frames with blank rows (lower is better) | 0.00 % (±0.00) | 25.9 % (±4.75) | 2.82 % (±3.47) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | -2.82 (-7.69 to 0.00) ≈ |
| Blank body area (avg over frames) (lower is better) | 0.00 % (±0.00) | 10.6 % (±2.07) | 0.84 % (±1.20) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | -0.84 (-2.70 to 0.00) ≈ |
| Worst frame: blank rows (lower is better) | 0.00 rows (±0.00) | 18.0 rows (±0.00) | 10.0 rows (±4.60) | 0.00 rows (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | -10.0 (-10.0 to 0.00) ≈ |
| Captured frames (higher is better) | 67.0 (±1.79) | 53.0 (±2.07) | 68.0 (±3.36) | 72.0 (±1.64) | 1.07 × (1.01–1.11) **Infinite** | 1.36 × (1.30–1.47) **Infinite** | 1.06 × (0.99–1.14) ≈ |

## updates-low - 1,000,000 rows

Live updates, low frequency. The grid shows the rows in the order of the data. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 499 ms (±15.2) | 134 ms (±2.14) | 462 ms (±12.9) | 322 ms (±3.36) | 0.65 × (0.62–0.67) **Infinite** | 2.40 × (2.34–2.46) **AG Grid** | 0.70 × (0.68–0.73) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 622 ms (±64.6) | 149 ms (±3.97) | 666 ms (±21.2) | 393 ms (±18.3) | 0.63 × (0.52–0.69) **Infinite** | 2.63 × (2.58–2.91) **AG Grid** | 0.59 × (0.57–0.65) **Infinite** |
| Update to settled (median of updates) (lower is better) | 499 ms (±15.2) | 134 ms (±2.14) | 462 ms (±12.9) | 322 ms (±3.36) | 0.65 × (0.62–0.67) **Infinite** | 2.40 × (2.34–2.46) **AG Grid** | 0.70 × (0.68–0.73) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 3.07 ms (±0.27) | 2.90 ms (±0.23) | 3.96 ms (±0.29) | 2.44 ms (±3.17) | 0.80 × (0.71–3.07) ≈ | 0.84 × (0.71–3.24) ≈ | 0.62 × (0.54–2.38) ≈ |
| Main thread: style recalc (all updates) (lower is better) | 1.90 ms (±0.10) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.38 ms (±0.01) | 0.20 × (0.18–0.21) **Infinite** | +0.38 (+0.36 to +0.39) **AG Grid** | +0.38 (+0.36 to +0.39) **TanStack** |
| Main thread: all tasks (all updates) (lower is better) | 2808 ms (±53.7) | 814 ms (±11.3) | 2510 ms (±66.4) | 1681 ms (±53.7) | 0.60 × (0.58–0.64) **Infinite** | 2.07 × (2.01–2.20) **AG Grid** | 0.67 × (0.64–0.71) **Infinite** |

## updates-low-sorted - 1,000,000 rows

Live updates, low frequency. The grid shows sorted by salary, highest first - the updates change the salaries, so rows move. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 1986 ms (±84.9) | 3484 ms (±85.1) | 3565 ms (±97.8) | 484 ms (±12.0) | 0.24 × (0.23–0.25) **Infinite** | 0.14 × (0.13–0.15) **Infinite** | 0.14 × (0.13–0.14) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 2387 ms (±112) | 3585 ms (±378) | 3920 ms (±138) | 617 ms (±32.1) | 0.26 × (0.23–0.27) **Infinite** | 0.17 × (0.14–0.18) **Infinite** | 0.16 × (0.14–0.17) **Infinite** |
| Update to settled (median of updates) (lower is better) | 1986 ms (±84.9) | 3484 ms (±85.1) | 3565 ms (±97.8) | 484 ms (±12.0) | 0.24 × (0.23–0.25) **Infinite** | 0.14 × (0.13–0.15) **Infinite** | 0.14 × (0.13–0.14) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 5.30 ms (±0.28) | 4.29 ms (±0.21) | 7.14 ms (±0.31) | 9.39 ms (±0.24) | 1.77 × (1.61–1.84) **MUI X** | 2.19 × (2.04–2.32) **AG Grid** | 1.31 × (1.24–1.39) **TanStack** |
| Main thread: style recalc (all updates) (lower is better) | 12.1 ms (±0.77) | 12.3 ms (±0.69) | 5.11 ms (±0.37) | 0.34 ms (±0.01) | 0.03 × (0.03–0.03) **Infinite** | 0.03 × (0.03–0.03) **Infinite** | 0.07 × (0.06–0.07) **Infinite** |
| Main thread: all tasks (all updates) (lower is better) | 10377 ms (±313) | 17708 ms (±674) | 18449 ms (±454) | 2559 ms (±74.6) | 0.25 × (0.23–0.25) **Infinite** | 0.14 × (0.14–0.15) **Infinite** | 0.14 × (0.13–0.14) **Infinite** |

## updates-low-filtered - 1,000,000 rows

Live updates, low frequency. The grid shows filtered to a salary of at least 115,000 (about half of the rows) - the updates change the salaries, so rows go in and out of the filter. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 659 ms (±11.4) | 257 ms (±5.47) | 1458 ms (±21.5) | 260 ms (±4.44) | 0.39 × (0.39–0.41) **Infinite** | 1.01 × (0.99–1.04) ≈ | 0.18 × (0.17–0.18) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 791 ms (±9.79) | 289 ms (±4.44) | 1762 ms (±14.2) | 330 ms (±4.05) | 0.42 × (0.41–0.43) **Infinite** | 1.14 × (1.13–1.18) **AG Grid** | 0.19 × (0.19–0.19) **Infinite** |
| Update to settled (median of updates) (lower is better) | 659 ms (±11.4) | 257 ms (±5.47) | 1458 ms (±21.5) | 262 ms (±5.59) | 0.40 × (0.39–0.41) **Infinite** | 1.02 × (0.99–1.05) ≈ | 0.18 × (0.18–0.19) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 3.78 ms (±0.13) | 4.21 ms (±0.12) | 4.04 ms (±0.27) | 4.01 ms (±0.28) | 1.06 × (0.99–1.20) ≈ | 0.95 × (0.91–1.08) ≈ | 0.99 × (0.89–1.12) ≈ |
| Main thread: style recalc (all updates) (lower is better) | 3.07 ms (±0.12) | 1.95 ms (±0.12) | 1.26 ms (±0.09) | 0.49 ms (±0.04) | 0.16 × (0.15–0.19) **Infinite** | 0.25 × (0.24–0.29) **Infinite** | 0.39 × (0.35–0.45) **Infinite** |
| Main thread: all tasks (all updates) (lower is better) | 3389 ms (±46.4) | 1402 ms (±18.0) | 7099 ms (±13.5) | 1380 ms (±23.0) | 0.41 × (0.40–0.42) **Infinite** | 0.98 × (0.98–1.02) ≈ | 0.19 × (0.19–0.20) **Infinite** |

## updates-low-grouped - 1,000,000 rows

Live updates, low frequency. The grid shows grouped by department (10 collapsed groups), with the sum of the salaries of each group - the updates change the salaries, so the sums change. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | Infinite median (sd) | Infinite vs TanStack |
|---|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 1692 ms (±113) | 805 ms (±31.4) | 0.48 × (0.42–0.50) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 2535 ms (±173) | 947 ms (±49.8) | 0.37 × (0.35–0.43) **Infinite** |
| Update to settled (median of updates) (lower is better) | 1692 ms (±113) | 805 ms (±31.4) | 0.48 × (0.42–0.50) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 2.04 ms (±0.22) | 1.50 ms (±0.11) | 0.73 × (0.61–0.80) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 0.00 ms (±0.00) | 0.46 ms (±0.03) | +0.46 (+0.44 to +0.52) **TanStack** |
| Main thread: all tasks (all updates) (lower is better) | 9261 ms (±583) | 4195 ms (±111) | 0.45 × (0.41–0.48) **Infinite** |

## updates-high - 1,000,000 rows

Live updates, high frequency. The grid shows the rows in the order of the data. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 849 ms (±243) | 231 ms (±24.3) | 587 ms (±85.9) | 507 ms (±59.5) | 0.60 × (0.37–0.68) **Infinite** | 2.20 × (1.77–2.66) **AG Grid** | 0.86 × (0.65–0.98) **Infinite** |
| Update delay, p95 (lower is better) | 610 ms (±58.0) | 129 ms (±8.15) | 612 ms (±12.6) | 318 ms (±35.5) | 0.52 × (0.45–0.65) **Infinite** | 2.46 × (2.27–3.14) **AG Grid** | 0.52 × (0.50–0.65) **Infinite** |
| Frames committed per second (higher is better) | 2.65 fps (±0.13) | 7.36 fps (±0.51) | 1.97 fps (±0.04) | 5.10 fps (±0.61) | 1.93 × (1.46–2.14) **Infinite** | 0.69 × (0.51–0.77) **AG Grid** | 2.59 × (1.97–2.77) **Infinite** |
| Gap between frames, p95 (lower is better) | 709 ms (±50.7) | 168 ms (±15.8) | 734 ms (±11.8) | 376 ms (±46.1) | 0.53 × (0.47–0.67) **Infinite** | 2.23 × (1.99–2.93) **AG Grid** | 0.51 × (0.50–0.65) **Infinite** |
| Longest gap between frames (lower is better) | 743 ms (±48.7) | 258 ms (±19.0) | 783 ms (±20.6) | 480 ms (±35.2) | 0.65 × (0.56–0.69) **Infinite** | 1.86 × (1.58–1.98) **AG Grid** | 0.61 × (0.53–0.65) **Infinite** |
| Long tasks: total blocking time (lower is better) | 4268 ms (±227) | 2486 ms (±110) | 4091 ms (±85.5) | 3773 ms (±34.4) | 0.88 × (0.80–0.91) **Infinite** | 1.52 × (1.45–1.64) **AG Grid** | 0.92 × (0.89–0.93) **Infinite** |
| Main thread: layout (lower is better) | 2.41 ms (±0.20) | 17.2 ms (±1.47) | 6.41 ms (±0.17) | 6.11 ms (±0.39) | 2.53 × (2.18–2.85) **MUI X** | 0.36 × (0.30–0.38) **Infinite** | 0.95 × (0.82–0.99) **Infinite** |
| Main thread: style recalc (lower is better) | 1.78 ms (±0.10) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.38 ms (±0.01) | 0.22 × (0.20–0.24) **Infinite** | +0.38 (+0.36 to +0.40) **AG Grid** | +0.38 (+0.36 to +0.40) **TanStack** |
| Main thread: all tasks (lower is better) | 4830 ms (±243) | 4185 ms (±23.1) | 4571 ms (±89.5) | 4488 ms (±59.1) | 0.93 × (0.84–0.95) **Infinite** | 1.07 × (1.05–1.09) **AG Grid** | 0.98 × (0.94–1.00) **Infinite** |

## updates-high-sorted - 1,000,000 rows

Live updates, high frequency. The grid shows sorted by salary, highest first - the updates change the salaries, so rows move. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 2188 ms (±933) | 7337 ms (±872) | 4767 ms (±1666) | 783 ms (±267) | 0.36 × (0.18–0.61) **Infinite** | 0.11 × (0.09–0.18) **Infinite** | 0.16 × (0.10–0.28) **Infinite** |
| Update delay, p95 (lower is better) | 1984 ms (±360) | 4028 ms (±368) | 4121 ms (±415) | 572 ms (±21.9) | 0.29 × (0.20–0.30) **Infinite** | 0.14 × (0.13–0.16) **Infinite** | 0.14 × (0.12–0.15) **Infinite** |
| Frames committed per second (higher is better) | 0.65 fps (±0.07) | 0.26 fps (±0.03) | 0.25 fps (±0.03) | 2.73 fps (±0.33) | 4.21 × (3.48–5.66) **Infinite** | 10.5 × (8.68–14.3) **Infinite** | 11.0 × (9.07–14.2) **Infinite** |
| Gap between frames, p95 (lower is better) | 2174 ms (±354) | 7222 ms (±1185) | 4311 ms (±493) | 688 ms (±53.9) | 0.32 × (0.23–0.36) **Infinite** | 0.10 × (0.07–0.11) **Infinite** | 0.16 × (0.13–0.18) **Infinite** |
| Longest gap between frames (lower is better) | 2206 ms (±357) | 7629 ms (±1244) | 4348 ms (±492) | 722 ms (±52.8) | 0.33 × (0.24–0.37) **Infinite** | 0.09 × (0.07–0.11) **Infinite** | 0.17 × (0.14–0.19) **Infinite** |
| Long tasks: total blocking time (lower is better) | 5908 ms (±932) | 10819 ms (±717) | 8633 ms (±1646) | 4238 ms (±278) | 0.72 × (0.53–0.82) **Infinite** | 0.39 × (0.38–0.45) **Infinite** | 0.49 × (0.36–0.56) **Infinite** |
| Main thread: layout (lower is better) | 2.76 ms (±0.28) | 2.69 ms (±0.60) | 3.68 ms (±0.34) | 13.9 ms (±0.46) | 5.04 × (4.12–5.40) **MUI X** | 5.18 × (4.84–8.57) **AG Grid** | 3.78 × (3.41–4.49) **TanStack** |
| Main thread: style recalc (lower is better) | 5.44 ms (±0.41) | 7.99 ms (±1.59) | 2.51 ms (±0.31) | 0.34 ms (±0.09) | 0.06 × (0.05–0.09) **Infinite** | 0.04 × (0.03–0.08) **Infinite** | 0.13 × (0.10–0.19) **Infinite** |
| Main thread: all tasks (lower is better) | 6169 ms (±933) | 11311 ms (±740) | 8749 ms (±1665) | 4764 ms (±267) | 0.77 × (0.58–0.86) **Infinite** | 0.42 × (0.41–0.48) **Infinite** | 0.54 × (0.40–0.61) **Infinite** |

## updates-high-filtered - 1,000,000 rows

Live updates, high frequency. The grid shows filtered to a salary of at least 115,000 (about half of the rows) - the updates change the salaries, so rows go in and out of the filter. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 845 ms (±63.3) | 420 ms (±76.5) | 1461 ms (±149) | 338 ms (±73.7) | 0.40 × (0.30–0.52) **Infinite** | 0.80 × (0.61–1.25) ≈ | 0.23 × (0.17–0.30) **Infinite** |
| Update delay, p95 (lower is better) | 677 ms (±10.8) | 250 ms (±5.06) | 1530 ms (±48.5) | 256 ms (±12.0) | 0.38 × (0.36–0.41) **Infinite** | 1.02 × (0.97–1.10) ≈ | 0.17 × (0.16–0.18) **Infinite** |
| Frames committed per second (higher is better) | 2.07 fps (±0.03) | 3.83 fps (±0.07) | 0.74 fps (±0.02) | 6.33 fps (±0.45) | 3.05 × (2.92–3.46) **Infinite** | 1.65 × (1.59–1.88) **Infinite** | 8.61 × (8.30–9.76) **Infinite** |
| Gap between frames, p95 (lower is better) | 752 ms (±11.1) | 341 ms (±12.6) | 1706 ms (±44.8) | 305 ms (±15.0) | 0.41 × (0.39–0.44) **Infinite** | 0.89 × (0.82–0.97) **Infinite** | 0.18 × (0.17–0.19) **Infinite** |
| Longest gap between frames (lower is better) | 761 ms (±10.6) | 634 ms (±6.90) | 1748 ms (±47.1) | 391 ms (±20.5) | 0.51 × (0.48–0.55) **Infinite** | 0.62 × (0.57–0.66) **Infinite** | 0.22 × (0.21–0.24) **Infinite** |
| Long tasks: total blocking time (lower is better) | 4342 ms (±63.9) | 3399 ms (±53.2) | 5225 ms (±149) | 3427 ms (±41.8) | 0.79 × (0.77–0.81) **Infinite** | 1.01 × (0.99–1.04) ≈ | 0.66 × (0.63–0.68) **Infinite** |
| Main thread: layout (lower is better) | 4.49 ms (±0.24) | 9.85 ms (±0.36) | 3.12 ms (±0.18) | 9.79 ms (±0.44) | 2.18 × (2.00–2.39) **MUI X** | 0.99 × (0.94–1.09) ≈ | 3.14 × (2.99–3.54) **TanStack** |
| Main thread: style recalc (lower is better) | 3.40 ms (±0.14) | 3.05 ms (±0.14) | 0.90 ms (±0.02) | 0.99 ms (±0.07) | 0.29 × (0.26–0.32) **Infinite** | 0.33 × (0.30–0.36) **Infinite** | 1.10 × (1.00–1.21) ≈ |
| Main thread: all tasks (lower is better) | 5066 ms (±150) | 4381 ms (±76.9) | 5454 ms (±148) | 4324 ms (±73.6) | 0.85 × (0.83–0.90) **Infinite** | 0.99 × (0.96–1.02) ≈ | 0.79 × (0.76–0.82) **Infinite** |

## updates-high-grouped - 1,000,000 rows

Live updates, high frequency. The grid shows grouped by department (10 collapsed groups), with the sum of the salaries of each group - the updates change the salaries, so the sums change. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | Infinite median (sd) | Infinite vs TanStack |
|---|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 2599 ms (±373) | 1684 ms (±242) | 0.65 × (0.43–0.75) **Infinite** |
| Update delay, p95 (lower is better) | 1649 ms (±63.9) | 766 ms (±22.3) | 0.46 × (0.44–0.49) **Infinite** |
| Frames committed per second (higher is better) | 0.61 fps (±0.03) | 2.06 fps (±0.09) | 3.39 × (3.05–3.66) **Infinite** |
| Gap between frames, p95 (lower is better) | 1782 ms (±84.5) | 1000 ms (±33.5) | 0.56 × (0.52–0.60) **Infinite** |
| Longest gap between frames (lower is better) | 1793 ms (±92.1) | 1105 ms (±21.5) | 0.62 × (0.56–0.63) **Infinite** |
| Long tasks: total blocking time (lower is better) | 6370 ms (±373) | 5276 ms (±215) | 0.83 × (0.73–0.88) **Infinite** |
| Main thread: layout (lower is better) | 1.50 ms (±0.05) | 1.83 ms (±0.09) | 1.22 × (1.11–1.28) **TanStack** |
| Main thread: style recalc (lower is better) | 0.00 ms (±0.00) | 0.41 ms (±0.06) | +0.41 (+0.29 to +0.44) **TanStack** |
| Main thread: all tasks (lower is better) | 6581 ms (±373) | 5665 ms (±242) | 0.86 × (0.75–0.91) **Infinite** |
