# Rustuna (Optuna in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Model training (gradient boosting and AutoML)](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust, with Python and JavaScript bindings` · `MIT` · 🟢 active

> The Optuna team's Rust reimplementation of Optuna with Python and JavaScript bindings; faster studies per a README chart, with no figures in text.

| | |
|---|---|
| **Beats** | Optuna (Python), whose samplers and study API it reimplements |
| **Claimed result** | README: "a faster Optuna implementation in Rust" with a Rustuna-vs-Optuna speed chart (figures only in the image); no runtime dependencies, which "significantly speeds up imports" |
| **Workload** | Optimization studies with TPE, MOTPE, CMA-ES and NSGA-II samplers on a synthetic search space, timed end to end (per the chart). |
| **Metric** | time (wall clock per study) |
| **Last commit** | 2026-12-08 |
| **Platforms** | Python and JavaScript (wheels and packages) |
| **Install** | pip install rustuna |
| **Links** | [repository](https://github.com/optuna/rustuna) · [documentation](https://rustuna.readthedocs.io/en/latest/) · [benchmark](https://github.com/optuna/rustuna/blob/bf0f8a4d981472dadd0c63c03ce60210c6c2eac4/README.md) |

## Verdict

The Optuna team's README shows Rustuna well ahead of Optuna in a wall-clock chart (the image reads 13.7x for TPE at 1,000 trials up to 1031x for NSGA-II at 100,000 trials), but gives no figures in text, no hardware or Optuna version, and no benchmark script; the migration guide notes that with expensive samplers such as GPSampler, suggestion cost dominates and Rustuna gives little benefit.

**Why tier D:** Numbers only in a README chart image, first-party, without method or hardware.

## Use it when

- Studies with many cheap trials (tens of thousands or more) where Optuna's own overhead dominates
- Optimization from JavaScript

## Skip it when

- Each trial trains a model, so objective time dominates and the framework overhead stops mattering
- You use advanced samplers such as GPSampler or OptunaHub's AutoSampler, where suggestion cost dominates
- You rely on Optuna's visualization module and integrations

## How it is fast

Sampling, trial bookkeeping and storage run in Rust instead of Python and NumPy, so per-trial overhead stays small even at tens of thousands of trials; no runtime dependencies to import.

## What it costs

- A subset of Optuna's samplers and ecosystem

## Problems with the evidence

- Speed figures exist only in a chart image; no hardware, Optuna version or script
- The chart ratios grow with trial count, so they reflect per-trial overhead rather than objective cost

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> *Rustuna* is a faster Optuna implementation in Rust, featuring Python and JavaScript bindings.
>
> — [github.com/optuna/rustuna/blob/bf0f8a4d981472dadd0c63c03ce60210c6c2…](https://github.com/optuna/rustuna/blob/bf0f8a4d981472dadd0c63c03ce60210c6c2eac4/README.md)

> !Rustuna vs Optuna: Speed Comparison
>
> — [github.com/optuna/rustuna/blob/bf0f8a4d981472dadd0c63c03ce60210c6c2…](https://github.com/optuna/rustuna/blob/bf0f8a4d981472dadd0c63c03ce60210c6c2eac4/README.md)

> * **Expensive Objective Functions**: If model training dominates the runtime of each trial, the performance difference between Rustuna and Optuna often becomes less important in practice.
>
> — [github.com/optuna/rustuna/blob/bf0f8a4d981472dadd0c63c03ce60210c6c2…](https://github.com/optuna/rustuna/blob/bf0f8a4d981472dadd0c63c03ce60210c6c2eac4/docs/docs/migration.md)

> Unlike Optuna, Rustuna doesn't have runtime dependencies, not even on NumPy. This not only eliminates concerns of version conflicts for users but also significantly speeds up imports.
>
> — [github.com/optuna/rustuna/blob/bf0f8a4d981472dadd0c63c03ce60210c6c2…](https://github.com/optuna/rustuna/blob/bf0f8a4d981472dadd0c63c03ce60210c6c2eac4/README.md)

</details>
