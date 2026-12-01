# MUI X Data Grid vs AG Grid vs TanStack Table vs Infinite Table — benchmark report

- Run: `ci` · 2026-12-01T02:37:09.039Z
- MUI X Data Grid 9.18.0 · AG Grid 36.3.0 · TanStack Table 9.3.1 · Infinite Table 11.0.2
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
| Time to first rows painted (lower is better) | 624 ms (±31.0) | 727 ms (±16.9) | 584 ms (±3.24) | 433 ms (±13.9) | 0.69 × (0.65–0.75) **Infinite** | 0.60 × (0.57–0.63) **Infinite** | 0.74 × (0.73–0.79) **Infinite** |
| Time until settled (lower is better) | 624 ms (±31.0) | 829 ms (±16.9) | 584 ms (±3.24) | 433 ms (±13.9) | 0.69 × (0.65–0.75) **Infinite** | 0.52 × (0.50–0.55) **Infinite** | 0.74 × (0.73–0.79) **Infinite** |
| Main thread: scripting (lower is better) | 612 ms (±30.9) | 704 ms (±16.2) | 576 ms (±3.14) | 409 ms (±14.3) | 0.67 × (0.62–0.73) **Infinite** | 0.58 × (0.56–0.62) **Infinite** | 0.71 × (0.70–0.76) **Infinite** |
| Main thread: layout (lower is better) | 4.31 ms (±0.15) | 6.66 ms (±1.02) | 3.92 ms (±0.12) | 4.52 ms (±0.11) | 1.05 × (0.99–1.10) ≈ | 0.68 × (0.51–0.73) **Infinite** | 1.15 × (1.12–1.22) **TanStack** |
| Main thread: style recalc (lower is better) | 4.11 ms (±0.04) | 10.2 ms (±0.20) | 1.48 ms (±0.20) | 8.45 ms (±0.26) | 2.06 × (2.02–2.20) **MUI X** | 0.82 × (0.80–0.88) **Infinite** | 5.71 × (4.87–6.67) **TanStack** |
| Main thread: all tasks (lower is better) | 627 ms (±31.2) | 733 ms (±16.8) | 586 ms (±3.30) | 466 ms (±21.4) | 0.74 × (0.69–0.83) **Infinite** | 0.64 × (0.61–0.68) **Infinite** | 0.79 × (0.78–0.85) **Infinite** |
| JS heap retained by grid (lower is better) | 150 MB (±0.00) | 213 MB (±0.00) | 287 MB (±0.00) | 90.6 MB (±0.00) | 0.60 × (0.60–0.60) **Infinite** | 0.42 × (0.42–0.42) **Infinite** | 0.32 × (0.32–0.32) **Infinite** |
| DOM elements in grid (lower is better) | 529 (±0.00) | 637 (±0.00) | 352 (±0.00) | 609 (±0.00) | 1.15 × (1.15–1.15) **MUI X** | 0.96 × (0.96–0.96) **Infinite** | 1.73 × (1.73–1.73) **TanStack** |

## sort-string - 1,000,000 rows

Click the "code" column header (string column, unique-ish values) - first click sorts ascending (cold), second click descending. Measured from pointerdown to the end of the first frame committed with all visible rows sorted (and each row consistent: its cells belong to the same data row).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Ascending: click to sorted rows painted (lower is better) | 3558 ms (±152) | 3239 ms (±152) | 4125 ms (±60.3) | 1377 ms (±36.9) | 0.39 × (0.37–0.42) **Infinite** | 0.43 × (0.41–0.47) **Infinite** | 0.33 × (0.33–0.35) **Infinite** |
| Ascending: click to settled (lower is better) | 3558 ms (±152) | 3239 ms (±152) | 4125 ms (±60.3) | 1396 ms (±33.6) | 0.39 × (0.38–0.43) **Infinite** | 0.43 × (0.42–0.47) **Infinite** | 0.34 × (0.33–0.35) **Infinite** |
| Descending: click to sorted rows painted (lower is better) | 3518 ms (±176) | 3208 ms (±135) | 3991 ms (±54.8) | 1479 ms (±34.2) | 0.42 × (0.39–0.44) **Infinite** | 0.46 × (0.44–0.49) **Infinite** | 0.37 × (0.35–0.38) **Infinite** |
| Descending: click to settled (lower is better) | 3518 ms (±176) | 3208 ms (±135) | 3991 ms (±54.8) | 1479 ms (±34.2) | 0.42 × (0.39–0.44) **Infinite** | 0.46 × (0.44–0.49) **Infinite** | 0.37 × (0.35–0.38) **Infinite** |
| Ascending: main thread scripting (lower is better) | 3547 ms (±152) | 3227 ms (±152) | 4117 ms (±60.1) | 1365 ms (±37.2) | 0.38 × (0.37–0.42) **Infinite** | 0.42 × (0.41–0.47) **Infinite** | 0.33 × (0.32–0.35) **Infinite** |
| Descending: main thread scripting (lower is better) | 3509 ms (±176) | 3195 ms (±134) | 3982 ms (±54.4) | 1464 ms (±34.0) | 0.42 × (0.39–0.44) **Infinite** | 0.46 × (0.44–0.49) **Infinite** | 0.37 × (0.35–0.37) **Infinite** |

