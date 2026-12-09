# Tango.rs (tango-bench, paired benchmarking harness)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Benchmark harnesses](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Benchmark harness that runs old and new code side by side in one process; in its author's A/A test its noise was 0.88% against Criterion's 7.78%.

| | |
|---|---|
| **Beats** | Criterion.rs comparing against a saved baseline (--baseline), with a 1-second measurement time |
| **Claimed result** | A/A test, binary_search, 2471 rounds on a t3.micro: standard deviation of the reported change, Tango 0.882980%, Criterion against a just-saved baseline 7.782736%, Criterion against the baseline saved at the start 12.156250%; median change 0.010000% vs -0.001600% vs -2.316900%. False-positive rate, Tango 34 of 2471 rounds (1.4%) vs Criterion just-saved baseline 173 (7.0%) and start baseline 1380 (55.8%) (derived from page data). Blog: stable results with just 100 iterations, compared to close to 1000 iterations without paired testing. README target: detect a 1% change within 1 second in 9 of 10 runs (no published test) |
| **Workload** | tango-compare exp5: Vec<u64>::binary_search on a sorted 1 Mi-element vector with random needles; two identical copies of the Tango binary compared with -t 1 (1 second), and Criterion at --confidence-level=0.99 and --measurement-time=1 compared against a baseline saved once at the start and against one saved just before; the three alternate in a loop |
| **Metric** | spread of the reported performance change between identical code, and the rate of falsely flagged changes |
| **Hardware** | AWS EC2 t3.micro (burstable, 2 vCPUs) |
| **Toolchain** | Not stated; the provisioning script installs the current stable Rust with rustup |
| **Measured** | 2026-05 |
| **Last commit** | 2026-10-16 |
| **Platforms** | Linux, macOS and Windows |
| **Install** | cargo add --dev tango-bench, with a [[bench]] target using harness = false; optional cargo-export to compare builds from different commits |
| **Links** | [repository](https://github.com/bazhenov/tango) · [documentation](https://docs.rs/tango-bench) · [benchmark](https://github.com/bazhenov/tango/blob/6226638e0b40a094e87e83ffd5da5aa66ddee26a/tango-compare/graph.ipynb) |

## Verdict

The author's own A/A experiment backs the lower-noise claim: comparing two identical builds of a binary-search benchmark on an AWS t3.micro over 2471 rounds, Tango's reported change had a standard deviation of 0.88% against 7.78% for Criterion with a freshly saved baseline and 12.16% against an older one, and it flagged 1.4% of rounds as significant against 7.0% and 55.8% (rates derived from page data). But it is one first-party microbenchmark on one burstable instance, the headline 'detect a 1% change within 1 second in 9 of 10 runs' has no published measurement, and the 10x-fewer-iterations figure comes from a 2023 blog example without hardware details.

**Why tier C:** First-party: the comparison harness, raw outputs and analysis notebook are public and name the instance type, but the Rust version is not stated and no one independent of the author has repeated it.

## Use it when

- Checking whether a change made code a few percent faster or slower, especially on noisy machines or shared CI runners
- Short benchmark runs in CI where Criterion's per-run drift produces false regressions

## Skip it when

- You want absolute timings, plots and history for one version rather than an A/B comparison
- Your benchmarks cannot be built as a shared object or loaded twice into one process
- You need evidence beyond one microbenchmark on one instance type: that is all that has been published

## How it is fast

Criterion measures one version, saves it, and later measures the other, so anything that changed in between (CPU frequency, other load, memory layout) shows up as a difference. Tango loads both builds into one process and alternates between them sample by sample on the same input, then tests the paired differences. Disturbances hit both sides about equally and cancel, so the difference has far lower variance and fewer iterations reach a stable answer.

## What it costs

- Reports relative change between two builds, not an absolute time for one
- Benchmarks must be exported as a binary that can also be loaded as a library; comparing two commits needs both builds on disk

## Problems with the evidence

- First-party experiment, one microbenchmark (binary search), one AWS t3.micro instance, Rust version not stated
- The false-positive rates are computed here from the raw exp5 output files; the notebook shows them only as a bar chart
- Criterion's worst numbers come from comparing against a baseline saved at the start of a long run; with a just-saved baseline its noise was lower (7.78% standard deviation) but still higher than Tango's
- Standard deviations are inflated by outliers (Criterion's maximum was 284.86%); Criterion's interquartile range was narrow but shifted by about -2.3%
- The 2023 blog numbers (100 vs about 1000 iterations) come from a single UTF-8 counting example on the author's machine
- No published test of the README's '1% within 1 second in 9 of 10 runs' sensitivity target

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-08</summary>

> experiment_path = "exp5"
>
> — [github.com/bazhenov/tango/blob/6226638e0b40a094e87e83ffd5da5aa66dde…](https://github.com/bazhenov/tango/blob/6226638e0b40a094e87e83ffd5da5aa66ddee26a/tango-compare/graph.ipynb)

> tango    criterion  criterion_paired count  2471.000000  2471.000000       2471.000000 mean      0.017345    -0.867871          0.092261 std       0.882980    12.156250          7.782736
>
> — [github.com/bazhenov/tango/blob/6226638e0b40a094e87e83ffd5da5aa66dde…](https://github.com/bazhenov/tango/blob/6226638e0b40a094e87e83ffd5da5aa66ddee26a/tango-compare/graph.ipynb)

> 50%       0.010000    -2.316900         -0.001600
>
> — [github.com/bazhenov/tango/blob/6226638e0b40a094e87e83ffd5da5aa66dde…](https://github.com/bazhenov/tango/blob/6226638e0b40a094e87e83ffd5da5aa66ddee26a/tango-compare/graph.ipynb)

> max      14.790000   284.860000        218.710000
>
> — [github.com/bazhenov/tango/blob/6226638e0b40a094e87e83ffd5da5aa66dde…](https://github.com/bazhenov/tango/blob/6226638e0b40a094e87e83ffd5da5aa66ddee26a/tango-compare/graph.ipynb)

> - t3.micro
>
> — [github.com/bazhenov/tango/blob/6226638e0b40a094e87e83ffd5da5aa66dde…](https://github.com/bazhenov/tango/blob/6226638e0b40a094e87e83ffd5da5aa66ddee26a/tango-compare/exp5/README.md)

> ./criterion --bench --baseline=main --confidence-level=0.99 --measurement-time=1 -n -v binary_search >> ./criterion.txt
>
> — [github.com/bazhenov/tango/blob/6226638e0b40a094e87e83ffd5da5aa66dde…](https://github.com/bazhenov/tango/blob/6226638e0b40a094e87e83ffd5da5aa66ddee26a/tango-compare/exp5/README.md)

> ./tango-1 compare ./tango-2 -t 1 -p -f binary_search >> ./tango.txt
>
> — [github.com/bazhenov/tango/blob/6226638e0b40a094e87e83ffd5da5aa66dde…](https://github.com/bazhenov/tango/blob/6226638e0b40a094e87e83ffd5da5aa66ddee26a/tango-compare/exp5/README.md)

> cp ./tango ./tango-1 cp ./tango ./tango-2
>
> — [github.com/bazhenov/tango/blob/6226638e0b40a094e87e83ffd5da5aa66dde…](https://github.com/bazhenov/tango/blob/6226638e0b40a094e87e83ffd5da5aa66ddee26a/tango-compare/run.sh)

> Both harnesses run the same benchmark on the same machine
>
> — [github.com/bazhenov/tango/blob/6226638e0b40a094e87e83ffd5da5aa66dde…](https://github.com/bazhenov/tango/blob/6226638e0b40a094e87e83ffd5da5aa66ddee26a/tango-compare/README.md)

> Tango is designed to have the capability to detect a 1% change in performance within just 1 second in at least 9 out of 10 test runs.
>
> — [github.com/bazhenov/tango/blob/6226638e0b40a094e87e83ffd5da5aa66dde…](https://github.com/bazhenov/tango/blob/6226638e0b40a094e87e83ffd5da5aa66ddee26a/README.md)

> When used with paired tests, it converges much faster, providing stable results with just 100 iterations, compared to close to 1000 iterations without paired testing.
>
> — [bazhenov.me/posts/paired-benchmarking/](https://www.bazhenov.me/posts/paired-benchmarking/)

> Remarkably, the results have flipped. The function being run last tends to have an advantage .
>
> — [bazhenov.me/posts/paired-benchmarking/](https://www.bazhenov.me/posts/paired-benchmarking/)

</details>
