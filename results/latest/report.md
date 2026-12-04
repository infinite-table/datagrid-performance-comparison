# MUI X Data Grid vs AG Grid vs TanStack Table vs Infinite Table — benchmark report

- Run: `ci` · 2026-12-04T08:05:04.547Z
- MUI X Data Grid 9.19.0 · AG Grid 36.3.0 · TanStack Table 9.3.1 · Infinite Table 11.1.0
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
| Time to first rows painted (lower is better) | 678 ms (±6.08) | 723 ms (±22.0) | 598 ms (±5.54) | 447 ms (±8.43) | 0.66 × (0.65–0.68) **Infinite** | 0.62 × (0.58–0.64) **Infinite** | 0.75 × (0.74–0.78) **Infinite** |
| Time until settled (lower is better) | 678 ms (±6.08) | 826 ms (±22.0) | 598 ms (±5.54) | 447 ms (±8.43) | 0.66 × (0.65–0.68) **Infinite** | 0.54 × (0.51–0.56) **Infinite** | 0.75 × (0.74–0.78) **Infinite** |
| Main thread: scripting (lower is better) | 666 ms (±6.13) | 700 ms (±19.5) | 589 ms (±5.33) | 423 ms (±7.90) | 0.64 × (0.63–0.66) **Infinite** | 0.60 × (0.57–0.63) **Infinite** | 0.72 × (0.71–0.75) **Infinite** |
| Main thread: layout (lower is better) | 4.62 ms (±0.21) | 7.49 ms (±2.77) | 3.93 ms (±0.07) | 4.56 ms (±0.08) | 0.99 × (0.94–1.07) ≈ | 0.61 × (0.36–0.77) **Infinite** | 1.16 × (1.14–1.21) **TanStack** |
| Main thread: style recalc (lower is better) | 4.20 ms (±0.06) | 10.5 ms (±0.29) | 1.36 ms (±0.25) | 8.64 ms (±0.14) | 2.06 × (1.98–2.10) **MUI X** | 0.83 × (0.81–0.88) **Infinite** | 6.36 × (4.64–6.72) **TanStack** |
| Main thread: all tasks (lower is better) | 683 ms (±6.15) | 730 ms (±22.0) | 600 ms (±10.4) | 486 ms (±10.8) | 0.71 × (0.69–0.73) **Infinite** | 0.67 × (0.62–0.68) **Infinite** | 0.81 × (0.78–0.83) **Infinite** |
| JS heap retained by grid (lower is better) | 145 MB (±0.00) | 213 MB (±0.00) | 287 MB (±0.00) | 90.6 MB (±0.00) | 0.62 × (0.62–0.62) **Infinite** | 0.42 × (0.42–0.42) **Infinite** | 0.32 × (0.32–0.32) **Infinite** |
| DOM elements in grid (lower is better) | 530 (±0.00) | 637 (±0.00) | 352 (±0.00) | 609 (±0.00) | 1.15 × (1.15–1.15) **MUI X** | 0.96 × (0.96–0.96) **Infinite** | 1.73 × (1.73–1.73) **TanStack** |

## sort-string - 1,000,000 rows

Click the "code" column header (string column, unique-ish values) - first click sorts ascending (cold), second click descending. Measured from pointerdown to the end of the first frame committed with all visible rows sorted (and each row consistent: its cells belong to the same data row).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Ascending: click to sorted rows painted (lower is better) | 3495 ms (±39.8) | 3097 ms (±197) | 4121 ms (±139) | 1365 ms (±45.8) | 0.39 × (0.38–0.42) **Infinite** | 0.44 × (0.39–0.47) **Infinite** | 0.33 × (0.33–0.36) **Infinite** |
| Ascending: click to settled (lower is better) | 3495 ms (±39.8) | 3097 ms (±197) | 4121 ms (±139) | 1381 ms (±43.3) | 0.40 × (0.39–0.42) **Infinite** | 0.45 × (0.40–0.48) **Infinite** | 0.34 × (0.33–0.36) **Infinite** |
| Descending: click to sorted rows painted (lower is better) | 3585 ms (±96.2) | 3107 ms (±142) | 4038 ms (±136) | 1395 ms (±62.5) | 0.39 × (0.38–0.42) **Infinite** | 0.45 × (0.42–0.49) **Infinite** | 0.35 × (0.34–0.38) **Infinite** |
| Descending: click to settled (lower is better) | 3585 ms (±96.2) | 3107 ms (±142) | 4038 ms (±136) | 1395 ms (±62.5) | 0.39 × (0.38–0.42) **Infinite** | 0.45 × (0.42–0.49) **Infinite** | 0.35 × (0.34–0.38) **Infinite** |
| Ascending: main thread scripting (lower is better) | 3484 ms (±39.6) | 3082 ms (±197) | 4114 ms (±139) | 1348 ms (±47.2) | 0.39 × (0.38–0.42) **Infinite** | 0.44 × (0.39–0.47) **Infinite** | 0.33 × (0.32–0.35) **Infinite** |
| Descending: main thread scripting (lower is better) | 3577 ms (±96.2) | 3094 ms (±142) | 4031 ms (±136) | 1380 ms (±62.7) | 0.39 × (0.37–0.42) **Infinite** | 0.45 × (0.42–0.49) **Infinite** | 0.34 × (0.33–0.38) **Infinite** |

