# sequence_align (Python global sequence alignment with a Rust core)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust core with PyO3 bindings, built with maturin` · `Apache-2.0` · 🟢 active

> A Python alignment package with a Rust core; its own charts show it slower than Biopython's C aligner but using far less memory in Hirschberg mode.

| | |
|---|---|
| **Beats** | Biopython 1.80: Align.PairwiseAligner (C) and the older pairwise2.align.globalms; the charts also include alignment 1.0.10, minineedle 3.0.2, nwalign3 0.1.2 and pyseq-align 1.0.2 |
| **Claimed result** | README (charts only): random A/C/G/T sequences with 10% of characters perturbed, run sequentially on an AWS R5.4 instance with 16 cores and 128 GB of memory; runtime 'comparable to some other toolkits', memory 'best-in-class'. Read from the charts: Biopython's PairwiseAligner is faster at every size, pairwise2.align.globalms is slower, and Hirschberg's peak memory stays roughly flat while the others grow quadratically |
| **Workload** | Global pairwise alignment of two nucleotide sequences, one random and one a copy with 10% of characters deleted, inserted or replaced, at lengths from tens of elements up to the largest each toolkit could finish; sequence_align is run with Needleman-Wunsch and with Hirschberg. |
| **Metric** | time (average runtime) and peak memory |
| **Hardware** | AWS EC2 r5 instance ('R5.4' in the README; 16 cores, 128 GB) |
| **Measured** | 2023-04 |
| **Last commit** | 2026-04-13 |
| **Platforms** | CPython 3.10-3.14 wheels (abi3) |
| **Install** | pip install sequence_align |
| **Links** | [repository](https://github.com/kensho-technologies/sequence_align) · [documentation](https://blog.kensho.com/introducing-sequence-align-an-open-source-python-rust-toolkit-for-efficient-sequence-alignment-ccdce71d04c7) · [benchmark](https://github.com/kensho-technologies/sequence_align/blob/64a0ccaabeca92a2795c1e1f2bfb058082aeda17/README.md) |

## Verdict

The README itself only claims speed 'comparable to some other toolkits', and its runtime chart shows Biopython's C PairwiseAligner faster than both sequence_align algorithms at every size; sequence_align beats the pure-Python pairwise2 and the slower packages. The real win is memory: read from the chart, the Hirschberg mode stays under a hundred MiB at the largest size while PairwiseAligner and the Needleman-Wunsch implementations climb into the GiB range.

**Why tier D:** First-party, results only as chart images, and the benchmark script is not in the repository; the instance type is stated.

## Use it when

- You align long sequences and memory, not time, is the limit: Hirschberg mode keeps memory nearly flat
- You align tokens from a large vocabulary (words, labels) rather than nucleotides or amino acids

## Skip it when

- You want the fastest global alignment from Python: Biopython's PairwiseAligner was faster at every size in the authors' own chart
- You need local alignment, affine gap tuning or substitution matrices beyond what the package exposes

## How it is fast

The dynamic-programming alignment runs in Rust over integer-encoded tokens, so any vocabulary (words, speaker tags) works without the alphabet limits of nucleotide-specific tools. Hirschberg's divide-and-conquer variant keeps only O(min(M, N)) of the score matrix in memory, which is where the memory advantage comes from; time stays O(M*N) like Needleman-Wunsch.

## What it costs

- Hirschberg trades extra recomputation for its small memory footprint
- A compiled extension: platforms without a wheel need a Rust toolchain

## Problems with the evidence

- Results are only in chart images; any number read from them is approximate
- The benchmark script isn't in the repository, and the run date isn't stated; the date here is that of the April 2023 announcement
- 'R5.4' is not an exact EC2 instance name; 16 cores and 128 GB match r5.4xlarge
- Each toolkit was run sequentially; parallel throughput was not measured

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-08</summary>

> All tests below were conducted sequentially on a [AWS R5.4 instance](https://aws.amazon.com/ec2/instance-types/r5/) with 16 cores and 128 GB of memory. The pair of sequences for alignment consist of a character sequence of randomly selected A/C/G/T nucleotide bases along with another that is identical, except with 10% of the characters randomly perturbed by deletion, insertion of another randomly-…
>
> — [github.com/kensho-technologies/sequence_align/blob/64a0ccaabeca92a2…](https://github.com/kensho-technologies/sequence_align/blob/64a0ccaabeca92a2795c1e1f2bfb058082aeda17/README.md)

> As one can see, while `sequence_align` is comparable to some other toolkits in terms of speed, its memory performance is **best-in-class**, even when compared to toolkits using the same algorithm, such as Needleman-Wunsch being used in `pyseq-align`.
>
> — [github.com/kensho-technologies/sequence_align/blob/64a0ccaabeca92a2…](https://github.com/kensho-technologies/sequence_align/blob/64a0ccaabeca92a2795c1e1f2bfb058082aeda17/README.md)

> A modification of Needleman-Wunsch with the same `O(M*N)` time complexity but only `O(min{M, N})` space, making it an appealing option for memory-limited applications or extremely large sequences.
>
> — [github.com/kensho-technologies/sequence_align/blob/64a0ccaabeca92a2…](https://github.com/kensho-technologies/sequence_align/blob/64a0ccaabeca92a2795c1e1f2bfb058082aeda17/README.md)

> <p><img width="800px" src="https://raw.githubusercontent.com/kensho-technologies/sequence_align/main/docs/images/runtime_benchmark.png"></p>
>
> — [github.com/kensho-technologies/sequence_align/blob/64a0ccaabeca92a2…](https://github.com/kensho-technologies/sequence_align/blob/64a0ccaabeca92a2795c1e1f2bfb058082aeda17/README.md)

> Max memory usage comparison of toolkits tested. Some setups (e.g., Biopython pairwise2.align.globalms) run out of memory at higher scales, so their lines terminate early.
>
> — [blog.kensho.com/introducing-sequence-align-an-open-source-python-ru…](https://blog.kensho.com/introducing-sequence-align-an-open-source-python-rust-toolkit-for-efficient-sequence-alignment-ccdce71d04c7)

> requires = ["maturin>=1.0,<2.0"]
>
> — [github.com/kensho-technologies/sequence_align/blob/64a0ccaabeca92a2…](https://github.com/kensho-technologies/sequence_align/blob/64a0ccaabeca92a2795c1e1f2bfb058082aeda17/pyproject.toml)

</details>
