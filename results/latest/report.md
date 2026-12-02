# MUI X Data Grid vs AG Grid vs TanStack Table vs Infinite Table — benchmark report

- Run: `ci` · 2026-12-02T03:05:18.655Z
- MUI X Data Grid 9.18.0 · AG Grid 36.3.0 · TanStack Table 9.3.1 · Infinite Table 11.0.3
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
| Time to first rows painted (lower is better) | 660 ms (±19.8) | 746 ms (±10.1) | 611 ms (±11.8) | 555 ms (±19.0) | 0.84 × (0.81–0.89) **Infinite** | 0.74 × (0.71–0.78) **Infinite** | 0.91 × (0.86–0.96) **Infinite** |
| Time until settled (lower is better) | 660 ms (±19.8) | 849 ms (±10.1) | 611 ms (±11.8) | 555 ms (±19.0) | 0.84 × (0.81–0.89) **Infinite** | 0.65 × (0.63–0.69) **Infinite** | 0.91 × (0.86–0.96) **Infinite** |
| Main thread: scripting (lower is better) | 646 ms (±19.6) | 721 ms (±10.2) | 602 ms (±11.8) | 531 ms (±17.7) | 0.82 × (0.79–0.87) **Infinite** | 0.74 × (0.70–0.77) **Infinite** | 0.88 × (0.83–0.93) **Infinite** |
| Main thread: layout (lower is better) | 4.55 ms (±0.52) | 8.56 ms (±0.22) | 4.08 ms (±0.15) | 4.95 ms (±0.10) | 1.09 × (0.88–1.17) ≈ | 0.58 × (0.56–0.60) **Infinite** | 1.21 × (1.13–1.27) **TanStack** |
| Main thread: style recalc (lower is better) | 4.23 ms (±0.07) | 10.4 ms (±0.19) | 1.32 ms (±0.05) | 9.00 ms (±0.26) | 2.13 × (2.05–2.22) **MUI X** | 0.87 × (0.83–0.90) **Infinite** | 6.84 × (6.40–7.15) **TanStack** |
| Main thread: all tasks (lower is better) | 664 ms (±19.4) | 770 ms (±18.1) | 613 ms (±18.4) | 559 ms (±19.1) | 0.84 × (0.81–0.90) **Infinite** | 0.73 × (0.70–0.77) **Infinite** | 0.91 × (0.86–0.96) **Infinite** |
| JS heap retained by grid (lower is better) | 150 MB (±0.00) | 213 MB (±0.02) | 287 MB (±0.00) | 90.6 MB (±0.02) | 0.60 × (0.60–0.60) **Infinite** | 0.42 × (0.42–0.42) **Infinite** | 0.32 × (0.32–0.32) **Infinite** |
| DOM elements in grid (lower is better) | 529 (±0.00) | 637 (±0.00) | 352 (±0.00) | 609 (±0.00) | 1.15 × (1.15–1.15) **MUI X** | 0.96 × (0.96–0.96) **Infinite** | 1.73 × (1.73–1.73) **TanStack** |

## sort-string - 1,000,000 rows

Click the "code" column header (string column, unique-ish values) - first click sorts ascending (cold), second click descending. Measured from pointerdown to the end of the first frame committed with all visible rows sorted (and each row consistent: its cells belong to the same data row).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Ascending: click to sorted rows painted (lower is better) | 4234 ms (±106) | 3607 ms (±109) | 4673 ms (±135) | 1549 ms (±56.0) | 0.37 × (0.34–0.39) **Infinite** | 0.43 × (0.40–0.45) **Infinite** | 0.33 × (0.31–0.35) **Infinite** |
| Ascending: click to settled (lower is better) | 4234 ms (±106) | 3607 ms (±109) | 4673 ms (±135) | 1563 ms (±56.9) | 0.37 × (0.34–0.39) **Infinite** | 0.43 × (0.40–0.45) **Infinite** | 0.33 × (0.31–0.35) **Infinite** |
| Descending: click to sorted rows painted (lower is better) | 4261 ms (±245) | 3653 ms (±115) | 4674 ms (±82.7) | 1573 ms (±42.9) | 0.37 × (0.33–0.38) **Infinite** | 0.43 × (0.42–0.46) **Infinite** | 0.34 × (0.33–0.35) **Infinite** |
| Descending: click to settled (lower is better) | 4261 ms (±245) | 3653 ms (±115) | 4674 ms (±82.7) | 1573 ms (±42.9) | 0.37 × (0.33–0.38) **Infinite** | 0.43 × (0.42–0.46) **Infinite** | 0.34 × (0.33–0.35) **Infinite** |
| Ascending: main thread scripting (lower is better) | 4223 ms (±105) | 3591 ms (±109) | 4664 ms (±134) | 1537 ms (±56.4) | 0.36 × (0.34–0.38) **Infinite** | 0.43 × (0.40–0.45) **Infinite** | 0.33 × (0.31–0.34) **Infinite** |
| Descending: main thread scripting (lower is better) | 4253 ms (±245) | 3640 ms (±115) | 4667 ms (±82.8) | 1553 ms (±42.8) | 0.37 × (0.33–0.38) **Infinite** | 0.43 × (0.41–0.46) **Infinite** | 0.33 × (0.32–0.35) **Infinite** |