## sort-number - 1,000,000 rows

Click the "salary" column header (number column, unique-ish values) - first click sorts ascending (cold), second click descending. Measured from pointerdown to the end of the first frame committed with all visible rows sorted (and each row consistent: its cells belong to the same data row).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Ascending: click to sorted rows painted (lower is better) | 1751 ms (±242) | 2821 ms (±94.8) | 3144 ms (±70.0) | 505 ms (±10.5) | 0.29 × (0.22–0.30) **Infinite** | 0.18 × (0.17–0.19) **Infinite** | 0.16 × (0.16–0.17) **Infinite** |
| Ascending: click to settled (lower is better) | 1751 ms (±242) | 2821 ms (±94.8) | 3144 ms (±70.0) | 513 ms (±7.45) | 0.29 × (0.22–0.30) **Infinite** | 0.18 × (0.18–0.19) **Infinite** | 0.16 × (0.16–0.17) **Infinite** |
| Descending: click to sorted rows painted (lower is better) | 2408 ms (±307) | 2964 ms (±119) | 3216 ms (±72.3) | 509 ms (±29.2) | 0.21 × (0.17–0.22) **Infinite** | 0.17 × (0.15–0.19) **Infinite** | 0.16 × (0.15–0.17) **Infinite** |
| Descending: click to settled (lower is better) | 2408 ms (±307) | 2964 ms (±119) | 3216 ms (±72.3) | 509 ms (±29.2) | 0.21 × (0.17–0.22) **Infinite** | 0.17 × (0.15–0.19) **Infinite** | 0.16 × (0.15–0.17) **Infinite** |
| Ascending: main thread scripting (lower is better) | 1740 ms (±242) | 2805 ms (±93.8) | 3137 ms (±70.1) | 487 ms (±10.9) | 0.28 × (0.21–0.29) **Infinite** | 0.17 × (0.17–0.18) **Infinite** | 0.16 × (0.15–0.16) **Infinite** |
| Descending: main thread scripting (lower is better) | 2400 ms (±307) | 2951 ms (±119) | 3209 ms (±72.3) | 494 ms (±29.3) | 0.21 × (0.16–0.22) **Infinite** | 0.17 × (0.15–0.18) **Infinite** | 0.15 × (0.14–0.16) **Infinite** |

## scroll-jump - 1,000,000 rows

Programmatic jumps to 10 far-away scroll positions (like dragging the scrollbar thumb). Measured from setting scrollTop to the end of the first frame committed with the first and last visible rows showing the right content, at the right position.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Jump to rows painted (median of jumps) (lower is better) | 20.2 ms (±0.50) | 29.6 ms (±0.68) | 10.5 ms (±0.29) | 29.9 ms (±0.51) | 1.48 × (1.43–1.53) **MUI X** | 1.01 × (0.99–1.05) ≈ | 2.86 × (2.78–2.98) **TanStack** |
| Jump to rows painted (worst jump) (lower is better) | 41.1 ms (±0.20) | 64.5 ms (±1.32) | 33.7 ms (±3.86) | 45.8 ms (±1.01) | 1.11 × (1.08–1.13) **MUI X** | 0.71 × (0.68–0.72) **Infinite** | 1.36 × (1.25–1.64) **TanStack** |
| Jump to settled (median of jumps) (lower is better) | 20.2 ms (±0.50) | 29.6 ms (±0.68) | 10.5 ms (±0.29) | 29.9 ms (±0.51) | 1.48 × (1.43–1.53) **MUI X** | 1.01 × (0.99–1.05) ≈ | 2.86 × (2.78–2.98) **TanStack** |
| Main thread scripting (all jumps) (lower is better) | 143 ms (±4.10) | 203 ms (±3.59) | 70.8 ms (±3.46) | 184 ms (±3.44) | 1.29 × (1.26–1.36) **MUI X** | 0.91 × (0.88–0.93) **Infinite** | 2.60 × (2.53–2.86) **TanStack** |