## sort-number - 1,000,000 rows

Click the "salary" column header (number column, unique-ish values) - first click sorts ascending (cold), second click descending. Measured from pointerdown to the end of the first frame committed with all visible rows sorted (and each row consistent: its cells belong to the same data row).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Ascending: click to sorted rows painted (lower is better) | 1917 ms (±55.7) | 2847 ms (±128) | 3268 ms (±201) | 506 ms (±22.5) | 0.26 × (0.25–0.28) **Infinite** | 0.18 × (0.16–0.19) **Infinite** | 0.15 × (0.14–0.16) **Infinite** |
| Ascending: click to settled (lower is better) | 1917 ms (±55.7) | 2847 ms (±128) | 3268 ms (±201) | 512 ms (±21.4) | 0.27 × (0.25–0.29) **Infinite** | 0.18 × (0.16–0.19) **Infinite** | 0.16 × (0.14–0.17) **Infinite** |
| Descending: click to sorted rows painted (lower is better) | 2440 ms (±71.8) | 3030 ms (±99.9) | 3257 ms (±195) | 502 ms (±42.4) | 0.21 × (0.19–0.24) **Infinite** | 0.17 × (0.16–0.19) **Infinite** | 0.15 × (0.14–0.18) **Infinite** |
| Descending: click to settled (lower is better) | 2440 ms (±71.8) | 3030 ms (±99.9) | 3257 ms (±195) | 502 ms (±42.4) | 0.21 × (0.19–0.24) **Infinite** | 0.17 × (0.16–0.19) **Infinite** | 0.15 × (0.14–0.18) **Infinite** |
| Ascending: main thread scripting (lower is better) | 1906 ms (±55.5) | 2831 ms (±130) | 3260 ms (±201) | 493 ms (±22.0) | 0.26 × (0.24–0.28) **Infinite** | 0.17 × (0.16–0.18) **Infinite** | 0.15 × (0.13–0.16) **Infinite** |
| Descending: main thread scripting (lower is better) | 2432 ms (±72.2) | 3018 ms (±99.8) | 3250 ms (±194) | 487 ms (±42.3) | 0.20 × (0.19–0.23) **Infinite** | 0.16 × (0.15–0.19) **Infinite** | 0.15 × (0.13–0.17) **Infinite** |

## scroll-jump - 1,000,000 rows

Programmatic jumps to 10 far-away scroll positions (like dragging the scrollbar thumb). Measured from setting scrollTop to the end of the first frame committed with the first and last visible rows showing the right content, at the right position.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Jump to rows painted (median of jumps) (lower is better) | 21.4 ms (±0.68) | 30.1 ms (±0.70) | 10.5 ms (±0.40) | 30.0 ms (±0.58) | 1.40 × (1.34–1.48) **MUI X** | 1.00 × (0.97–1.04) ≈ | 2.86 × (2.65–2.94) **TanStack** |
| Jump to rows painted (worst jump) (lower is better) | 42.9 ms (±1.04) | 66.5 ms (±1.65) | 30.4 ms (±3.04) | 45.3 ms (±1.99) | 1.06 × (0.99–1.12) ≈ | 0.68 × (0.64–0.72) **Infinite** | 1.49 × (1.25–1.59) **TanStack** |
| Jump to settled (median of jumps) (lower is better) | 21.4 ms (±0.68) | 30.1 ms (±0.70) | 10.5 ms (±0.40) | 30.0 ms (±0.58) | 1.40 × (1.34–1.48) **MUI X** | 1.00 × (0.97–1.04) ≈ | 2.86 × (2.65–2.94) **TanStack** |
| Main thread scripting (all jumps) (lower is better) | 144 ms (±3.56) | 209 ms (±5.27) | 70.2 ms (±4.43) | 183 ms (±2.50) | 1.27 × (1.23–1.33) **MUI X** | 0.87 × (0.86–0.93) **Infinite** | 2.61 × (2.34–2.75) **TanStack** |