## sort-number - 1,000,000 rows

Click the "salary" column header (number column, unique-ish values) - first click sorts ascending (cold), second click descending. Measured from pointerdown to the end of the first frame committed with all visible rows sorted (and each row consistent: its cells belong to the same data row).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Ascending: click to sorted rows painted (lower is better) | 2436 ms (±99.1) | 3560 ms (±96.3) | 4051 ms (±80.0) | 577 ms (±23.1) | 0.24 × (0.22–0.25) **Infinite** | 0.16 × (0.15–0.17) **Infinite** | 0.14 × (0.13–0.15) **Infinite** |
| Ascending: click to settled (lower is better) | 2436 ms (±99.1) | 3560 ms (±96.3) | 4051 ms (±80.0) | 595 ms (±26.7) | 0.24 × (0.22–0.26) **Infinite** | 0.17 × (0.15–0.18) **Infinite** | 0.15 × (0.14–0.15) **Infinite** |
| Descending: click to sorted rows painted (lower is better) | 3291 ms (±141) | 3654 ms (±125) | 4155 ms (±134) | 599 ms (±26.8) | 0.18 × (0.17–0.19) **Infinite** | 0.16 × (0.15–0.18) **Infinite** | 0.14 × (0.13–0.15) **Infinite** |
| Descending: click to settled (lower is better) | 3291 ms (±141) | 3654 ms (±125) | 4155 ms (±134) | 599 ms (±26.8) | 0.18 × (0.17–0.19) **Infinite** | 0.16 × (0.15–0.18) **Infinite** | 0.14 × (0.13–0.15) **Infinite** |
| Ascending: main thread scripting (lower is better) | 2425 ms (±98.8) | 3543 ms (±96.9) | 4044 ms (±80.2) | 565 ms (±21.8) | 0.23 × (0.22–0.24) **Infinite** | 0.16 × (0.15–0.17) **Infinite** | 0.14 × (0.13–0.15) **Infinite** |
| Descending: main thread scripting (lower is better) | 3283 ms (±140) | 3641 ms (±125) | 4147 ms (±134) | 585 ms (±27.2) | 0.18 × (0.16–0.19) **Infinite** | 0.16 × (0.15–0.17) **Infinite** | 0.14 × (0.13–0.15) **Infinite** |

## scroll-jump - 1,000,000 rows

Programmatic jumps to 10 far-away scroll positions (like dragging the scrollbar thumb). Measured from setting scrollTop to the end of the first frame committed with the first and last visible rows showing the right content, at the right position.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Jump to rows painted (median of jumps) (lower is better) | 21.6 ms (±0.71) | 29.7 ms (±0.69) | 10.6 ms (±0.26) | 30.1 ms (±0.83) | 1.40 × (1.35–1.50) **MUI X** | 1.01 × (0.97–1.05) ≈ | 2.83 × (2.69–2.94) **TanStack** |
| Jump to rows painted (worst jump) (lower is better) | 44.1 ms (±0.99) | 64.2 ms (±1.00) | 31.3 ms (±2.27) | 46.7 ms (±0.96) | 1.06 × (1.03–1.11) **MUI X** | 0.73 × (0.70–0.75) **Infinite** | 1.49 × (1.37–1.63) **TanStack** |
| Jump to settled (median of jumps) (lower is better) | 21.6 ms (±0.71) | 29.7 ms (±0.69) | 10.6 ms (±0.26) | 30.1 ms (±0.83) | 1.40 × (1.35–1.50) **MUI X** | 1.01 × (0.97–1.05) ≈ | 2.83 × (2.69–2.94) **TanStack** |
| Main thread scripting (all jumps) (lower is better) | 146 ms (±4.11) | 206 ms (±3.00) | 72.6 ms (±2.22) | 189 ms (±4.99) | 1.30 × (1.23–1.35) **MUI X** | 0.92 × (0.89–0.96) **Infinite** | 2.61 × (2.44–2.72) **TanStack** |