## scroll-vertical - 1,000,000 rows

Wheel-scroll down 24000px at 8000px/s (Input.synthesizeScrollGesture - real input pipeline, same gesture for every grid). Frame outcomes come from Chrome's compositor (PipelineReporter): "partial" = frame shown without the main thread's update, "dropped" = no new frame. rAF frame intervals and Long Animation Frames come from the page.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Frames fully presented (higher is better) | 50.3 % (±0.00) | 50.1 % (±1.94) | 69.3 % (±25.0) | 60.4 % (±1.73) | 1.20 × (1.14–1.23) **Infinite** | 1.21 × (1.11–1.23) **Infinite** | 0.87 × (0.60–1.22) ≈ |
| Frames presented without main-thread update (lower is better) | 49.5 % (±0.00) | 49.4 % (±1.88) | 30.3 % (±24.9) | 39.6 % (±1.73) | 0.80 × (0.78–0.86) **Infinite** | 0.80 × (0.78–0.87) **Infinite** | +9.25 (-10.9 to +39.9) ≈ |
| Frames dropped (lower is better) | 0.27 % (±0.00) | 0.30 % (±0.15) | 0.27 % (±0.17) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | -0.27 (-0.38 to 0.00) ≈ |
| Main thread frame rate (rAF) (higher is better) | 60.0 fps (±0.00) | 60.0 fps (±0.18) | 60.0 fps (±0.00) | 57.7 fps (±1.11) | 0.96 × (0.96–1.00) **MUI X** | 0.96 × (0.96–1.00) ≈ | 0.96 × (0.96–1.00) **TanStack** |
| p95 rAF frame interval (lower is better) | 16.7 ms (±0.05) | 16.8 ms (±0.04) | 16.8 ms (±0.05) | 16.7 ms (±0.05) | 1.00 × (1.00–1.01) ≈ | 1.00 × (1.00–1.00) ≈ | 1.00 × (0.99–1.01) ≈ |
| Worst rAF frame interval (lower is better) | 16.8 ms (±0.00) | 16.8 ms (±9.06) | 16.8 ms (±0.00) | 83.4 ms (±43.1) | 4.96 × (1.00–6.95) ≈ | 4.96 × (1.00–6.95) ≈ | 4.96 × (1.00–6.95) ≈ |
| rAF intervals > 25ms (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.30) | 0.00 % (±0.00) | 1.69 % (±0.84) | +1.69 (0.00 to +2.21) ≈ | +1.69 (0.00 to +2.21) ≈ | +1.69 (0.00 to +2.21) ≈ |
| Long animation frames: total blocking (lower is better) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Main thread: scripting (lower is better) | 416 ms (±6.19) | 604 ms (±8.65) | 264 ms (±18.1) | 598 ms (±12.9) | 1.44 × (1.40–1.50) **MUI X** | 0.99 × (0.96–1.03) ≈ | 2.27 × (2.10–2.51) **TanStack** |
| Main thread: layout (lower is better) | 48.5 ms (±0.33) | 84.2 ms (±0.44) | 63.6 ms (±2.28) | 73.6 ms (±2.83) | 1.52 × (1.46–1.61) **MUI X** | 0.87 × (0.84–0.93) **Infinite** | 1.16 × (1.07–1.23) **TanStack** |
| Main thread: style recalc (lower is better) | 74.1 ms (±1.11) | 360 ms (±5.54) | 30.6 ms (±0.93) | 197 ms (±5.64) | 2.66 × (2.55–2.77) **MUI X** | 0.55 × (0.53–0.57) **Infinite** | 6.44 × (6.05–6.70) **TanStack** |
| Main thread: all tasks (lower is better) | 1122 ms (±12.9) | 1552 ms (±18.5) | 766 ms (±14.2) | 1322 ms (±24.8) | 1.18 × (1.14–1.20) **MUI X** | 0.85 × (0.82–0.87) **Infinite** | 1.73 × (1.67–1.79) **TanStack** |

## scroll-horizontal - 1,000,000 rows

