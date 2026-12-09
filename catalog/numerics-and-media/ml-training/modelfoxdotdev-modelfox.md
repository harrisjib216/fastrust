# ModelFox tree (formerly Tangram, GBDT training)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Model training (gradient boosting and AutoML)](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> Rust gradient boosted tree trainer from Tangram/ModelFox, 1.22x faster than LightGBM on one data set in a chart; abandoned since 2022.

| | |
|---|---|
| **Beats** | LightGBM and XGBoost (also CatBoost and scikit-learn HistGradientBoosting) |
| **Claimed result** | Post title 'Writing the fastest GBDT library in Rust'; flights training time 35.63 s vs LightGBM 43.47 s (1.22x), XGBoost 46.84 s (1.315x), sklearn 90.4 s, CatBoost 329 s (numbers only in a chart image, derived from page data) |
| **Workload** | Training gradient boosted trees on the flights data set (the post links to allstate, flights and higgs benchmarks) |
| **Metric** | Training time (seconds) |
| **Measured** | 2021-12 |
| **Last commit** | 2024-05-07 |
| **Platforms** | x86_64 and aarch64 (Linux, macOS, Windows) |
| **Install** | cargo add tangram_tree (0.7.0 from 2021; the ModelFox-era crates are only in the repository) |
| **Links** | [repository](https://github.com/modelfoxdotdev/modelfox) · [documentation](https://docs.rs/tangram_tree) · [benchmark](https://github.com/modelfoxdotdev/modelfox/blob/ec5d86b0a0557859231fd0a2cf98fa5550828f22/crates/www/content/blog/writing_the_fastest_gbdt_library_in_rust/post.md) |

## Verdict

The December 2021 post 'Writing the fastest GBDT library in Rust' backs its title only with a chart image: on the flights data set Tangram trained in 35.63 s against 43.47 s for LightGBM (1.22x) and 46.84 s for XGBoost (1.315x). That is one data set, no hardware or library versions in the post, and a margin small enough for thread settings to flip; the project was renamed ModelFox and stopped in mid-2022, and its benchmark site is gone, while LightGBM and XGBoost have kept improving.

**Why tier D:** First-party; benchmark code is in the repository, but the published timings exist only in a chart image with no hardware, versions or settings.

## Use it when

- Reading a clear write-up of GBDT performance work in Rust

## Skip it when

- Any production training: LightGBM and XGBoost are maintained, faster on many workloads and far more featureful
- You need GPU training, categorical handling or distributed training

## How it is fast

Histogram-based GBDT with rayon parallelism over features or row chunks, binned u8 feature storage, software prefetch intrinsics and unchecked indexing in the histogram loop.

## What it costs

- Few hyperparameters and objectives compared with LightGBM/XGBoost
- No maintained Python or R packages

## Problems with the evidence

- Timings only in an image; one data set shown
- No hardware, thread counts or LightGBM/XGBoost versions given
- Project abandoned and its benchmark website is offline

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> "title": "Writing the fastest GBDT library in Rust",
>
> — [github.com/modelfoxdotdev/modelfox/blob/ec5d86b0a0557859231fd0a2cf9…](https://github.com/modelfoxdotdev/modelfox/blob/ec5d86b0a0557859231fd0a2cf98fa5550828f22/crates/www/content/blog/writing_the_fastest_gbdt_library_in_rust/post.md)

> "date": "December 14, 2021",
>
> — [github.com/modelfoxdotdev/modelfox/blob/ec5d86b0a0557859231fd0a2cf9…](https://github.com/modelfoxdotdev/modelfox/blob/ec5d86b0a0557859231fd0a2cf98fa5550828f22/crates/www/content/blog/writing_the_fastest_gbdt_library_in_rust/post.md)

> Here are our benchmarks on training time comparing ModelFox's Gradient Boosted Decision Tree Library to [LightGBM](https://lightgbm.readthedocs.io/en/latest/), [XGBoost](https://xgboost.readthedocs.io/en/latest/), [CatBoost](https://catboost.ai/), and [sklearn](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.HistGradientBoostingClassifier.html).
>
> — [github.com/modelfoxdotdev/modelfox/blob/ec5d86b0a0557859231fd0a2cf9…](https://github.com/modelfoxdotdev/modelfox/blob/ec5d86b0a0557859231fd0a2cf98fa5550828f22/crates/www/content/blog/writing_the_fastest_gbdt_library_in_rust/post.md)

> We can hint to x86_64 CPU’s to prefetch those values into cache using the [mm_prefetch](https://doc.rust-lang.org/beta/core/arch/x86_64/fn._mm_prefetch.html) intrinsic.
>
> — [github.com/modelfoxdotdev/modelfox/blob/ec5d86b0a0557859231fd0a2cf9…](https://github.com/modelfoxdotdev/modelfox/blob/ec5d86b0a0557859231fd0a2cf98fa5550828f22/crates/www/content/blog/writing_the_fastest_gbdt_library_in_rust/post.md)

> --libraries modelfox lightgbm xgboost \   --datasets allstate flights higgs
>
> — [github.com/modelfoxdotdev/modelfox/blob/ec5d86b0a0557859231fd0a2cf9…](https://github.com/modelfoxdotdev/modelfox/blob/ec5d86b0a0557859231fd0a2cf98fa5550828f22/crates/tree/benchmarks/README.md)

</details>