## scroll-vertical - 1,000,000 rows

Wheel-scroll down 24000px at 8000px/s (Input.synthesizeScrollGesture - real input pipeline, same gesture for every grid). Frame outcomes come from Chrome's compositor (PipelineReporter): "partial" = frame shown without the main thread's update, "dropped" = no new frame. rAF frame intervals and Long Animation Frames come from the page.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Frames fully presented (higher is better) | 50.3 % (±0.00) | 50.1 % (±0.06) | 72.6 % (±24.9) | 61.8 % (±0.55) | 1.23 × (1.21–1.23) **Infinite** | 1.23 × (1.21–1.24) **Infinite** | 0.85 × (0.61–1.23) ≈ |
| Frames presented without main-thread update (lower is better) | 49.5 % (±0.00) | 49.6 % (±0.06) | 27.0 % (±24.7) | 38.2 % (±0.55) | 0.77 × (0.77–0.79) **Infinite** | 0.77 × (0.76–0.79) **Infinite** | +11.2 (-11.5 to +38.8) ≈ |
| Frames dropped (lower is better) | 0.27 % (±0.00) | 0.28 % (±0.13) | 0.27 % (±0.18) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | -0.27 (-0.40 to 0.00) ≈ |
| Main thread frame rate (rAF) (higher is better) | 60.0 fps (±0.00) | 60.0 fps (±0.14) | 60.0 fps (±0.00) | 57.1 fps (±0.68) | 0.95 × (0.95–0.97) **MUI X** | 0.95 × (0.95–0.97) **AG Grid** | 0.95 × (0.95–0.97) **TanStack** |
| p95 rAF frame interval (lower is better) | 16.7 ms (±0.05) | 16.8 ms (±0.05) | 16.7 ms (±0.05) | 16.8 ms (±0.00) | 1.01 × (1.00–1.01) ≈ | 1.00 × (1.00–1.01) ≈ | 1.01 × (1.00–1.01) ≈ |
| Worst rAF frame interval (lower is better) | 16.8 ms (±0.00) | 16.8 ms (±7.42) | 16.8 ms (±0.00) | 100 ms (±25.3) | 5.95 × (2.98–6.95) **MUI X** | 5.95 × (2.98–6.95) **AG Grid** | 5.95 × (2.98–6.95) **TanStack** |
| rAF intervals > 25ms (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.24) | 0.00 % (±0.00) | 1.71 % (±0.30) | +1.71 (+1.69 to +2.29) **MUI X** | +1.71 (+1.17 to +2.29) **AG Grid** | +1.71 (+1.69 to +2.29) **TanStack** |
| Long animation frames: total blocking (lower is better) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Main thread: scripting (lower is better) | 482 ms (±34.1) | 654 ms (±27.2) | 296 ms (±19.7) | 661 ms (±17.9) | 1.37 × (1.23–1.50) **MUI X** | 1.01 × (0.94–1.06) ≈ | 2.23 × (2.08–2.51) **TanStack** |
| Main thread: layout (lower is better) | 53.7 ms (±3.74) | 88.8 ms (±2.64) | 70.4 ms (±3.70) | 83.3 ms (±4.50) | 1.55 × (1.36–1.70) **MUI X** | 0.94 × (0.89–1.03) ≈ | 1.18 × (1.08–1.30) **TanStack** |
| Main thread: style recalc (lower is better) | 79.3 ms (±2.18) | 373 ms (±3.42) | 34.5 ms (±1.47) | 216 ms (±9.75) | 2.73 × (2.55–2.89) **MUI X** | 0.58 × (0.54–0.61) **Infinite** | 6.27 × (5.86–6.70) **TanStack** |
| Main thread: all tasks (lower is better) | 1232 ms (±50.1) | 1659 ms (±50.5) | 844 ms (±29.2) | 1446 ms (±34.4) | 1.17 × (1.10–1.26) **MUI X** | 0.87 × (0.84–0.93) **Infinite** | 1.71 × (1.68–1.84) **TanStack** |

## scroll-horizontal - 1,000,000 rows