Wheel-scroll right/left over all columns, 4 sweeps at 4000px/s (Input.synthesizeScrollGesture - real input pipeline, same gesture for every grid). Frame outcomes come from Chrome's compositor (PipelineReporter): "partial" = frame shown without the main thread's update, "dropped" = no new frame. rAF frame intervals and Long Animation Frames come from the page.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Frames fully presented (higher is better) | 75.2 % (±2.29) | 100 % (±0.00) | 80.6 % (±8.72) | 89.9 % (±5.11) | 1.20 × (1.12–1.28) **Infinite** | 0.90 × (0.84–0.96) **AG Grid** | 1.12 × (0.90–1.19) ≈ |
| Frames presented without main-thread update (lower is better) | 23.5 % (±2.02) | 0.00 % (±0.00) | 19.0 % (±8.49) | 8.81 % (±5.09) | 0.37 × (0.18–0.68) **Infinite** | +8.81 (+4.17 to +16.1) **AG Grid** | -10.2 (-14.8 to +8.81) ≈ |
| Frames dropped (lower is better) | 1.31 % (±0.27) | 0.00 % (±0.00) | 0.70 % (±0.39) | 0.00 % (±0.56) | 0.00 × (0.00–0.96) **Infinite** | 0.00 (0.00 to +1.26) ≈ | -0.70 (-0.72 to +0.55) ≈ |
| Main thread frame rate (rAF) (higher is better) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ |
| p95 rAF frame interval (lower is better) | 16.7 ms (±0.04) | 16.8 ms (±0.05) | 16.7 ms (±0.05) | 16.7 ms (±0.04) | 1.00 × (0.99–1.01) ≈ | 0.99 × (0.99–1.00) ≈ | 1.00 × (0.99–1.01) ≈ |
| Worst rAF frame interval (lower is better) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ |
| rAF intervals > 25ms (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Long animation frames: total blocking (lower is better) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Main thread: scripting (lower is better) | 244 ms (±3.66) | 167 ms (±5.08) | 102 ms (±5.24) | 127 ms (±5.57) | 0.52 × (0.49–0.55) **Infinite** | 0.76 × (0.70–0.80) **Infinite** | 1.24 × (1.14–1.34) **TanStack** |
| Main thread: layout (lower is better) | 29.0 ms (±0.48) | 45.4 ms (±0.54) | 30.4 ms (±0.67) | 8.14 ms (±0.38) | 0.28 × (0.26–0.29) **Infinite** | 0.18 × (0.16–0.18) **Infinite** | 0.27 × (0.25–0.28) **Infinite** |
| Main thread: style recalc (lower is better) | 16.4 ms (±0.21) | 33.1 ms (±0.61) | 8.82 ms (±0.30) | 35.9 ms (±1.06) | 2.20 × (2.13–2.31) **MUI X** | 1.09 × (1.05–1.14) **AG Grid** | 4.07 × (3.83–4.28) **TanStack** |
| Main thread: all tasks (lower is better) | 566 ms (±7.44) | 408 ms (±8.58) | 292 ms (±10.1) | 408 ms (±8.83) | 0.72 × (0.69–0.74) **Infinite** | 1.00 × (0.95–1.02) ≈ | 1.40 × (1.32–1.47) **TanStack** |

## correctness-vertical - 1,000,000 rows

Same kind of vertical wheel gesture, faster (20000px/s). After every painted frame, samples points across the body and checks the cell there is the one that should be there for the current scroll position: "blank" = no cell, "wrong" = a cell for another row/column (stale content, or position lagging behind the scroll). This is the main thread's view of the frame; it reads layout, so it is never combined with the timing passes.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Blank samples (lower is better) | 0.00 % (±0.00) | 2.50 % (±0.84) | 2.03 % (±0.71) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Wrong/stale samples (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 52.6 % (±1.36) | +52.6 (+50.1 to +52.9) **MUI X** | +52.6 (+50.1 to +52.9) **AG Grid** | +52.6 (+50.1 to +52.9) **TanStack** |
| Frames with any blank/wrong sample (lower is better) | 0.00 % (±0.00) | 12.5 % (±4.20) | 10.1 % (±3.54) | 88.9 % (±0.93) | +88.9 (+87.1 to +89.6) **MUI X** | 7.11 × (5.11–12.4) **AG Grid** | 8.78 × (5.40–13.3) **TanStack** |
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
| Captured frames with blank rows (lower is better) | 0.00 % (±0.00) | 16.9 % (±2.84) | 4.23 % (±1.86) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Blank body area (avg over frames) (lower is better) | 0.00 % (±0.00) | 9.06 % (±1.08) | 0.76 % (±0.65) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Worst frame: blank rows (lower is better) | 0.00 rows (±0.00) | 17.0 rows (±0.55) | 6.00 rows (±3.85) | 0.00 rows (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Captured frames (higher is better) | 69.0 (±1.14) | 57.0 (±1.14) | 71.0 (±0.55) | 73.0 (±0.45) | 1.06 × (1.04–1.09) **Infinite** | 1.28 × (1.24–1.30) **Infinite** | 1.03 × (1.01–1.04) **Infinite** |

## updates-low - 1,000,000 rows

Live updates, low frequency. The grid shows the rows in the order of the data. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 481 ms (±6.22) | 133 ms (±9.52) | 429 ms (±14.7) | 309 ms (±7.22) | 0.64 × (0.62–0.67) **Infinite** | 2.32 × (2.22–2.71) **AG Grid** | 0.72 × (0.67–0.75) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 606 ms (±14.9) | 141 ms (±9.27) | 652 ms (±3.95) | 391 ms (±8.64) | 0.64 × (0.61–0.66) **Infinite** | 2.76 × (2.57–3.09) **AG Grid** | 0.60 × (0.58–0.61) **Infinite** |
| Update to settled (median of updates) (lower is better) | 481 ms (±6.22) | 133 ms (±9.52) | 429 ms (±14.7) | 309 ms (±7.22) | 0.64 × (0.62–0.67) **Infinite** | 2.32 × (2.22–2.71) **AG Grid** | 0.72 × (0.67–0.75) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 3.00 ms (±0.16) | 2.95 ms (±0.23) | 3.98 ms (±0.09) | 2.52 ms (±0.14) | 0.84 × (0.76–0.92) **Infinite** | 0.85 × (0.75–0.93) **Infinite** | 0.63 × (0.59–0.68) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 1.83 ms (±0.06) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.27 ms (±0.03) | 0.15 × (0.14–0.17) **Infinite** | +0.27 (+0.26 to +0.32) **AG Grid** | +0.27 (+0.26 to +0.32) **TanStack** |
| Main thread: all tasks (all updates) (lower is better) | 2554 ms (±48.8) | 799 ms (±46.8) | 2396 ms (±56.6) | 1639 ms (±29.2) | 0.64 × (0.62–0.66) **Infinite** | 2.05 × (1.94–2.30) **AG Grid** | 0.68 × (0.65–0.70) **Infinite** |

## updates-low-sorted - 1,000,000 rows

Live updates, low frequency. The grid shows sorted by salary, highest first - the updates change the salaries, so rows move. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 2090 ms (±145) | 4161 ms (±443) | 4173 ms (±349) | 508 ms (±19.3) | 0.24 × (0.22–0.27) **Infinite** | 0.12 × (0.11–0.15) **Infinite** | 0.12 × (0.11–0.14) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 2557 ms (±125) | 4265 ms (±423) | 4308 ms (±542) | 614 ms (±11.8) | 0.24 × (0.23–0.26) **Infinite** | 0.14 × (0.14–0.18) **Infinite** | 0.14 × (0.12–0.16) **Infinite** |
| Update to settled (median of updates) (lower is better) | 2090 ms (±145) | 4161 ms (±443) | 4173 ms (±349) | 508 ms (±19.3) | 0.24 × (0.22–0.27) **Infinite** | 0.12 × (0.11–0.15) **Infinite** | 0.12 × (0.11–0.14) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 5.08 ms (±0.06) | 4.26 ms (±0.20) | 6.65 ms (±0.60) | 9.51 ms (±0.60) | 1.87 × (1.72–2.01) **MUI X** | 2.23 × (2.04–2.40) **AG Grid** | 1.43 × (1.21–1.53) **TanStack** |
| Main thread: style recalc (all updates) (lower is better) | 12.0 ms (±0.26) | 12.2 ms (±0.71) | 4.60 ms (±0.55) | 0.36 ms (±0.03) | 0.03 × (0.03–0.03) **Infinite** | 0.03 × (0.03–0.03) **Infinite** | 0.08 × (0.06–0.09) **Infinite** |
| Main thread: all tasks (all updates) (lower is better) | 10942 ms (±698) | 20931 ms (±2044) | 20859 ms (±2091) | 2632 ms (±73.1) | 0.24 × (0.22–0.26) **Infinite** | 0.13 × (0.12–0.16) **Infinite** | 0.13 × (0.11–0.15) **Infinite** |

## updates-low-filtered - 1,000,000 rows

Live updates, low frequency. The grid shows filtered to a salary of at least 115,000 (about half of the rows) - the updates change the salaries, so rows go in and out of the filter. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 660 ms (±9.41) | 259 ms (±3.53) | 1471 ms (±22.6) | 266 ms (±5.06) | 0.40 × (0.39–0.41) **Infinite** | 1.02 × (0.99–1.05) ≈ | 0.18 × (0.18–0.19) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 786 ms (±5.57) | 297 ms (±8.04) | 1760 ms (±29.9) | 334 ms (±7.73) | 0.42 × (0.41–0.44) **Infinite** | 1.12 × (1.07–1.16) **AG Grid** | 0.19 × (0.18–0.20) **Infinite** |
| Update to settled (median of updates) (lower is better) | 660 ms (±9.41) | 259 ms (±3.53) | 1471 ms (±22.6) | 266 ms (±5.25) | 0.40 × (0.39–0.41) **Infinite** | 1.02 × (0.99–1.05) ≈ | 0.18 × (0.18–0.19) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 3.81 ms (±0.10) | 4.35 ms (±0.36) | 3.81 ms (±0.24) | 4.36 ms (±0.34) | 1.15 × (1.05–1.26) **MUI X** | 1.00 × (0.86–1.11) ≈ | 1.15 × (1.00–1.26) ≈ |
| Main thread: style recalc (all updates) (lower is better) | 3.03 ms (±0.12) | 1.89 ms (±0.11) | 1.18 ms (±0.10) | 0.51 ms (±0.03) | 0.17 × (0.15–0.18) **Infinite** | 0.27 × (0.24–0.30) **Infinite** | 0.43 × (0.37–0.46) **Infinite** |
| Main thread: all tasks (all updates) (lower is better) | 3422 ms (±45.1) | 1414 ms (±18.5) | 7136 ms (±105) | 1402 ms (±19.9) | 0.41 × (0.40–0.42) **Infinite** | 0.99 × (0.97–1.01) ≈ | 0.20 × (0.19–0.20) **Infinite** |

## updates-low-grouped - 1,000,000 rows

Live updates, low frequency. The grid shows grouped by department (10 collapsed groups), with the sum of the salaries of each group - the updates change the salaries, so the sums change. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | Infinite median (sd) | Infinite vs TanStack |
|---|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 1531 ms (±46.4) | 745 ms (±8.49) | 0.49 × (0.46–0.50) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 2389 ms (±240) | 915 ms (±10.1) | 0.38 × (0.32–0.40) **Infinite** |
| Update to settled (median of updates) (lower is better) | 1531 ms (±46.4) | 745 ms (±8.49) | 0.49 × (0.46–0.50) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 2.18 ms (±0.16) | 1.49 ms (±0.04) | 0.68 × (0.65–0.79) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 0.00 ms (±0.00) | 0.44 ms (±0.02) | +0.44 (+0.43 to +0.47) **TanStack** |
| Main thread: all tasks (all updates) (lower is better) | 8666 ms (±636) | 3922 ms (±51.0) | 0.45 × (0.40–0.47) **Infinite** |

## updates-high - 1,000,000 rows

Live updates, high frequency. The grid shows the rows in the order of the data. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 1081 ms (±70.4) | 150 ms (±35.0) | 510 ms (±151) | 451 ms (±94.5) | 0.42 × (0.25–0.46) **Infinite** | 3.00 × (1.63–3.83) **AG Grid** | 0.88 × (0.42–1.10) ≈ |
| Update delay, p95 (lower is better) | 560 ms (±8.93) | 103 ms (±7.03) | 600 ms (±17.1) | 305 ms (±8.98) | 0.55 × (0.52–0.57) **Infinite** | 2.96 × (2.63–3.16) **AG Grid** | 0.51 × (0.49–0.54) **Infinite** |
| Frames committed per second (higher is better) | 2.96 fps (±0.04) | 9.27 fps (±0.50) | 2.05 fps (±0.14) | 5.42 fps (±0.20) | 1.83 × (1.79–1.97) **Infinite** | 0.58 × (0.55–0.63) **AG Grid** | 2.64 × (2.30–2.80) **Infinite** |
| Gap between frames, p95 (lower is better) | 686 ms (±21.8) | 138 ms (±11.9) | 715 ms (±18.2) | 370 ms (±5.30) | 0.54 × (0.53–0.58) **Infinite** | 2.69 × (2.38–2.97) **AG Grid** | 0.52 × (0.51–0.54) **Infinite** |
| Longest gap between frames (lower is better) | 800 ms (±68.7) | 235 ms (±14.6) | 769 ms (±17.6) | 410 ms (±33.6) | 0.51 × (0.48–0.63) **Infinite** | 1.74 × (1.56–1.99) **AG Grid** | 0.53 × (0.50–0.61) **Infinite** |
| Long tasks: total blocking time (lower is better) | 4457 ms (±71.6) | 2018 ms (±119) | 4014 ms (±124) | 3667 ms (±91.3) | 0.82 × (0.78–0.84) **Infinite** | 1.82 × (1.66–1.94) **AG Grid** | 0.91 × (0.85–0.94) **Infinite** |
| Main thread: layout (lower is better) | 2.62 ms (±0.18) | 22.1 ms (±0.85) | 6.77 ms (±0.36) | 5.92 ms (±0.14) | 2.26 × (2.14–2.55) **MUI X** | 0.27 × (0.25–0.28) **Infinite** | 0.87 × (0.83–0.96) **Infinite** |
| Main thread: style recalc (lower is better) | 1.74 ms (±0.10) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.35 ms (±0.01) | 0.20 × (0.19–0.21) **Infinite** | +0.35 (+0.33 to +0.36) **AG Grid** | +0.35 (+0.33 to +0.36) **TanStack** |
| Main thread: all tasks (lower is better) | 5062 ms (±70.6) | 4110 ms (±35.2) | 4491 ms (±152) | 4432 ms (±92.7) | 0.88 × (0.83–0.89) **Infinite** | 1.08 × (1.03–1.09) **AG Grid** | 0.99 × (0.91–1.01) ≈ |

## updates-high-sorted - 1,000,000 rows

Live updates, high frequency. The grid shows sorted by salary, highest first - the updates change the salaries, so rows move. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 2437 ms (±776) | 8256 ms (±721) | 4626 ms (±1245) | 738 ms (±134) | 0.30 × (0.19–0.46) **Infinite** | 0.09 × (0.08–0.13) **Infinite** | 0.16 × (0.10–0.21) **Infinite** |
| Update delay, p95 (lower is better) | 1975 ms (±79.5) | 3891 ms (±252) | 3956 ms (±235) | 560 ms (±5.85) | 0.28 × (0.27–0.30) **Infinite** | 0.14 × (0.13–0.16) **Infinite** | 0.14 × (0.13–0.15) **Infinite** |
| Frames committed per second (higher is better) | 0.66 fps (±0.06) | 0.25 fps (±0.02) | 0.23 fps (±0.01) | 3.05 fps (±0.24) | 4.62 × (3.96–5.12) **Infinite** | 12.4 × (10.1–13.1) **Infinite** | 13.0 × (10.9–13.7) **Infinite** |
| Gap between frames, p95 (lower is better) | 2168 ms (±62.3) | 7457 ms (±416) | 4358 ms (±245) | 661 ms (±9.05) | 0.30 × (0.29–0.31) **Infinite** | 0.09 × (0.09–0.10) **Infinite** | 0.15 × (0.15–0.17) **Infinite** |
| Longest gap between frames (lower is better) | 2192 ms (±58.7) | 7823 ms (±432) | 4364 ms (±250) | 697 ms (±16.9) | 0.32 × (0.30–0.33) **Infinite** | 0.09 × (0.09–0.10) **Infinite** | 0.16 × (0.15–0.18) **Infinite** |
| Long tasks: total blocking time (lower is better) | 6155 ms (±777) | 11735 ms (±715) | 8491 ms (±1220) | 4193 ms (±135) | 0.68 × (0.55–0.76) **Infinite** | 0.36 × (0.35–0.41) **Infinite** | 0.49 × (0.38–0.52) **Infinite** |
| Main thread: layout (lower is better) | 2.77 ms (±0.20) | 2.75 ms (±0.13) | 3.74 ms (±0.86) | 14.5 ms (±0.24) | 5.22 × (4.51–5.38) **MUI X** | 5.26 × (4.84–5.45) **AG Grid** | 3.87 × (2.68–4.44) **TanStack** |
| Main thread: style recalc (lower is better) | 5.29 ms (±0.44) | 8.12 ms (±0.52) | 2.40 ms (±0.55) | 0.38 ms (±0.04) | 0.07 × (0.06–0.09) **Infinite** | 0.05 × (0.04–0.06) **Infinite** | 0.16 × (0.11–0.19) **Infinite** |
| Main thread: all tasks (lower is better) | 6418 ms (±776) | 12227 ms (±716) | 8608 ms (±1245) | 4720 ms (±136) | 0.74 × (0.60–0.82) **Infinite** | 0.39 × (0.38–0.44) **Infinite** | 0.55 × (0.42–0.58) **Infinite** |

## updates-high-filtered - 1,000,000 rows

Live updates, high frequency. The grid shows filtered to a salary of at least 115,000 (about half of the rows) - the updates change the salaries, so rows go in and out of the filter. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 814 ms (±315) | 428 ms (±71.4) | 1502 ms (±107) | 426 ms (±68.9) | 0.52 × (0.28–0.56) **Infinite** | 0.99 × (0.66–1.46) ≈ | 0.28 × (0.19–0.32) **Infinite** |
| Update delay, p95 (lower is better) | 669 ms (±14.0) | 254 ms (±5.29) | 1535 ms (±55.1) | 261 ms (±5.05) | 0.39 × (0.38–0.41) **Infinite** | 1.03 × (0.99–1.07) ≈ | 0.17 × (0.16–0.17) **Infinite** |
| Frames committed per second (higher is better) | 2.09 fps (±0.04) | 3.82 fps (±0.07) | 0.73 fps (±0.01) | 6.13 fps (±0.21) | 2.93 × (2.81–3.14) **Infinite** | 1.61 × (1.58–1.73) **Infinite** | 8.40 × (8.18–9.00) **Infinite** |
| Gap between frames, p95 (lower is better) | 743 ms (±40.7) | 340 ms (±14.5) | 1710 ms (±48.2) | 317 ms (±5.94) | 0.43 × (0.38–0.44) **Infinite** | 0.93 × (0.87–0.96) **Infinite** | 0.19 × (0.18–0.19) **Infinite** |
| Longest gap between frames (lower is better) | 755 ms (±106) | 638 ms (±7.27) | 1749 ms (±53.4) | 390 ms (±2.95) | 0.52 × (0.40–0.53) **Infinite** | 0.61 × (0.60–0.63) **Infinite** | 0.22 × (0.21–0.23) **Infinite** |
| Long tasks: total blocking time (lower is better) | 4309 ms (±317) | 3404 ms (±46.0) | 5266 ms (±107) | 3514 ms (±67.3) | 0.82 × (0.70–0.82) **Infinite** | 1.03 × (0.99–1.06) ≈ | 0.67 × (0.64–0.69) **Infinite** |
| Main thread: layout (lower is better) | 4.47 ms (±1.74) | 9.76 ms (±0.40) | 2.98 ms (±0.08) | 10.0 ms (±0.32) | 2.25 × (1.20–2.34) **MUI X** | 1.03 × (0.98–1.11) ≈ | 3.37 × (3.20–3.56) **TanStack** |
| Main thread: style recalc (lower is better) | 3.45 ms (±0.21) | 3.04 ms (±0.07) | 0.87 ms (±0.01) | 1.03 ms (±0.05) | 0.30 × (0.26–0.32) **Infinite** | 0.34 × (0.32–0.36) **Infinite** | 1.18 × (1.12–1.27) **TanStack** |
| Main thread: all tasks (lower is better) | 5034 ms (±208) | 4392 ms (±72.3) | 5483 ms (±104) | 4408 ms (±67.3) | 0.88 × (0.80–0.88) **Infinite** | 1.00 × (0.97–1.04) ≈ | 0.80 × (0.78–0.82) **Infinite** |

## updates-high-grouped - 1,000,000 rows

Live updates, high frequency. The grid shows grouped by department (10 collapsed groups), with the sum of the salaries of each group - the updates change the salaries, so the sums change. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | Infinite median (sd) | Infinite vs TanStack |
|---|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 2809 ms (±536) | 1764 ms (±280) | 0.63 × (0.40–1.00) ≈ |
| Update delay, p95 (lower is better) | 1708 ms (±142) | 749 ms (±3.08) | 0.44 × (0.41–0.51) **Infinite** |
| Frames committed per second (higher is better) | 0.59 fps (±0.05) | 1.96 fps (±0.10) | 3.32 × (2.80–3.68) **Infinite** |
| Gap between frames, p95 (lower is better) | 1896 ms (±140) | 1010 ms (±17.5) | 0.53 × (0.50–0.62) **Infinite** |
| Longest gap between frames (lower is better) | 1929 ms (±145) | 1107 ms (±18.6) | 0.57 × (0.54–0.66) **Infinite** |
| Long tasks: total blocking time (lower is better) | 6580 ms (±536) | 5357 ms (±258) | 0.81 × (0.73–0.97) **Infinite** |
| Main thread: layout (lower is better) | 1.65 ms (±0.12) | 1.90 ms (±0.09) | 1.15 × (1.06–1.32) **TanStack** |
| Main thread: style recalc (lower is better) | 0.00 ms (±0.00) | 0.40 ms (±0.03) | +0.40 (+0.34 to +0.42) **TanStack** |
| Main thread: all tasks (lower is better) | 6791 ms (±536) | 5745 ms (±277) | 0.85 × (0.75–1.00) ≈ |
