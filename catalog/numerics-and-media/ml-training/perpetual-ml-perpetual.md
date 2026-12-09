# Perpetual (PerpetualBooster, tuning-free gradient boosting)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Model training (gradient boosting and AutoML)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Gradient boosting that needs no hyperparameter search; one fit matched a 100-trial Optuna-tuned LightGBM 72x-405x faster in wall time, by skipping the search.

| | |
|---|---|
| **Beats** | LightGBM tuned with a 100-trial Optuna search (5-fold cross-validation per trial); AutoGluon 1.2 best-quality preset |
| **Claimed result** | California Housing, PerpetualBooster vs Optuna-tuned LightGBM at equal test MSE: budget 0.76 vs 50 estimators, 72x wall and 326x CPU time; 0.85 vs 100, 113x and 613x; 1.15 vs 200, 405x and 1985x. Pumpkin Seeds: 91x wall and 184x CPU at AUC 0.944 vs 0.945. AutoGluon v1.2 on 10 OpenML regression and 10 classification tasks: average training 465 vs 464 and 3747.0 vs 3699.2, average inference 3.9 vs 19.7 and 34.0 vs 39.0, 'inferring 5.1x faster' and '1.1x faster' |
| **Workload** | Training to equal accuracy on California Housing (regression) and Pumpkin Seeds (classification) against a 100-trial Optuna TPE search with 5-fold CV per trial; and the largest OpenML regression and classification tasks in the AutoML benchmark against AutoGluon |
| **Metric** | time (wall and CPU) |
| **Toolchain** | Python package (Rust core); Optuna with LightGBM; AutoGluon v1.2 best-quality preset |
| **Measured** | 2026-02 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Rust crate, Python (PyPI, conda-forge) and R packages |
| **Install** | cargo add perpetual, or pip install perpetual |
| **Links** | [repository](https://github.com/perpetual-ml/perpetual) · [documentation](https://docs.rs/perpetual) · [benchmark](https://github.com/perpetual-ml/perpetual/blob/c167f4f635294f5776b7933c95c70e67c604adb4/README.md) |

## Verdict

The 72x-405x wall-time speedups compare one PerpetualBooster fit with a 100-trial Optuna search that runs 5-fold cross-validation per trial, about 500 LightGBM fits, at equal accuracy: the saving is skipped hyperparameter search, not faster training. Against AutoGluon the training budgets were matched (465 vs 464 and 3747.0 vs 3699.2 average), and inference was 5.1x faster on regression and 1.1x on classification.

**Why tier C:** First-party; the Optuna/LightGBM and Perpetual scripts and an automlbenchmark fork are public, but no hardware, library versions (beyond AutoGluon 1.2) or units are given in the README.

## Use it when

- Tabular models where you would otherwise run a hyperparameter search over LightGBM or XGBoost
- You want an AutoML-like result with a single knob and lower inference latency than an AutoGluon ensemble

## Skip it when

- You already have tuned hyperparameters: a single LightGBM fit is not what was compared, and no per-fit speed numbers are published
- You depend on LightGBM- or XGBoost-specific features and integrations

## How it is fast

Instead of tuning learning rate, depth and tree count, PerpetualBooster takes a single budget parameter and relies on what the README calls a generalization algorithm to stop growing the model before it overfits, so one training run replaces the many cross-validated fits of a hyperparameter search. The core is Rust with zero-copy input from Polars/Arrow.

## What it costs

- Less direct control over model complexity than a tuned GBM
- A younger library with a much smaller user base than LightGBM or XGBoost

## Problems with the evidence

- The LightGBM comparison counts the whole Optuna search (100 trials x 5-fold CV) against one Perpetual fit
- No hardware, Python or LightGBM versions, and no units for the AutoGluon durations in the README
- AutoGluon training time was matched by design, and three AutoGluon runs hit out-of-memory and count as Perpetual wins in the summary (a tie on colon, 0.997 AUC each, also counts as a win)

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-08</summary>

> Hyperparameter optimization usually takes 100 iterations with plain GBM algorithms. PerpetualBooster achieves the same accuracy in a single run. Thus, it achieves up to 100x speed-up at the same accuracy with different `budget` levels and with different datasets.
>
> — [github.com/perpetual-ml/perpetual/blob/c167f4f635294f5776b7933c95c7…](https://github.com/perpetual-ml/perpetual/blob/c167f4f635294f5776b7933c95c70e67c604adb4/README.md)

> | 0.76             | 50                    | 0.201         | 0.201        | 72x                | 326x              | | 0.85             | 100                   | 0.196         | 0.196        | 113x               | 613x              | | 1.15             | 200                   | 0.190         | 0.190        | 405x               | 1985x             |
>
> — [github.com/perpetual-ml/perpetual/blob/c167f4f635294f5776b7933c95c7…](https://github.com/perpetual-ml/perpetual/blob/c167f4f635294f5776b7933c95c70e67c604adb4/README.md)

> | 1.0              | 100                   | 0.944              | 0.945             | 91x                | 184x              |
>
> — [github.com/perpetual-ml/perpetual/blob/c167f4f635294f5776b7933c95c7…](https://github.com/perpetual-ml/perpetual/blob/c167f4f635294f5776b7933c95c70e67c604adb4/README.md)

> PerpetualBooster is a GBM but behaves like AutoML so it is benchmarked also against AutoGluon (v1.2, best quality preset)
>
> — [github.com/perpetual-ml/perpetual/blob/c167f4f635294f5776b7933c95c7…](https://github.com/perpetual-ml/perpetual/blob/c167f4f635294f5776b7933c95c70e67c604adb4/README.md)

> | average                                                                             | 465                         | 3.9                          | -                   | 464                         | 19.7                         | -                  |
>
> — [github.com/perpetual-ml/perpetual/blob/c167f4f635294f5776b7933c95c7…](https://github.com/perpetual-ml/perpetual/blob/c167f4f635294f5776b7933c95c70e67c604adb4/README.md)

> PerpetualBooster outperformed AutoGluon on 8 out of 10 regression tasks, training equally fast and inferring 5.1x faster.
>
> — [github.com/perpetual-ml/perpetual/blob/c167f4f635294f5776b7933c95c7…](https://github.com/perpetual-ml/perpetual/blob/c167f4f635294f5776b7933c95c70e67c604adb4/README.md)

> | average                                                                            | 3747.0                      | 34.0                         | -                  | 3699.2                      | 39.0                         | -             |
>
> — [github.com/perpetual-ml/perpetual/blob/c167f4f635294f5776b7933c95c7…](https://github.com/perpetual-ml/perpetual/blob/c167f4f635294f5776b7933c95c70e67c604adb4/README.md)

> PerpetualBooster outperformed AutoGluon on 10 out of 10 classification tasks, training equally fast and inferring 1.1x faster.
>
> — [github.com/perpetual-ml/perpetual/blob/c167f4f635294f5776b7933c95c7…](https://github.com/perpetual-ml/perpetual/blob/c167f4f635294f5776b7933c95c70e67c604adb4/README.md)

> n_trials = 100
>
> — [github.com/perpetual-ml/perpetual/blob/c167f4f635294f5776b7933c95c7…](https://github.com/perpetual-ml/perpetual/blob/c167f4f635294f5776b7933c95c70e67c604adb4/package-python/examples/benchmark_lgbm.py)

> cv=5,
>
> — [github.com/perpetual-ml/perpetual/blob/c167f4f635294f5776b7933c95c7…](https://github.com/perpetual-ml/perpetual/blob/c167f4f635294f5776b7933c95c70e67c604adb4/package-python/examples/benchmark_lgbm.py)

</details>