Wheel-scroll right/left over all columns, 4 sweeps at 4000px/s (Input.synthesizeScrollGesture - real input pipeline, same gesture for every grid). Frame outcomes come from Chrome's compositor (PipelineReporter): "partial" = frame shown without the main thread's update, "dropped" = no new frame. rAF frame intervals and Long Animation Frames come from the page.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Frames fully presented (higher is better) | 67.3 % (±7.14) | 100 % (±0.00) | 80.3 % (±10.8) | 89.6 % (±3.51) | 1.33 × (1.11–1.44) **Infinite** | 0.90 × (0.88–0.97) **AG Grid** | 1.12 × (0.89–1.20) ≈ |
| Frames presented without main-thread update (lower is better) | 31.6 % (±6.88) | 0.00 % (±0.00) | 19.0 % (±10.4) | 10.4 % (±3.51) | 0.33 × (0.11–0.58) **Infinite** | +10.4 (+3.42 to +12.5) **AG Grid** | -8.60 (-15.6 to +11.0) ≈ |
| Frames dropped (lower is better) | 1.17 % (±0.25) | 0.00 % (±0.00) | 0.70 % (±0.39) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ | -0.70 (-0.70 to 0.00) ≈ |
| Main thread frame rate (rAF) (higher is better) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ |
| p95 rAF frame interval (lower is better) | 16.7 ms (±0.05) | 16.8 ms (±0.05) | 16.7 ms (±0.04) | 16.7 ms (±0.04) | 1.00 × (0.99–1.01) ≈ | 0.99 × (0.99–1.00) ≈ | 1.00 × (0.99–1.01) ≈ |
| Worst rAF frame interval (lower is better) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ |
| rAF intervals > 25ms (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Long animation frames: total blocking (lower is better) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Main thread: scripting (lower is better) | 276 ms (±7.81) | 189 ms (±3.52) | 116 ms (±8.11) | 142 ms (±4.50) | 0.51 × (0.49–0.54) **Infinite** | 0.75 × (0.71–0.78) **Infinite** | 1.22 × (1.08–1.28) **TanStack** |
| Main thread: layout (lower is better) | 35.1 ms (±1.46) | 48.2 ms (±0.87) | 34.2 ms (±2.00) | 9.93 ms (±0.76) | 0.28 × (0.25–0.31) **Infinite** | 0.21 × (0.18–0.22) **Infinite** | 0.29 × (0.25–0.31) **Infinite** |
| Main thread: style recalc (lower is better) | 19.8 ms (±1.11) | 34.9 ms (±0.42) | 10.1 ms (±0.54) | 39.2 ms (±1.95) | 1.98 × (1.79–2.12) **MUI X** | 1.12 × (1.05–1.20) **AG Grid** | 3.87 × (3.47–4.14) **TanStack** |
| Main thread: all tasks (lower is better) | 613 ms (±13.1) | 449 ms (±8.25) | 321 ms (±15.3) | 437 ms (±10.2) | 0.71 × (0.68–0.73) **Infinite** | 0.97 × (0.93–1.01) ≈ | 1.36 × (1.25–1.42) **TanStack** |

## correctness-vertical - 1,000,000 rows

Same kind of vertical wheel gesture, faster (20000px/s). After every painted frame, samples points across the body and checks the cell there is the one that should be there for the current scroll position: "blank" = no cell, "wrong" = a cell for another row/column (stale content, or position lagging behind the scroll). This is the main thread's view of the frame; it reads layout, so it is never combined with the timing passes.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Blank samples (lower is better) | 0.00 % (±0.00) | 2.25 % (±0.32) | 3.29 % (±0.60) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Wrong/stale samples (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 54.0 % (±5.51) | +54.0 (+53.0 to +64.8) **MUI X** | +54.0 (+53.0 to +64.8) **AG Grid** | +54.0 (+53.0 to +64.8) **TanStack** |
| Frames with any blank/wrong sample (lower is better) | 0.00 % (±0.00) | 11.3 % (±1.60) | 16.5 % (±3.02) | 88.0 % (±1.08) | +88.0 (+86.4 to +88.7) **MUI X** | 7.81 × (6.94–10.3) **AG Grid** | 5.35 × (4.90–8.69) **TanStack** |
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
| Captured frames with blank rows (lower is better) | 0.00 % (±0.00) | 26.0 % (±5.22) | 6.25 % (±2.49) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Blank body area (avg over frames) (lower is better) | 0.00 % (±0.00) | 10.7 % (±1.57) | 1.49 % (±0.79) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Worst frame: blank rows (lower is better) | 0.00 rows (±0.00) | 18.0 rows (±0.00) | 9.00 rows (±2.28) | 0.00 rows (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Captured frames (higher is better) | 66.0 (±1.30) | 52.0 (±1.48) | 67.0 (±1.82) | 70.0 (±1.30) | 1.06 × (1.03–1.11) **Infinite** | 1.35 × (1.30–1.40) **Infinite** | 1.04 × (1.03–1.11) **Infinite** |

## updates-low - 1,000,000 rows

Live updates, low frequency. The grid shows the rows in the order of the data. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 553 ms (±17.3) | 140 ms (±4.05) | 474 ms (±9.64) | 392 ms (±26.5) | 0.71 × (0.65–0.78) **Infinite** | 2.79 × (2.57–3.05) **AG Grid** | 0.83 × (0.76–0.89) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 665 ms (±25.1) | 150 ms (±5.53) | 663 ms (±11.5) | 437 ms (±11.5) | 0.66 × (0.61–0.69) **Infinite** | 2.91 × (2.77–3.08) **AG Grid** | 0.66 × (0.64–0.69) **Infinite** |
| Update to settled (median of updates) (lower is better) | 553 ms (±17.3) | 140 ms (±4.05) | 474 ms (±9.64) | 392 ms (±26.5) | 0.71 × (0.65–0.78) **Infinite** | 2.79 × (2.57–3.05) **AG Grid** | 0.83 × (0.76–0.89) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 3.20 ms (±1.59) | 2.83 ms (±0.11) | 3.92 ms (±0.32) | 2.67 ms (±0.14) | 0.84 × (0.41–1.02) ≈ | 0.94 × (0.88–1.02) ≈ | 0.68 × (0.59–0.73) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 1.95 ms (±0.06) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.37 ms (±0.02) | 0.19 × (0.18–0.21) **Infinite** | +0.37 (+0.36 to +0.41) **AG Grid** | +0.37 (+0.36 to +0.41) **TanStack** |
| Main thread: all tasks (all updates) (lower is better) | 2855 ms (±78.1) | 845 ms (±23.9) | 2631 ms (±28.2) | 1974 ms (±63.8) | 0.69 × (0.66–0.72) **Infinite** | 2.34 × (2.23–2.48) **AG Grid** | 0.75 × (0.72–0.78) **Infinite** |

## updates-low-sorted - 1,000,000 rows

Live updates, low frequency. The grid shows sorted by salary, highest first - the updates change the salaries, so rows move. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 2393 ms (±59.4) | 4219 ms (±173) | 4517 ms (±212) | 555 ms (±42.3) | 0.23 × (0.21–0.26) **Infinite** | 0.13 × (0.12–0.15) **Infinite** | 0.12 × (0.11–0.14) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 2723 ms (±53.9) | 4466 ms (±165) | 4851 ms (±351) | 709 ms (±42.9) | 0.26 × (0.23–0.27) **Infinite** | 0.16 × (0.14–0.17) **Infinite** | 0.15 × (0.13–0.16) **Infinite** |
| Update to settled (median of updates) (lower is better) | 2393 ms (±59.4) | 4219 ms (±173) | 4517 ms (±212) | 555 ms (±42.3) | 0.23 × (0.21–0.26) **Infinite** | 0.13 × (0.12–0.15) **Infinite** | 0.12 × (0.11–0.14) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 5.13 ms (±0.13) | 4.26 ms (±0.27) | 7.15 ms (±0.23) | 9.76 ms (±0.98) | 1.90 × (1.62–2.09) **MUI X** | 2.29 × (1.92–2.51) **AG Grid** | 1.37 × (1.16–1.52) **TanStack** |
| Main thread: style recalc (all updates) (lower is better) | 12.2 ms (±0.74) | 12.5 ms (±0.53) | 5.18 ms (±0.54) | 0.41 ms (±0.05) | 0.03 × (0.03–0.04) **Infinite** | 0.03 × (0.03–0.04) **Infinite** | 0.08 × (0.06–0.10) **Infinite** |
| Main thread: all tasks (all updates) (lower is better) | 12160 ms (±269) | 21613 ms (±868) | 23064 ms (±1323) | 2905 ms (±188) | 0.24 × (0.22–0.26) **Infinite** | 0.13 × (0.12–0.15) **Infinite** | 0.13 × (0.11–0.14) **Infinite** |

## updates-low-filtered - 1,000,000 rows

Live updates, low frequency. The grid shows filtered to a salary of at least 115,000 (about half of the rows) - the updates change the salaries, so rows go in and out of the filter. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 679 ms (±20.6) | 265 ms (±8.83) | 1524 ms (±45.1) | 271 ms (±20.3) | 0.40 × (0.38–0.46) **Infinite** | 1.02 × (0.97–1.19) ≈ | 0.18 × (0.17–0.21) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 818 ms (±17.7) | 299 ms (±7.48) | 1857 ms (±55.5) | 368 ms (±17.6) | 0.45 × (0.41–0.47) **Infinite** | 1.23 × (1.11–1.26) **AG Grid** | 0.20 × (0.18–0.21) **Infinite** |
| Update to settled (median of updates) (lower is better) | 679 ms (±20.6) | 265 ms (±8.83) | 1524 ms (±45.1) | 271 ms (±19.9) | 0.40 × (0.38–0.46) **Infinite** | 1.03 × (0.97–1.19) ≈ | 0.18 × (0.17–0.21) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 3.86 ms (±0.16) | 4.52 ms (±0.11) | 3.98 ms (±0.32) | 4.58 ms (±0.43) | 1.19 × (0.97–1.25) ≈ | 1.01 × (0.84–1.05) ≈ | 1.15 × (0.91–1.30) ≈ |
| Main thread: style recalc (all updates) (lower is better) | 3.17 ms (±0.12) | 1.84 ms (±0.11) | 1.19 ms (±0.09) | 0.56 ms (±0.03) | 0.18 × (0.16–0.19) **Infinite** | 0.30 × (0.27–0.32) **Infinite** | 0.47 × (0.41–0.51) **Infinite** |
| Main thread: all tasks (all updates) (lower is better) | 3519 ms (±98.0) | 1425 ms (±34.2) | 7486 ms (±229) | 1457 ms (±86.4) | 0.41 × (0.39–0.46) **Infinite** | 1.02 × (0.96–1.15) ≈ | 0.19 × (0.19–0.22) **Infinite** |

## updates-low-grouped - 1,000,000 rows

Live updates, low frequency. The grid shows grouped by department (10 collapsed groups), with the sum of the salaries of each group - the updates change the salaries, so the sums change. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | Infinite median (sd) | Infinite vs TanStack |
|---|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 1887 ms (±38.1) | 850 ms (±36.1) | 0.45 × (0.42–0.47) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 2670 ms (±193) | 999 ms (±26.2) | 0.37 × (0.33–0.40) **Infinite** |
| Update to settled (median of updates) (lower is better) | 1887 ms (±38.1) | 850 ms (±36.1) | 0.45 × (0.42–0.47) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 2.29 ms (±0.09) | 1.53 ms (±0.07) | 0.67 × (0.61–0.72) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 0.00 ms (±0.00) | 0.47 ms (±0.04) | +0.47 (+0.45 to +0.55) **TanStack** |
| Main thread: all tasks (all updates) (lower is better) | 10452 ms (±488) | 4367 ms (±153) | 0.42 × (0.38–0.43) **Infinite** |

## updates-high - 1,000,000 rows

Live updates, high frequency. The grid shows the rows in the order of the data. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 1181 ms (±104) | 234 ms (±25.8) | 796 ms (±160) | 458 ms (±85.4) | 0.39 × (0.32–0.50) **Infinite** | 1.96 × (1.60–2.57) **AG Grid** | 0.58 × (0.48–0.98) **Infinite** |
| Update delay, p95 (lower is better) | 651 ms (±14.7) | 127 ms (±2.63) | 634 ms (±7.77) | 361 ms (±17.4) | 0.55 × (0.51–0.58) **Infinite** | 2.84 × (2.60–2.96) **AG Grid** | 0.57 × (0.52–0.59) **Infinite** |
| Frames committed per second (higher is better) | 2.52 fps (±0.05) | 7.39 fps (±0.11) | 1.87 fps (±0.05) | 4.61 fps (±0.48) | 1.83 × (1.64–2.15) **Infinite** | 0.62 × (0.56–0.73) **AG Grid** | 2.46 × (2.21–2.91) **Infinite** |
| Gap between frames, p95 (lower is better) | 753 ms (±23.3) | 171 ms (±3.82) | 763 ms (±12.5) | 424 ms (±9.02) | 0.56 × (0.55–0.60) **Infinite** | 2.48 × (2.41–2.59) **AG Grid** | 0.56 × (0.54–0.57) **Infinite** |
| Longest gap between frames (lower is better) | 764 ms (±15.3) | 269 ms (±8.57) | 823 ms (±13.1) | 491 ms (±37.1) | 0.64 × (0.56–0.69) **Infinite** | 1.82 × (1.59–1.98) **AG Grid** | 0.60 × (0.52–0.64) **Infinite** |
| Long tasks: total blocking time (lower is better) | 4540 ms (±103) | 2469 ms (±30.4) | 4283 ms (±138) | 3736 ms (±89.1) | 0.82 × (0.81–0.86) **Infinite** | 1.51 × (1.48–1.58) **AG Grid** | 0.87 × (0.85–0.93) **Infinite** |
| Main thread: layout (lower is better) | 2.52 ms (±0.09) | 16.8 ms (±0.50) | 6.34 ms (±0.24) | 5.33 ms (±0.26) | 2.11 × (1.97–2.25) **MUI X** | 0.32 × (0.29–0.34) **Infinite** | 0.84 × (0.77–0.90) **Infinite** |
| Main thread: style recalc (lower is better) | 1.73 ms (±0.06) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.37 ms (±0.01) | 0.21 × (0.20–0.22) **Infinite** | +0.37 (+0.35 to +0.38) **AG Grid** | +0.37 (+0.35 to +0.38) **TanStack** |
| Main thread: all tasks (lower is better) | 5162 ms (±104) | 4194 ms (±25.1) | 4777 ms (±159) | 4439 ms (±85.3) | 0.86 × (0.84–0.90) **Infinite** | 1.06 × (1.04–1.09) **AG Grid** | 0.93 × (0.91–1.00) **Infinite** |

## updates-high-sorted - 1,000,000 rows

Live updates, high frequency. The grid shows sorted by salary, highest first - the updates change the salaries, so rows move. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 2518 ms (±143) | 8174 ms (±1821) | 4789 ms (±305) | 864 ms (±192) | 0.34 × (0.20–0.40) **Infinite** | 0.11 × (0.06–0.19) **Infinite** | 0.18 × (0.10–0.21) **Infinite** |
| Update delay, p95 (lower is better) | 2102 ms (±38.8) | 4003 ms (±155) | 4183 ms (±325) | 583 ms (±20.8) | 0.28 × (0.27–0.29) **Infinite** | 0.15 × (0.14–0.16) **Infinite** | 0.14 × (0.13–0.15) **Infinite** |
| Frames committed per second (higher is better) | 0.62 fps (±0.01) | 0.24 fps (±0.01) | 0.23 fps (±0.01) | 2.88 fps (±0.08) | 4.67 × (4.39–4.76) **Infinite** | 11.9 × (11.1–12.5) **Infinite** | 12.6 × (11.8–13.1) **Infinite** |
| Gap between frames, p95 (lower is better) | 2285 ms (±40.0) | 7557 ms (±250) | 4649 ms (±205) | 686 ms (±17.8) | 0.30 × (0.29–0.31) **Infinite** | 0.09 × (0.08–0.09) **Infinite** | 0.15 × (0.14–0.16) **Infinite** |
| Longest gap between frames (lower is better) | 2316 ms (±32.4) | 7934 ms (±265) | 4679 ms (±212) | 767 ms (±58.5) | 0.33 × (0.30–0.36) **Infinite** | 0.10 × (0.08–0.10) **Infinite** | 0.16 × (0.15–0.18) **Infinite** |
| Long tasks: total blocking time (lower is better) | 6236 ms (±143) | 11651 ms (±1692) | 8653 ms (±305) | 4338 ms (±175) | 0.70 × (0.64–0.73) **Infinite** | 0.37 × (0.34–0.53) **Infinite** | 0.50 × (0.46–0.52) **Infinite** |
| Main thread: layout (lower is better) | 2.73 ms (±0.10) | 2.80 ms (±0.58) | 3.27 ms (±0.36) | 14.2 ms (±0.55) | 5.21 × (4.87–5.54) **MUI X** | 5.07 × (4.54–8.51) **AG Grid** | 4.35 × (3.49–4.59) **TanStack** |
| Main thread: style recalc (lower is better) | 4.80 ms (±0.40) | 7.85 ms (±1.31) | 2.42 ms (±0.31) | 0.37 ms (±0.06) | 0.08 × (0.06–0.10) **Infinite** | 0.05 × (0.04–0.07) **Infinite** | 0.15 × (0.13–0.23) **Infinite** |
| Main thread: all tasks (lower is better) | 6499 ms (±143) | 12143 ms (±1714) | 8771 ms (±305) | 4846 ms (±191) | 0.75 × (0.69–0.78) **Infinite** | 0.40 × (0.37–0.56) **Infinite** | 0.55 × (0.51–0.58) **Infinite** |

## updates-high-filtered - 1,000,000 rows

Live updates, high frequency. The grid shows filtered to a salary of at least 115,000 (about half of the rows) - the updates change the salaries, so rows go in and out of the filter. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 935 ms (±133) | 351 ms (±77.6) | 1786 ms (±74.5) | 408 ms (±71.5) | 0.44 × (0.34–0.58) **Infinite** | 1.16 × (0.79–1.52) ≈ | 0.23 × (0.21–0.30) **Infinite** |
| Update delay, p95 (lower is better) | 688 ms (±11.6) | 257 ms (±2.34) | 1653 ms (±23.0) | 278 ms (±16.8) | 0.40 × (0.38–0.45) **Infinite** | 1.08 × (1.03–1.20) **AG Grid** | 0.17 × (0.16–0.19) **Infinite** |
| Frames committed per second (higher is better) | 2.03 fps (±0.05) | 3.70 fps (±0.04) | 0.69 fps (±0.01) | 6.15 fps (±0.13) | 3.02 × (2.92–3.19) **Infinite** | 1.66 × (1.60–1.68) **Infinite** | 8.87 × (8.56–9.06) **Infinite** |
| Gap between frames, p95 (lower is better) | 769 ms (±49.6) | 365 ms (±9.77) | 1814 ms (±25.1) | 328 ms (±10.2) | 0.43 × (0.37–0.45) **Infinite** | 0.90 × (0.88–0.97) **Infinite** | 0.18 × (0.18–0.19) **Infinite** |
| Longest gap between frames (lower is better) | 777 ms (±83.6) | 642 ms (±9.12) | 1867 ms (±28.1) | 427 ms (±26.0) | 0.55 × (0.45–0.59) **Infinite** | 0.66 × (0.60–0.71) **Infinite** | 0.23 × (0.21–0.25) **Infinite** |
| Long tasks: total blocking time (lower is better) | 4427 ms (±130) | 3381 ms (±53.7) | 5550 ms (±70.9) | 3549 ms (±82.4) | 0.80 × (0.76–0.84) **Infinite** | 1.05 × (1.02–1.10) **AG Grid** | 0.64 × (0.63–0.67) **Infinite** |
| Main thread: layout (lower is better) | 4.52 ms (±0.34) | 9.70 ms (±0.25) | 2.94 ms (±0.13) | 9.49 ms (±0.61) | 2.10 × (1.82–2.20) **MUI X** | 0.98 × (0.86–1.02) ≈ | 3.22 × (2.84–3.38) **TanStack** |
| Main thread: style recalc (lower is better) | 3.55 ms (±0.22) | 3.14 ms (±0.12) | 0.89 ms (±0.03) | 0.98 ms (±0.09) | 0.28 × (0.25–0.31) **Infinite** | 0.31 × (0.28–0.36) **Infinite** | 1.10 × (0.99–1.26) ≈ |
| Main thread: all tasks (lower is better) | 5159 ms (±41.0) | 4313 ms (±78.5) | 5767 ms (±75.2) | 4390 ms (±69.8) | 0.85 × (0.84–0.87) **Infinite** | 1.02 × (0.98–1.05) ≈ | 0.76 × (0.75–0.79) **Infinite** |

## updates-high-grouped - 1,000,000 rows

Live updates, high frequency. The grid shows grouped by department (10 collapsed groups), with the sum of the salaries of each group - the updates change the salaries, so the sums change. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | Infinite median (sd) | Infinite vs TanStack |
|---|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 3336 ms (±133) | 1190 ms (±100) | 0.36 × (0.33–0.41) **Infinite** |
| Update delay, p95 (lower is better) | 1860 ms (±70.8) | 768 ms (±14.6) | 0.41 × (0.39–0.43) **Infinite** |
| Frames committed per second (higher is better) | 0.55 fps (±0.01) | 1.74 fps (±0.16) | 3.18 × (2.73–3.44) **Infinite** |
| Gap between frames, p95 (lower is better) | 2033 ms (±62.8) | 1059 ms (±27.7) | 0.52 × (0.50–0.55) **Infinite** |
| Longest gap between frames (lower is better) | 2082 ms (±72.2) | 1148 ms (±31.9) | 0.55 × (0.53–0.58) **Infinite** |
| Long tasks: total blocking time (lower is better) | 7106 ms (±133) | 4834 ms (±100) | 0.68 × (0.65–0.71) **Infinite** |
| Main thread: layout (lower is better) | 1.61 ms (±0.08) | 1.72 ms (±0.11) | 1.07 × (1.00–1.22) ≈ |
| Main thread: style recalc (lower is better) | 0.00 ms (±0.00) | 0.29 ms (±0.05) | +0.29 (+0.27 to +0.39) **TanStack** |
| Main thread: all tasks (lower is better) | 7317 ms (±414) | 5171 ms (±100) | 0.71 × (0.63–0.73) **Infinite** |
