# Redwood (extremely randomized trees)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Classical machine learning (clustering, trees, regression)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `GPL-3.0-or-later` · 🔴 abandoned

> 2018 extra-trees forest, 2x faster training and about 30x faster prediction than scikit-learn in one run, using half-precision features and AVX2.

| | |
|---|---|
| **Beats** | scikit-learn ExtraTreesClassifier (2018 release, version not stated) |
| **Claimed result** | speedup over scikit-learn of anywhere from 1.5x to over 30x; one run: train 178.6572 secs vs 89.3181 secs, predict 17.6838 secs vs 0.6000 secs, parse training data 33.6624 secs vs 5.6292 secs |
| **Workload** | Extra-trees classifier, 200 trees, 32 classes, 200 features, 200,000 training and 20,000 test rows, 3 threads; text parsing timed separately |
| **Metric** | time |
| **Measured** | 2018-09 |
| **Last commit** | 2018-09-16 |
| **Platforms** | x86-64 with AVX2 only |
| **Install** | cargo install redwood_cli |
| **Links** | [repository](https://github.com/mikebenfield/redwood) · [documentation](https://docs.rs/redwood) · [benchmark](https://github.com/mikebenfield/redwood/blob/2df4567d3cefdd3e88baaaf9430e31b165fc2349/README.md) |

## Verdict

The one published run (200 trees, 200,000 x 200 training set, 3 threads) shows training 178.6572 s vs 89.3181 s (2.0x) and prediction 17.6838 s vs 0.6000 s (29.5x) with similar log loss, matching the '1.5x to over 30x' claim. But it stores features as half-precision floats, needs AVX2 and crashes without it, can't save a model, and has not been touched since September 2018; scikit-learn's tree code has changed a lot since.

**Why tier C:** First-party; the comparison script is public and the commands are shown, but no hardware, OS or library versions are given.

## Use it when

- Reproducing the 2018 comparison on AVX2 hardware

## Skip it when

- Production ML: no model saving, no maintenance, GPL
- Feature values above 65519 or needing more than f16 precision
- CPUs without AVX2 (it crashes)

## How it is fast

Stores features as 16-bit floats and evaluates splits with AVX2, halving memory traffic, and predicts in native code instead of scikit-learn's per-tree Python/joblib dispatch.

## What it costs

- Half-precision features
- AVX2-only, needs clang as assembler

## Problems with the evidence

- Single run on an unnamed machine
- scikit-learn version not stated and since improved
- Double rounding when parsing floats, acknowledged in the README

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> Redwood gives a speedup over scikit-learn of anywhere from 1.5x to over 30x for both training and inference, and uses considerably less memory.
>
> — [github.com/mikebenfield/redwood/blob/2df4567d3cefdd3e88baaaf9430e31…](https://github.com/mikebenfield/redwood/blob/2df4567d3cefdd3e88baaaf9430e31b165fc2349/README.md)

> 33.6624 secs to parse training data 178.6572 secs to train
>
> — [github.com/mikebenfield/redwood/blob/2df4567d3cefdd3e88baaaf9430e31…](https://github.com/mikebenfield/redwood/blob/2df4567d3cefdd3e88baaaf9430e31b165fc2349/README.md)

> 17.6838 secs to predict
>
> — [github.com/mikebenfield/redwood/blob/2df4567d3cefdd3e88baaaf9430e31…](https://github.com/mikebenfield/redwood/blob/2df4567d3cefdd3e88baaaf9430e31b165fc2349/README.md)

> 5.6292 secs to parse training data 89.3181 secs to train
>
> — [github.com/mikebenfield/redwood/blob/2df4567d3cefdd3e88baaaf9430e31…](https://github.com/mikebenfield/redwood/blob/2df4567d3cefdd3e88baaaf9430e31b165fc2349/README.md)

> 0.6000 secs to predict
>
> — [github.com/mikebenfield/redwood/blob/2df4567d3cefdd3e88baaaf9430e31…](https://github.com/mikebenfield/redwood/blob/2df4567d3cefdd3e88baaaf9430e31b165fc2349/README.md)

> --tree_count 200 --thread_count 3 --min_samples_split 2 --split_tries 15
>
> — [github.com/mikebenfield/redwood/blob/2df4567d3cefdd3e88baaaf9430e31…](https://github.com/mikebenfield/redwood/blob/2df4567d3cefdd3e88baaaf9430e31b165fc2349/README.md)

</details>