## scroll-vertical - 1,000,000 rows

Wheel-scroll down 24000px at 8000px/s (Input.synthesizeScrollGesture - real input pipeline, same gesture for every grid). Frame outcomes come from Chrome's compositor (PipelineReporter): "partial" = frame shown without the main thread's update, "dropped" = no new frame. rAF frame intervals and Long Animation Frames come from the page.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Frames fully presented (higher is better) | 50.3 % (±0.00) | 50.1 % (±0.15) | 69.5 % (±21.7) | 61.9 % (±2.07) | 1.23 × (1.14–1.23) **Infinite** | 1.24 × (1.14–1.24) **Infinite** | 0.89 × (0.61–1.23) ≈ |
| Frames presented without main-thread update (lower is better) | 49.4 % (±0.00) | 49.6 % (±0.13) | 30.2 % (±21.5) | 38.1 % (±2.07) | 0.77 × (0.77–0.86) **Infinite** | 0.77 × (0.76–0.86) **Infinite** | +7.92 (-11.4 to +38.5) ≈ |
| Frames dropped (lower is better) | 0.28 % (±0.00) | 0.28 % (±0.25) | 0.28 % (±0.19) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | -0.28 (-0.38 to 0.00) ≈ |
| Main thread frame rate (rAF) (higher is better) | 60.0 fps (±0.00) | 60.0 fps (±0.29) | 60.0 fps (±0.00) | 56.8 fps (±1.47) | 0.95 × (0.94–1.00) **MUI X** | 0.95 × (0.94–1.00) **AG Grid** | 0.95 × (0.94–1.00) **TanStack** |
| p95 rAF frame interval (lower is better) | 16.8 ms (±0.04) | 16.7 ms (±0.05) | 16.8 ms (±0.05) | 16.8 ms (±0.04) | 1.00 × (1.00–1.01) ≈ | 1.01 × (1.00–1.01) ≈ | 1.00 × (0.99–1.01) ≈ |
| Worst rAF frame interval (lower is better) | 16.8 ms (±0.00) | 16.8 ms (±7.42) | 16.8 ms (±0.00) | 117 ms (±43.4) | 6.95 × (1.00–6.95) ≈ | 6.95 × (1.00–6.95) ≈ | 6.95 × (1.00–6.95) ≈ |
| rAF intervals > 25ms (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.49) | 0.00 % (±0.00) | 1.70 % (±0.87) | +1.70 (0.00 to +2.30) ≈ | +1.70 (0.00 to +2.30) ≈ | +1.70 (0.00 to +2.30) ≈ |
| Long animation frames: total blocking (lower is better) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Main thread: scripting (lower is better) | 493 ms (±9.35) | 666 ms (±18.8) | 312 ms (±22.8) | 669 ms (±8.02) | 1.36 × (1.31–1.38) **MUI X** | 1.00 × (0.97–1.05) ≈ | 2.14 × (2.03–2.40) **TanStack** |
| Main thread: layout (lower is better) | 54.6 ms (±0.80) | 89.5 ms (±3.03) | 71.8 ms (±3.22) | 87.3 ms (±2.01) | 1.60 × (1.55–1.65) **MUI X** | 0.98 × (0.93–1.02) ≈ | 1.22 × (1.12–1.27) **TanStack** |
| Main thread: style recalc (lower is better) | 79.8 ms (±1.07) | 369 ms (±6.24) | 34.9 ms (±2.60) | 218 ms (±5.46) | 2.73 × (2.63–2.81) **MUI X** | 0.59 × (0.57–0.61) **Infinite** | 6.24 × (5.45–6.58) **TanStack** |
| Main thread: all tasks (lower is better) | 1260 ms (±15.7) | 1664 ms (±35.2) | 851 ms (±25.8) | 1496 ms (±14.6) | 1.19 × (1.17–1.22) **MUI X** | 0.90 × (0.86–0.92) **Infinite** | 1.76 × (1.71–1.85) **TanStack** |

## scroll-horizontal - 1,000,000 rows

