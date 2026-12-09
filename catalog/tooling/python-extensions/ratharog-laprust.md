# laprust (Jonker-Volgenant linear assignment solver for NumPy)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust core with a NumPy/Cython Python API` · `MIT` · 🟢 active

> Rust Jonker-Volgenant assignment solver for Python; median 3.7-5.2x faster complete calls than SciPy's linear_sum_assignment, though tracking pipelines gain far less.

| | |
|---|---|
| **Beats** | SciPy 1.17.1 scipy.optimize.linear_sum_assignment (C++), called with the ordinary rectangular matrix for required assignment and a capped cost matrix for optional (rejectable) assignment |
| **Claimed result** | Median SciPy/laprust complete-call time ratio per environment: 3.67 to 4.66 for required assignment and 4.72 to 5.23 for optional assignment; more than 3% faster on all 102 required cases and on 163-165 of 166 optional cases. Tracking pipelines: SORT tracker updates near parity |
| **Workload** | Dense rectangular and square linear assignment problems over a size and sparsity sweep (302 cases, five inputs, three rounds each), called from Python with NumPy arrays; plus pedestrian (MOT) and microscopy cell-tracking pipelines with prepared detections. |
| **Metric** | time (median complete-call latency ratio vs SciPy) |
| **Hardware** | Intel Core i9-13900KS, single thread pinned to a performance core |
| **OS** | Windows and Linux (Balanced power scheme / powersave governor) |
| **Toolchain** | Python 3.11 and 3.14; laprust/lapcpp 1.2.0, LAPX 0.13.0, SciPy 1.17.1 |
| **Measured** | 2026-10 |
| **Last commit** | 2026-11-08 |
| **Platforms** | Python 3.9+ wheels for Windows, Linux and macOS |
| **Install** | pip install laprust |
| **Links** | [repository](https://github.com/rathaROG/laprust) · [documentation](https://github.com/rathaROG/laprust/blob/main/docs/api.md) · [benchmark](https://arxiv.org/html/2610.35948v3) |

## Verdict

The paper's campaign is unusually careful: complete Python calls (conversion, workspace, solve, output) timed over 302 cases in four Windows/Linux and Python 3.11/3.14 environments, with losses and ties reported. The Rust solver beats SciPy by more than 3% on all 102 required cases and on 163-165 of 166 optional ones, with median ratios of 3.67-4.66x (required) and 4.72-5.23x (optional) per environment. The gain shrinks in real pipelines: in pedestrian tracking, Centroid tracker updates keep a smaller advantage and SORT updates stay near parity, and some batch configurations lose to SciPy. The package and the paper share an author.

**Why tier A:** First-party, but the paper names the CPU, core pinning, power settings, OS/Python environments and every package version, reports losses, and publishes the benchmark campaign in a separate repository.

## Use it when

- Many dense assignment solves from Python (tracking, matching) where solver time dominates
- Rectangular problems with an unmatched-pair cost, which SciPy needs an expanded or capped matrix for

## Skip it when

- Assignment is a small part of the pipeline: SORT tracker updates stayed near parity
- Very sparse problems, where a sparse matcher can be the better baseline

## How it is fast

Solves rectangular and rejectable (cost-limited) assignment directly with Jonker-Volgenant initialization, column reduction and shortest augmenting paths, instead of padding to a square or capped matrix; reuses workspaces across calls and keeps float64 working arithmetic.

## What it costs

- A native extension with a different API from SciPy's (lapjv-style return values)

## Problems with the evidence

- First-party study (package author wrote the paper)
- Medians per environment, not pooled; one machine
- Different tie-breaking can change chosen pairs relative to SciPy

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> Against the matching compact SciPy reference, all three native implementations exceed a 3% advantage on all 102 required cases; JVRUST and JVCPP do so on 163–165 and 163–166 of 166 optional cases, respectively.
>
> — [arxiv.org/html/2610.35948v3](https://arxiv.org/html/2610.35948v3)

> Across the four separately summarized environments, JVRUST’s median ratio ranges from 3.67 3.67 to 4.66 4.66 for required assignment and 4.72 4.72 to 5.23 5.23 for optional assignment. These are medians over the selected cases within each environment, not pooled estimates.
>
> — [arxiv.org/html/2610.35948v3](https://arxiv.org/html/2610.35948v3)

> The required reference is ordinary rectangular SciPy; the optional reference is capped SciPy throughout the campaign.
>
> — [arxiv.org/html/2610.35948v3](https://arxiv.org/html/2610.35948v3)

> Primary timings cover complete calls: input conversion and representation construction where required, allocation/workspace handling, solving and pair output.
>
> — [arxiv.org/html/2610.35948v3](https://arxiv.org/html/2610.35948v3)

> Each native method has four update wins and four practical ties in each environment: Centroid gains attenuate relative to replay, while SORT updates remain near parity.
>
> — [arxiv.org/html/2610.35948v3](https://arxiv.org/html/2610.35948v3)

> These losses prevent interpreting a batch API or retained workspace as an unconditional speedup.
>
> — [arxiv.org/html/2610.35948v3](https://arxiv.org/html/2610.35948v3)

> Both operating-system records identify an Intel Core i9-13900KS. The launcher verifies that logical CPUs 0, 2, 4 and 6 belong to four distinct performance cores; single-threaded work uses CPU 0. Windows records the Balanced power scheme and Linux the powersave governor.
>
> — [arxiv.org/html/2610.35948v3](https://arxiv.org/html/2610.35948v3)

> A campaign evaluates laprust/lapcpp 1.2.0 and LAPX 0.13.0 in four Windows/Linux and Python environments.
>
> — [arxiv.org/html/2610.35948v3](https://arxiv.org/html/2610.35948v3)

> SciPy 1.17.0 manual. Experiments use version 1.17.1.
>
> — [arxiv.org/html/2610.35948v3](https://arxiv.org/html/2610.35948v3)

> laprust solves rectangular problems directly. With a finite `cost_limit`, it handles unmatched rows and columns implicitly. Neither operation allocates an expanded square cost matrix.
>
> — [github.com/rathaROG/laprust/blob/8ba2798ac23f6cecd7d7b55d1424a24df2…](https://github.com/rathaROG/laprust/blob/8ba2798ac23f6cecd7d7b55d1424a24df2e31250/README.md)

</details>
