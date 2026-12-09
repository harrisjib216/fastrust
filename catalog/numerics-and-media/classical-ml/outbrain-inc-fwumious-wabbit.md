# Fwumious Wabbit (Vowpal Wabbit-compatible logistic regression and FFMs)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Classical machine learning (clustering, trees, regression)](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `BSD-3-Clause` · 🟡 stale

> A Rust re-implementation of a slice of Vowpal Wabbit (logistic regression and field-aware factorization machines) that trains about 5x to 8x faster than VW 8.9.2 on its own benchmark.

| | |
|---|---|
| **Beats** | Vowpal Wabbit 8.9.2 (the C++ online learner), with the same command-line parameters and data |
| **Claimed result** | Mean of 3 runs, runtime in seconds: train without cache vw 97.34 vs fw 19.98; train from cache vw 99.46 vs fw 12.69; predict vw 81.83 vs fw 16.90. Memory 568 vs 258 MB (train) and 141 vs 133 MB (predict); CPU 174.63% vs 102.23% on uncached training. Test-set loss 0.6370 for both. About 4.9x, 7.8x and 4.8x faster (derived from page data); the README claims 'an order of magnitude faster than Vowpal Wabbit for some specific use-cases' |
| **Workload** | Online logistic regression with AdaGrad-style adaptive learning rates on a synthetic 'eat-rate' dataset of 10,000,000 training and 10,000,000 test records (animal and food namespaces with an AB interaction plus 10 random features): train from text, train from each tool's binary cache, and predict the test set to a file. |
| **Metric** | time and memory |
| **Hardware** | Intel Xeon E5-2630 v2 @ 2.60GHz |
| **OS** | Linux (Ubuntu kernel build from June 2021) |
| **Toolchain** | cargo build --release with the repository profile (codegen-units = 1, lto = false, panic = abort); rustc version not stated |
| **Measured** | 2021 |
| **Last commit** | 2024-06-04 |
| **Platforms** | Linux (CI runs on Ubuntu); built from source |
| **Install** | Build from source with cargo build --release (the fw binary); not published as a library |
| **Links** | [repository](https://github.com/outbrain-inc/fwumious_wabbit) · [benchmark](https://github.com/outbrain-inc/fwumious_wabbit/blob/b3435aa00a92be8e8e603830c1556b2f66c2ff9c/BENCHMARK.md) |

## Verdict

The published benchmark backs a solid win: with identical parameters and identical test loss (0.6370), fw trains logistic regression about 4.9x faster than Vowpal Wabbit without a cache and 7.8x with one, and predicts 4.8x faster, at under half the memory (derived from page data). That is short of the README's 'order of magnitude' over Vowpal Wabbit, the run dates from 2021, and the project has had no commits since mid-2024.

**Why tier A:** First-party, but the benchmark script, the data generator and the exact vw/fw command lines are in the repository, and the CPU, OS and both versions are recorded; fw is built with the repository's release profile, and the rustc version is not given.

## Use it when

- You run many Vowpal Wabbit-style logistic regression or FFM trainings over the same large datasets (feature search, hyperparameter tuning)
- Your inputs already fit VW's text format with single-letter namespaces

## Skip it when

- You need VW's other reductions, regularization, multiple passes or contextual bandits: fw implements only LR and FFMs
- You need a maintained tool: the repository has been quiet since 2024

## How it is fast

It implements only logistic regression and (deep) field-aware factorization machines, so inner loops are specialized with macros and traits instead of branching on options; it uses the hashing trick, a lookup table for AdaGrad, a tighter binary input cache than VW's, prefetches weights, skips continuous loss reporting and avoids formatting predictions it does not need.

## What it costs

- Supports a subset of VW's input format with fixed single-letter namespaces declared up front
- No regularization or multipass training; no continuous loss reporting during runs

## Problems with the evidence

- First-party benchmark from 2021 against Vowpal Wabbit 8.9.2 on an older Xeon; neither tool has been re-measured since
- One synthetic dataset; the README's 'order of magnitude' and 'two orders of magnitude faster than TensorFlow' claims rest on Outbrain's internal scenarios, not on published numbers
- Vowpal Wabbit used about 1.7 cores (CPU 169% to 179%) against fw's 1.0, so per core fw's advantage is larger than the wall-clock ratios, and on a loaded machine VW's extra parsing thread would not come free

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-08</summary>

> here are the results for 3 runs for each scenario, taking mean values:
>
> — [github.com/outbrain-inc/fwumious_wabbit/blob/b3435aa00a92be8e8e6038…](https://github.com/outbrain-inc/fwumious_wabbit/blob/b3435aa00a92be8e8e603830c1556b2f66c2ff9c/BENCHMARK.md)

> vw train, no cache|97.34 | 568 | 174.63 fw train, no cache|19.98 | 258 | 102.23 vw train, using cache|99.46 | 566 | 169.30 fw train, using cache|12.69 | 259 | 102.10 vw predict, no cache|81.83 | 141 | 178.53 fw predict, no cache|16.90 | 133 | 101.47
>
> — [github.com/outbrain-inc/fwumious_wabbit/blob/b3435aa00a92be8e8e6038…](https://github.com/outbrain-inc/fwumious_wabbit/blob/b3435aa00a92be8e8e603830c1556b2f66c2ff9c/BENCHMARK.md)

> Vowpal Wabbit predictions loss: 0.6370 Fwumious Wabbit predictions loss: 0.6370
>
> — [github.com/outbrain-inc/fwumious_wabbit/blob/b3435aa00a92be8e8e6038…](https://github.com/outbrain-inc/fwumious_wabbit/blob/b3435aa00a92be8e8e603830c1556b2f66c2ff9c/BENCHMARK.md)

> we generate a synthetic dataset with 10,000,000 train records ('train.vw'), and 10,000,000 test records ('easy.vw').
>
> — [github.com/outbrain-inc/fwumious_wabbit/blob/b3435aa00a92be8e8e6038…](https://github.com/outbrain-inc/fwumious_wabbit/blob/b3435aa00a92be8e8e603830c1556b2f66c2ff9c/BENCHMARK.md)

> vowpal wabbit 8.9.2 (git commit: 884420267) fwumious wabbit 1.6 (git commit: c04ff7e)
>
> — [github.com/outbrain-inc/fwumious_wabbit/blob/b3435aa00a92be8e8e6038…](https://github.com/outbrain-inc/fwumious_wabbit/blob/b3435aa00a92be8e8e603830c1556b2f66c2ff9c/BENCHMARK.md)

> Intel(R) Xeon(R) CPU E5-2630 v2 @ 2.60GHz
>
> — [github.com/outbrain-inc/fwumious_wabbit/blob/b3435aa00a92be8e8e6038…](https://github.com/outbrain-inc/fwumious_wabbit/blob/b3435aa00a92be8e8e603830c1556b2f66c2ff9c/BENCHMARK.md)

> Version: #151-Ubuntu SMP Fri Jun 18 19:21:19 UTC 2021
>
> — [github.com/outbrain-inc/fwumious_wabbit/blob/b3435aa00a92be8e8e6038…](https://github.com/outbrain-inc/fwumious_wabbit/blob/b3435aa00a92be8e8e603830c1556b2f66c2ff9c/BENCHMARK.md)

> For our tested scenarios it is almost two orders of magnitude faster than the fastest Tensorflow implementation of Logistic Regression and FFMs that we could come up with. It is an order of magnitude faster than Vowpal Wabbit for some specific use-cases.
>
> — [github.com/outbrain-inc/fwumious_wabbit/blob/b3435aa00a92be8e8e6038…](https://github.com/outbrain-inc/fwumious_wabbit/blob/b3435aa00a92be8e8e603830c1556b2f66c2ff9c/README.md)

> params = "-l 0.1 -b 25 --adaptive --sgd --loss_function logistic --link logistic --power_t 0.0 --l2 0.0 --hash all"
>
> — [github.com/outbrain-inc/fwumious_wabbit/blob/b3435aa00a92be8e8e6038…](https://github.com/outbrain-inc/fwumious_wabbit/blob/b3435aa00a92be8e8e603830c1556b2f66c2ff9c/benchmark/benchmark.py)

> [profile.release] debug = false lto = false panic = 'abort' codegen-units=1
>
> — [github.com/outbrain-inc/fwumious_wabbit/blob/b3435aa00a92be8e8e6038…](https://github.com/outbrain-inc/fwumious_wabbit/blob/b3435aa00a92be8e8e603830c1556b2f66c2ff9c/Cargo.toml)

> We were surprised to learn that formatting floating point  values for human readable output can take significant time compared to  making the prediction itself.
>
> — [github.com/outbrain-inc/fwumious_wabbit/blob/b3435aa00a92be8e8e6038…](https://github.com/outbrain-inc/fwumious_wabbit/blob/b3435aa00a92be8e8e603830c1556b2f66c2ff9c/SPEED.md)

> Neither the name
>
> — [github.com/outbrain-inc/fwumious_wabbit/blob/b3435aa00a92be8e8e6038…](https://github.com/outbrain-inc/fwumious_wabbit/blob/b3435aa00a92be8e8e603830c1556b2f66c2ff9c/LICENSE.md)

</details>
