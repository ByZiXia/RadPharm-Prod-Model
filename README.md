# Radiopharmaceutical Demand Estimator

A single-file, browser-based calculator that turns the batch-loading model of our study into a working tool: given the injection schedule (or whatever part of it your center records), it recommends the activity to load into the ¹⁸F-FDG vial, and shows how much safety margin that recommendation carries.

**Online tool:** https://wzx.mengxiangxi.info

No installation, no build step, no server: everything (interface, calculation, calibration curves, demo data) lives in one `index.html`.

## What it does

For one morning batch, the tool recommends a loading activity

```
recommended loading = ε̄(0) + η₀ × base estimate
```

where the *base estimate* is the total activity demand corrected back to the loading time (decay from loading to each injection), η₀ is a base safety factor, and ε̄(0) is the mean QC loss drawn at loading and QC.

Four estimation strategies are provided, ordered by how much information they need:

| Strategy                      | Needs                                    | Typical use                        |
| ----------------------------- | ---------------------------------------- | ---------------------------------- |
| **A · Exact**          | per-patient injection time + body weight | full schedule known in advance     |
| **B · Mean activity**  | per-patient injection time               | schedule known, weights not        |
| **C · Mean timing**    | body weight per patient + total duration | weights known, timing approximated |
| **D · Rough estimate** | patient count + total duration           | rough census only                  |

Features:

- **Coverage target** — choose 99%, 95%, or a custom target. The built-in η₀ for each strategy is the smallest factor that reaches this target in our calibration cohort (n = 138 batches); switching the target re-calibrates all four strategies instantly.
- **Trade-off chart** — one chart per strategy (upper panel: mean relative residual, %, left axis; lower panel: uncovered batches, n, right axis; shared η₀ axis). The grey dashed line marks the built-in η₀. Click anywhere in the chart to set η₀ to that value and see the effect immediately.
- **Per-patient table** — injected activity per patient and each dose corrected back to the loading time; rows sum to the base estimate.
- **Units** — Bq / kBq / MBq / GBq / TBq / µCi / mCi / Ci, switchable at any time; internal calculation is in MBq.
- **Simulation demo** — an animated plan-versus-execution view of one batch: arrivals deviate from plan, the injection station queues, later injections are delayed, the vial decays longer. Arrival punctuality (β) is adjustable; the vial box shows the loading shortfall when the batch outgrows what was loaded. This is an illustration only — statistics from the full Monte-Carlo study are reported in the paper.

The default constants (per-patient activity coefficient 0.11 mCi/kg, mean QC loss, built-in η₀ values) come from our center's calibration cohort; other sites should recalibrate with their own historical data before relying on the numbers.

## Repository layout

```
index.html            the tool itself (self-contained, deploy-ready)
build_web_data.py     regenerates the embedded data block in index.html
CNAME                 GitHub Pages domain
```

`index.html` contains an embedded data block between the markers `/* >>>WEB_DATA */` and `/* <<<WEB_DATA */` (about 15 KB). It holds only aggregate/operational values — no patient-level data:


## Implementation notes

- Vanilla JavaScript in a single IIFE, ES5-style; all charts (trade-off, scene, per-patient Gantt) are hand-drawn SVG strings — no frameworks, no external requests, works offline.
- Fully client-side: nothing is uploaded or stored beyond your own browser (the chosen unit is kept in `localStorage`).
- Text is in English; the layout is responsive down to phone widths.
- Simulation replicates the paper's discrete-event model exactly (planned schedule, arrival deviations, single-station scheduling, per-injection activity correction), so the demo behaves like one sampled batch of the study.

## Disclaimer

For estimation reference only; not medical advice. Actual loading must follow your department's protocols and physician orders.