Wheel-scroll right/left over all columns, 4 sweeps at 4000px/s (Input.synthesizeScrollGesture - real input pipeline, same gesture for every grid). Frame outcomes come from Chrome's compositor (PipelineReporter): "partial" = frame shown without the main thread's update, "dropped" = no new frame. rAF frame intervals and Long Animation Frames come from the page.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Frames fully presented (higher is better) | 67.3 % (±5.85) | 100 % (±0.00) | 80.3 % (±8.82) | 89.2 % (±4.86) | 1.33 × (1.11–1.43) **Infinite** | 0.89 × (0.84–0.96) **AG Grid** | 1.11 × (0.89–1.19) ≈ |
| Frames presented without main-thread update (lower is better) | 31.6 % (±5.64) | 0.00 % (±0.00) | 19.0 % (±8.50) | 10.8 % (±4.86) | 0.34 × (0.13–0.57) **Infinite** | +10.8 (+4.14 to +16.1) **AG Grid** | -8.19 (-14.9 to +10.8) ≈ |
| Frames dropped (lower is better) | 1.17 % (±0.21) | 0.00 % (±0.00) | 0.70 % (±0.31) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ | -0.70 (-0.70 to 0.00) ≈ |
| Main thread frame rate (rAF) (higher is better) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ |
| p95 rAF frame interval (lower is better) | 16.7 ms (±0.04) | 16.8 ms (±0.05) | 16.8 ms (±0.04) | 16.7 ms (±0.04) | 1.00 × (0.99–1.01) ≈ | 0.99 × (0.99–1.00) ≈ | 0.99 × (0.99–1.00) ≈ |
| Worst rAF frame interval (lower is better) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ |
| rAF intervals > 25ms (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Long animation frames: total blocking (lower is better) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Main thread: scripting (lower is better) | 314 ms (±30.3) | 209 ms (±11.8) | 131 ms (±7.10) | 146 ms (±6.49) | 0.46 × (0.42–0.56) **Infinite** | 0.70 × (0.64–0.77) **Infinite** | 1.11 × (1.01–1.22) **TanStack** |
| Main thread: layout (lower is better) | 39.2 ms (±3.83) | 53.5 ms (±4.68) | 40.2 ms (±2.03) | 10.8 ms (±1.48) | 0.27 × (0.25–0.36) **Infinite** | 0.20 × (0.17–0.26) **Infinite** | 0.27 × (0.25–0.34) **Infinite** |
| Main thread: style recalc (lower is better) | 21.8 ms (±1.68) | 37.3 ms (±1.17) | 11.6 ms (±0.57) | 42.7 ms (±2.28) | 1.96 × (1.78–2.24) **MUI X** | 1.15 × (1.08–1.23) **AG Grid** | 3.67 × (3.35–3.95) **TanStack** |
| Main thread: all tasks (lower is better) | 674 ms (±46.8) | 495 ms (±34.6) | 354 ms (±16.2) | 456 ms (±24.4) | 0.68 × (0.63–0.77) **Infinite** | 0.92 × (0.82–1.02) ≈ | 1.29 × (1.18–1.42) **TanStack** |

## correctness-vertical - 1,000,000 rows

Same kind of vertical wheel gesture, faster (20000px/s). After every painted frame, samples points across the body and checks the cell there is the one that should be there for the current scroll position: "blank" = no cell, "wrong" = a cell for another row/column (stale content, or position lagging behind the scroll). This is the main thread's view of the frame; it reads layout, so it is never combined with the timing passes.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Blank samples (lower is better) | 0.00 % (±0.00) | 2.90 % (±1.54) | 2.78 % (±0.93) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Wrong/stale samples (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 60.5 % (±3.43) | +60.5 (+57.1 to +65.3) **MUI X** | +60.5 (+57.1 to +65.3) **AG Grid** | +60.5 (+57.1 to +65.3) **TanStack** |
| Frames with any blank/wrong sample (lower is better) | 0.00 % (±0.00) | 14.5 % (±7.72) | 13.9 % (±4.67) | 86.5 % (±1.54) | +86.5 (+85.5 to +89.5) **MUI X** | 5.97 × (4.20–60.6) **AG Grid** | 6.22 × (5.19–17.1) **TanStack** |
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
| Captured frames with blank rows (lower is better) | 0.00 % (±0.00) | 24.5 % (±1.67) | 4.62 % (±1.26) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Blank body area (avg over frames) (lower is better) | 0.00 % (±0.00) | 11.8 % (±1.31) | 2.29 % (±0.61) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Worst frame: blank rows (lower is better) | 0.00 rows (±0.00) | 18.0 rows (±0.00) | 14.0 rows (±3.44) | 0.00 rows (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Captured frames (higher is better) | 66.0 (±0.55) | 52.0 (±1.64) | 68.0 (±1.41) | 72.0 (±1.22) | 1.09 × (1.06–1.12) **Infinite** | 1.38 × (1.34–1.47) **Infinite** | 1.06 × (1.04–1.11) **Infinite** |

## updates-low - 1,000,000 rows

Live updates, low frequency. The grid shows the rows in the order of the data. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 523 ms (±17.6) | 138 ms (±5.00) | 474 ms (±8.95) | 373 ms (±21.2) | 0.71 × (0.62–0.72) **Infinite** | 2.70 × (2.37–2.82) **AG Grid** | 0.79 × (0.70–0.81) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 664 ms (±50.8) | 150 ms (±4.24) | 676 ms (±12.5) | 447 ms (±20.5) | 0.67 × (0.59–0.72) **Infinite** | 2.98 × (2.85–3.27) **AG Grid** | 0.66 × (0.64–0.71) **Infinite** |
| Update to settled (median of updates) (lower is better) | 523 ms (±17.6) | 138 ms (±5.00) | 474 ms (±8.95) | 373 ms (±21.2) | 0.71 × (0.62–0.72) **Infinite** | 2.70 × (2.37–2.82) **AG Grid** | 0.79 × (0.70–0.81) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 2.70 ms (±0.18) | 2.89 ms (±0.19) | 3.96 ms (±0.37) | 2.58 ms (±0.12) | 0.96 × (0.84–0.99) **Infinite** | 0.89 × (0.80–0.99) **Infinite** | 0.65 × (0.57–0.75) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 1.82 ms (±0.12) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.37 ms (±0.01) | 0.20 × (0.18–0.22) **Infinite** | +0.37 (+0.36 to +0.39) **AG Grid** | +0.37 (+0.36 to +0.39) **TanStack** |
| Main thread: all tasks (all updates) (lower is better) | 2741 ms (±153) | 844 ms (±21.6) | 2608 ms (±21.7) | 1952 ms (±100) | 0.71 × (0.61–0.72) **Infinite** | 2.31 × (2.10–2.42) **AG Grid** | 0.75 × (0.68–0.76) **Infinite** |

## updates-low-sorted - 1,000,000 rows

Live updates, low frequency. The grid shows sorted by salary, highest first - the updates change the salaries, so rows move. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 2307 ms (±92.4) | 4280 ms (±110) | 4363 ms (±256) | 536 ms (±11.3) | 0.23 × (0.22–0.24) **Infinite** | 0.13 × (0.12–0.13) **Infinite** | 0.12 × (0.12–0.14) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 2724 ms (±96.4) | 4397 ms (±134) | 4872 ms (±215) | 667 ms (±33.5) | 0.24 × (0.23–0.26) **Infinite** | 0.15 × (0.14–0.16) **Infinite** | 0.14 × (0.13–0.15) **Infinite** |
| Update to settled (median of updates) (lower is better) | 2307 ms (±92.4) | 4280 ms (±110) | 4363 ms (±256) | 536 ms (±11.3) | 0.23 × (0.22–0.24) **Infinite** | 0.13 × (0.12–0.13) **Infinite** | 0.12 × (0.12–0.14) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 5.75 ms (±0.48) | 4.30 ms (±0.08) | 7.52 ms (±0.44) | 9.66 ms (±0.55) | 1.68 × (1.52–1.98) **MUI X** | 2.25 × (2.03–2.37) **AG Grid** | 1.29 × (1.15–1.39) **TanStack** |
| Main thread: style recalc (all updates) (lower is better) | 12.2 ms (±0.95) | 12.6 ms (±2.52) | 5.78 ms (±0.47) | 0.38 ms (±0.05) | 0.03 × (0.03–0.04) **Infinite** | 0.03 × (0.02–0.04) **Infinite** | 0.06 × (0.06–0.09) **Infinite** |
| Main thread: all tasks (all updates) (lower is better) | 11930 ms (±466) | 21715 ms (±499) | 23292 ms (±1056) | 2814 ms (±70.0) | 0.24 × (0.22–0.25) **Infinite** | 0.13 × (0.12–0.14) **Infinite** | 0.12 × (0.12–0.13) **Infinite** |

## updates-low-filtered - 1,000,000 rows

Live updates, low frequency. The grid shows filtered to a salary of at least 115,000 (about half of the rows) - the updates change the salaries, so rows go in and out of the filter. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 680 ms (±9.16) | 267 ms (±4.28) | 1530 ms (±17.9) | 277 ms (±7.68) | 0.41 × (0.40–0.43) **Infinite** | 1.04 × (1.01–1.09) **AG Grid** | 0.18 × (0.18–0.19) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 812 ms (±6.84) | 301 ms (±6.61) | 1850 ms (±30.3) | 344 ms (±11.3) | 0.42 × (0.42–0.45) **Infinite** | 1.15 × (1.12–1.24) **AG Grid** | 0.19 × (0.18–0.20) **Infinite** |
| Update to settled (median of updates) (lower is better) | 680 ms (±9.16) | 267 ms (±4.28) | 1530 ms (±17.9) | 277 ms (±8.49) | 0.41 × (0.40–0.43) **Infinite** | 1.04 × (1.01–1.09) **AG Grid** | 0.18 × (0.18–0.19) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 3.92 ms (±0.04) | 4.50 ms (±0.15) | 4.06 ms (±0.29) | 4.00 ms (±0.55) | 1.02 × (0.98–1.30) ≈ | 0.89 × (0.85–1.13) ≈ | 0.98 × (0.90–1.27) ≈ |
| Main thread: style recalc (all updates) (lower is better) | 3.17 ms (±0.09) | 1.85 ms (±0.09) | 1.13 ms (±0.15) | 0.53 ms (±0.03) | 0.17 × (0.15–0.18) **Infinite** | 0.28 × (0.25–0.31) **Infinite** | 0.46 × (0.37–0.50) **Infinite** |
| Main thread: all tasks (all updates) (lower is better) | 3526 ms (±39.9) | 1446 ms (±21.7) | 7514 ms (±127) | 1466 ms (±22.2) | 0.42 × (0.41–0.43) **Infinite** | 1.01 × (0.99–1.04) ≈ | 0.20 × (0.19–0.20) **Infinite** |

## updates-low-grouped - 1,000,000 rows

Live updates, low frequency. The grid shows grouped by department (10 collapsed groups), with the sum of the salaries of each group - the updates change the salaries, so the sums change. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | Infinite median (sd) | Infinite vs TanStack |
|---|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 1865 ms (±36.1) | 808 ms (±9.78) | 0.43 × (0.42–0.45) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 2639 ms (±60.2) | 991 ms (±12.1) | 0.38 × (0.36–0.39) **Infinite** |
| Update to settled (median of updates) (lower is better) | 1865 ms (±36.1) | 808 ms (±9.78) | 0.43 × (0.42–0.45) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 2.14 ms (±0.20) | 1.46 ms (±0.10) | 0.68 × (0.62–0.83) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 0.00 ms (±0.00) | 0.47 ms (±0.01) | +0.47 (+0.47 to +0.50) **TanStack** |
| Main thread: all tasks (all updates) (lower is better) | 10300 ms (±94.0) | 4214 ms (±53.1) | 0.41 × (0.40–0.42) **Infinite** |

## updates-high - 1,000,000 rows

Live updates, high frequency. The grid shows the rows in the order of the data. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 1149 ms (±153) | 189 ms (±32.8) | 809 ms (±44.0) | 603 ms (±121) | 0.53 × (0.34–0.61) **Infinite** | 3.19 × (2.09–4.16) **AG Grid** | 0.75 × (0.49–0.87) **Infinite** |
| Update delay, p95 (lower is better) | 650 ms (±26.9) | 127 ms (±3.06) | 630 ms (±13.8) | 372 ms (±25.7) | 0.57 × (0.51–0.63) **Infinite** | 2.93 × (2.69–3.22) **AG Grid** | 0.59 × (0.54–0.65) **Infinite** |
| Frames committed per second (higher is better) | 2.53 fps (±0.07) | 7.51 fps (±0.12) | 1.88 fps (±0.02) | 4.49 fps (±0.32) | 1.77 × (1.62–1.98) **Infinite** | 0.60 × (0.55–0.67) **AG Grid** | 2.39 × (2.19–2.67) **Infinite** |
| Gap between frames, p95 (lower is better) | 756 ms (±25.6) | 169 ms (±2.41) | 757 ms (±12.5) | 437 ms (±21.0) | 0.58 × (0.54–0.63) **Infinite** | 2.58 × (2.42–2.78) **AG Grid** | 0.58 × (0.54–0.61) **Infinite** |
| Longest gap between frames (lower is better) | 784 ms (±25.7) | 258 ms (±7.83) | 809 ms (±17.4) | 497 ms (±38.2) | 0.63 × (0.60–0.76) **Infinite** | 1.93 × (1.78–2.21) **AG Grid** | 0.61 × (0.58–0.70) **Infinite** |
| Long tasks: total blocking time (lower is better) | 4513 ms (±150) | 2439 ms (±36.3) | 4313 ms (±46.5) | 3864 ms (±127) | 0.86 × (0.81–0.89) **Infinite** | 1.58 × (1.52–1.67) **AG Grid** | 0.90 × (0.86–0.94) **Infinite** |
| Main thread: layout (lower is better) | 2.53 ms (±0.09) | 16.9 ms (±0.47) | 6.54 ms (±0.14) | 5.69 ms (±0.28) | 2.25 × (2.09–2.42) **MUI X** | 0.34 × (0.31–0.36) **Infinite** | 0.87 × (0.82–0.92) **Infinite** |
| Main thread: style recalc (lower is better) | 1.78 ms (±0.09) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.41 ms (±0.05) | 0.23 × (0.20–0.27) **Infinite** | +0.41 (+0.37 to +0.48) **AG Grid** | +0.41 (+0.37 to +0.48) **TanStack** |
| Main thread: all tasks (lower is better) | 5130 ms (±153) | 4149 ms (±33.0) | 4805 ms (±42.4) | 4584 ms (±117) | 0.89 × (0.84–0.92) **Infinite** | 1.10 × (1.06–1.13) **AG Grid** | 0.95 × (0.91–0.97) **Infinite** |

## updates-high-sorted - 1,000,000 rows

Live updates, high frequency. The grid shows sorted by salary, highest first - the updates change the salaries, so rows move. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 3522 ms (±314) | 4943 ms (±95.6) | 5758 ms (±304) | 976 ms (±126) | 0.28 × (0.23–0.33) **Infinite** | 0.20 × (0.17–0.24) **Infinite** | 0.17 × (0.14–0.20) **Infinite** |
| Update delay, p95 (lower is better) | 2459 ms (±150) | 4000 ms (±50.6) | 4843 ms (±367) | 652 ms (±52.7) | 0.26 × (0.22–0.28) **Infinite** | 0.16 × (0.14–0.17) **Infinite** | 0.13 × (0.11–0.15) **Infinite** |
| Frames committed per second (higher is better) | 0.53 fps (±0.02) | 0.22 fps (±0.00) | 0.21 fps (±0.01) | 2.38 fps (±0.11) | 4.47 × (4.16–4.84) **Infinite** | 10.6 × (9.90–11.1) **Infinite** | 11.6 × (10.8–12.2) **Infinite** |
| Gap between frames, p95 (lower is better) | 2646 ms (±140) | 8379 ms (±90.8) | 5072 ms (±250) | 775 ms (±27.0) | 0.29 × (0.26–0.30) **Infinite** | 0.09 × (0.09–0.09) **Infinite** | 0.15 × (0.14–0.16) **Infinite** |
| Longest gap between frames (lower is better) | 2673 ms (±151) | 8814 ms (±95.6) | 5094 ms (±262) | 815 ms (±27.9) | 0.30 × (0.27–0.32) **Infinite** | 0.09 × (0.09–0.10) **Infinite** | 0.16 × (0.15–0.17) **Infinite** |
| Long tasks: total blocking time (lower is better) | 7239 ms (±314) | 8714 ms (±95.6) | 9621 ms (±304) | 4482 ms (±126) | 0.62 × (0.58–0.65) **Infinite** | 0.51 × (0.50–0.54) **Infinite** | 0.47 × (0.45–0.50) **Infinite** |
| Main thread: layout (lower is better) | 2.89 ms (±0.20) | 1.67 ms (±0.03) | 3.57 ms (±0.52) | 14.0 ms (±2.59) | 4.84 × (4.28–6.67) **MUI X** | 8.38 × (7.73–11.6) **AG Grid** | 3.91 × (3.10–5.40) **TanStack** |
| Main thread: style recalc (lower is better) | 5.08 ms (±0.44) | 5.16 ms (±0.02) | 2.48 ms (±0.44) | 0.29 ms (±0.07) | 0.06 × (0.05–0.09) **Infinite** | 0.06 × (0.05–0.09) **Infinite** | 0.12 × (0.10–0.19) **Infinite** |
| Main thread: all tasks (lower is better) | 7503 ms (±314) | 9164 ms (±96.3) | 9740 ms (±304) | 4964 ms (±125) | 0.66 × (0.62–0.69) **Infinite** | 0.54 × (0.53–0.56) **Infinite** | 0.51 × (0.49–0.54) **Infinite** |

## updates-high-filtered - 1,000,000 rows

Live updates, high frequency. The grid shows filtered to a salary of at least 115,000 (about half of the rows) - the updates change the salaries, so rows go in and out of the filter. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 960 ms (±122) | 324 ms (±59.1) | 1832 ms (±84.9) | 450 ms (±49.6) | 0.47 × (0.37–0.53) **Infinite** | 1.39 × (1.02–1.69) **AG Grid** | 0.25 × (0.21–0.28) **Infinite** |
| Update delay, p95 (lower is better) | 695 ms (±5.69) | 255 ms (±5.48) | 1635 ms (±50.8) | 280 ms (±4.96) | 0.40 × (0.40–0.42) **Infinite** | 1.10 × (1.06–1.13) **AG Grid** | 0.17 × (0.16–0.18) **Infinite** |
| Frames committed per second (higher is better) | 2.02 fps (±0.05) | 3.72 fps (±0.05) | 0.69 fps (±0.01) | 5.87 fps (±0.20) | 2.90 × (2.78–3.05) **Infinite** | 1.58 × (1.51–1.65) **Infinite** | 8.53 × (8.17–8.91) **Infinite** |
| Gap between frames, p95 (lower is better) | 773 ms (±40.5) | 368 ms (±7.73) | 1798 ms (±48.6) | 334 ms (±3.48) | 0.43 × (0.39–0.44) **Infinite** | 0.91 × (0.89–0.95) **Infinite** | 0.19 × (0.18–0.19) **Infinite** |
| Longest gap between frames (lower is better) | 778 ms (±70.7) | 633 ms (±9.94) | 1839 ms (±56.0) | 411 ms (±19.7) | 0.53 × (0.44–0.55) **Infinite** | 0.65 × (0.60–0.68) **Infinite** | 0.22 × (0.20–0.23) **Infinite** |
| Long tasks: total blocking time (lower is better) | 4455 ms (±122) | 3351 ms (±59.2) | 5595 ms (±80.4) | 3560 ms (±55.5) | 0.80 × (0.75–0.82) **Infinite** | 1.06 × (1.03–1.09) **AG Grid** | 0.64 × (0.62–0.66) **Infinite** |
| Main thread: layout (lower is better) | 4.62 ms (±0.37) | 9.83 ms (±0.32) | 3.18 ms (±0.17) | 9.53 ms (±0.38) | 2.06 × (1.78–2.19) **MUI X** | 0.97 × (0.92–1.04) ≈ | 3.00 × (2.82–3.28) **TanStack** |
| Main thread: style recalc (lower is better) | 3.50 ms (±0.48) | 2.98 ms (±0.14) | 0.91 ms (±0.01) | 1.00 ms (±0.02) | 0.29 × (0.22–0.30) **Infinite** | 0.34 × (0.31–0.34) **Infinite** | 1.10 × (1.05–1.14) **TanStack** |
| Main thread: all tasks (lower is better) | 5189 ms (±33.7) | 4285 ms (±59.2) | 5814 ms (±84.9) | 4432 ms (±48.2) | 0.85 × (0.84–0.87) **Infinite** | 1.03 × (1.01–1.05) **AG Grid** | 0.76 × (0.74–0.78) **Infinite** |

## updates-high-grouped - 1,000,000 rows

Live updates, high frequency. The grid shows grouped by department (10 collapsed groups), with the sum of the salaries of each group - the updates change the salaries, so the sums change. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | Infinite median (sd) | Infinite vs TanStack |
|---|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 1923 ms (±733) | 1617 ms (±69.3) | 0.84 × (0.45–0.86) **Infinite** |
| Update delay, p95 (lower is better) | 1935 ms (±75.9) | 829 ms (±7.33) | 0.43 × (0.41–0.45) **Infinite** |
| Frames committed per second (higher is better) | 0.51 fps (±0.01) | 1.63 fps (±0.16) | 3.21 × (2.80–3.60) **Infinite** |
| Gap between frames, p95 (lower is better) | 2128 ms (±72.6) | 1111 ms (±30.3) | 0.52 × (0.49–0.54) **Infinite** |
| Longest gap between frames (lower is better) | 2157 ms (±76.3) | 1181 ms (±50.1) | 0.55 × (0.51–0.58) **Infinite** |
| Long tasks: total blocking time (lower is better) | 5744 ms (±710) | 5261 ms (±71.2) | 0.92 × (0.72–0.92) **Infinite** |
| Main thread: layout (lower is better) | 1.28 ms (±0.14) | 1.70 ms (±0.13) | 1.32 × (1.09–1.48) **TanStack** |
| Main thread: style recalc (lower is better) | 0.00 ms (±0.00) | 0.36 ms (±0.02) | +0.36 (+0.35 to +0.40) **TanStack** |
| Main thread: all tasks (lower is better) | 5904 ms (±733) | 5599 ms (±68.1) | 0.95 × (0.74–0.95) **Infinite** |
