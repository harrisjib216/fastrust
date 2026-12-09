# Omikuji (Parabel/Bonsai extreme multi-label classifier)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Classical machine learning (clustering, trees, regression)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (with Python bindings)` · `MIT` · 🟢 active

> Rust reimplementation of Parabel and Bonsai extreme multi-label tree classifiers that trains 1.3-1.7x (Parabel) and 2.6-4.6x (Bonsai) faster on four cores at the same precision.

| | |
|---|---|
| **Beats** | The original C++ Parabel implementation (Prabhu et al., 2018), and the original Bonsai implementation |
| **Claimed result** | Training time on a quad-core i7-6700, Parabel vs Omikuji (balanced, cluster.k=2): EURLex-4K 18s vs 14s, Amazon-670K 404s vs 234s, WikiLSHTC-325K 959s vs 659s, 'trains 1.3x to 1.7x faster' at equal P@1/3/5; Bonsai vs Omikuji (unbalanced k-means trees): EURLex-4K 87s vs 19s, Amazon-670K 5,759s vs 1,753s, WikiLSHTC-325K 11,156s vs 4,259s, 'training 2.6x to 4.6x faster' |
| **Workload** | Train partitioned label trees on three Extreme Classification Repository datasets (EURLex-4K, Amazon-670K, WikiLSHTC-325K) and score precision at 1/3/5 |
| **Metric** | Training wall-clock time, with P@1, P@3, P@5 |
| **Hardware** | Intel Core i7-6700 (quad-core), all cores allowed |
| **Measured** | 2019 |
| **Last commit** | 2026-10-12 |
| **Platforms** | Any Rust target; PyPI wheels for CPython 3.10-3.14 on manylinux x86_64, macOS universal2 and Windows |
| **Install** | cargo install omikuji --features cli, or pip install omikuji |
| **Links** | [repository](https://github.com/NatLibFi/omikuji) · [documentation](https://docs.rs/omikuji) · [benchmark](https://github.com/NatLibFi/omikuji/blob/5d5d54efdc96769047aa144cf3585c8d48135b25/README.md) |

## Verdict

On a quad-core i7-6700 Omikuji trained Parabel-style trees 1.3x (EURLex-4K, 18 s vs 14 s) to 1.7x (Amazon-670K, 404 s vs 234 s) faster than the C++ original with the same precision, and Bonsai-style trees 2.6x to 4.6x faster. The gain comes from parallelizing within each tree, whereas Parabel only runs one thread per tree (3 trees by default), so it holds or grows on more cores. The numbers date from 2019 on one machine, but the Parabel and Bonsai baselines have not changed since.

**Why tier C:** First-party runs on public XC-repository datasets with the CPU named and precision reported alongside time; no compiler versions, flags or run counts are given.

## Use it when

- You train extreme multi-label models (thousands to millions of labels) on a multi-core machine
- You use Annif or want Parabel/Bonsai-quality models from Python

## Skip it when

- You need deep-learning XMC methods (AttentionXML, transformers) that beat tree models on precision
- You only have as many cores as Parabel has trees, where the gap shrinks

## How it is fast

Parallelizes both across trees and within a tree (clustering and per-node linear classifiers run on a work-stealing pool), so it is not limited to one thread per tree like the C++ Parabel; sparse features and liblinear-style solvers are implemented natively.

## What it costs

- Memory use on the largest datasets is not reported

## Problems with the evidence

- 2019 measurements on one quad-core machine; never re-run
- Bonsai precision on the two large datasets is copied from the paper because the original could not finish prediction on that machine
- The speedup comes from using more cores than Parabel's default three trees

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> All tests below are run on a quad-core Intel® Core™ i7-6700 CPU, and we allowed as many cores to be utilized as possible.
>
> — [github.com/NatLibFi/omikuji/blob/5d5d54efdc96769047aa144cf3585c8d48…](https://github.com/NatLibFi/omikuji/blob/5d5d54efdc96769047aa144cf3585c8d48135b25/README.md)

> Compared to the [original implementation](http://manikvarma.org/code/Parabel/download.html) written in C++, which can only utilize the same number of CPU cores as the number of trees (3 by default), Omikuji maintains the same level of precision but trains 1.3x to 1.7x faster on our quad-core machine.
>
> — [github.com/NatLibFi/omikuji/blob/5d5d54efdc96769047aa144cf3585c8d48…](https://github.com/NatLibFi/omikuji/blob/5d5d54efdc96769047aa144cf3585c8d48135b25/README.md)

> |  EURLex-4K      	| P@1        	| 82.2    	| 82.1                                     	| |                 	| P@3        	| 68.8    	| 68.8                                     	| |                 	| P@5        	| 57.6    	| 57.7                                     	| |                 	| Train Time 	| 18s     	| 14s                                      	|
>
> — [github.com/NatLibFi/omikuji/blob/5d5d54efdc96769047aa144cf3585c8d48…](https://github.com/NatLibFi/omikuji/blob/5d5d54efdc96769047aa144cf3585c8d48135b25/README.md)

> | Amazon-670K     	| P@1        	| 44.9    	| 44.8                                     	| |                 	| P@3        	| 39.8    	| 39.8                                     	| |                 	| P@5        	| 36.0    	| 36.0                                     	| |                 	| Train Time 	| 404s    	| 234s                                     	|
>
> — [github.com/NatLibFi/omikuji/blob/5d5d54efdc96769047aa144cf3585c8d48…](https://github.com/NatLibFi/omikuji/blob/5d5d54efdc96769047aa144cf3585c8d48135b25/README.md)

> |  WikiLSHTC-325K 	| P@1        	| 65.0    	| 64.8                                     	| |                 	| P@3        	| 43.2    	| 43.1                                     	| |                 	| P@5        	| 32.0    	| 32.1                                     	| |                 	| Train Time 	| 959s    	| 659s                                     	|
>
> — [github.com/NatLibFi/omikuji/blob/5d5d54efdc96769047aa144cf3585c8d48…](https://github.com/NatLibFi/omikuji/blob/5d5d54efdc96769047aa144cf3585c8d48135b25/README.md)

> Omikuji also achieves the same precisions while training 2.6x to 4.6x faster on our quad-core machine.
>
> — [github.com/NatLibFi/omikuji/blob/5d5d54efdc96769047aa144cf3585c8d48…](https://github.com/NatLibFi/omikuji/blob/5d5d54efdc96769047aa144cf3585c8d48135b25/README.md)

> |  EURLex-4K      	| P@1        	| 82.8    	| 83.0                                                         	| |                 	| P@3        	| 69.4    	| 69.5                                                         	| |                 	| P@5        	| 58.1    	| 58.3                                                         	| |                 	| Train Time 	| 87s     	| 19s                     …
>
> — [github.com/NatLibFi/omikuji/blob/5d5d54efdc96769047aa144cf3585c8d48…](https://github.com/NatLibFi/omikuji/blob/5d5d54efdc96769047aa144cf3585c8d48135b25/README.md)

> | Amazon-670K     	| P@1        	| 45.5*   	| 45.6                                                         	| |                 	| P@3        	| 40.3*   	| 40.4                                                         	| |                 	| P@5        	| 36.5*   	| 36.6                                                         	| |                 	| Train Time 	| 5,759s  	| 1,753s                  …
>
> — [github.com/NatLibFi/omikuji/blob/5d5d54efdc96769047aa144cf3585c8d48…](https://github.com/NatLibFi/omikuji/blob/5d5d54efdc96769047aa144cf3585c8d48135b25/README.md)

> |  WikiLSHTC-325K 	| P@1        	| 66.6*   	| 66.6                                                         	| |                 	| P@3        	| 44.5*   	| 44.4                                                         	| |                 	| P@5        	| 33.0*   	| 33.0                                                         	| |                 	| Train Time 	| 11,156s 	| 4,259s                  …
>
> — [github.com/NatLibFi/omikuji/blob/5d5d54efdc96769047aa144cf3585c8d48…](https://github.com/NatLibFi/omikuji/blob/5d5d54efdc96769047aa144cf3585c8d48135b25/README.md)

> Since August 2026, the codebase is maintained by the National Library of Finland
>
> — [github.com/NatLibFi/omikuji/blob/5d5d54efdc96769047aa144cf3585c8d48…](https://github.com/NatLibFi/omikuji/blob/5d5d54efdc96769047aa144cf3585c8d48135b25/README.md)

</details>
