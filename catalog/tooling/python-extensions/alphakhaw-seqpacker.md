# SeqPacker

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust with PyO3 bindings` · `MIT` · 🟢 active

> A Rust bin-packing library for LLM sequence packing with Python bindings, ~400x-1,900x faster than pure-Python packers and 1.2x-1.5x faster than C++ LightBinPack.

| | |
|---|---|
| **Beats** | Pure-Python bin packers used for LLM sequence packing (binpacking, prtpy, a greedy FFD), and LightBinPack (C++ with Python bindings) |
| **Claimed result** | vs LightBinPack (C++) ~1.2-1.5x faster at equal (98.76%) efficiency; vs greedy_ffd (Python) ~400x; vs binpacking (Python) ~1,700x; vs prtpy (Python) ~1,900x, all at equal packing efficiency |
| **Workload** | Packing 10,000 sequence lengths into fixed-capacity bins on real-world length distributions (Alpaca, UltraChat, C4) and synthetic ones, called from Python, comparing time and packing efficiency across packages and algorithms. |
| **Metric** | time |
| **Measured** | 2026 |
| **Last commit** | 2026-08-25 |
| **Platforms** | Linux, macOS, Windows; Python 3.9-3.13 |
| **Install** | pip install seqpacker (or cargo add seqpacker for the Rust crate) |
| **Links** | [repository](https://github.com/AlphaKhaw/seqpacker) · [documentation](https://docs.rs/seqpacker) · [benchmark](https://github.com/AlphaKhaw/seqpacker/blob/226a96cc072c2f97bf0f761e92c6c6dd98377042/README.md) |

## Verdict

On 10,000-sequence workloads the Rust core packs with the same efficiency as the Python packages while taking well under a millisecond, so the ~400x to ~1,900x figures against pure-Python packers follow from replacing interpreted loops with an O(N log L) compiled algorithm, and the 1.2x-1.5x margin over the C++ LightBinPack is a like-for-like comparison. The numbers are first-party and the absolute savings are seconds per batch of sequences, not hours.

**Why tier C:** First-party; the benchmark harness and the dashboard's raw result files are in the repository, but no hardware, OS or Python/rustc versions are stated.

## Use it when

- LLM training or fine-tuning pipelines that pack variable-length sequences in Python with binpacking or prtpy
- Packing that has to run per batch or in streaming fashion, where seconds per call add up

## Skip it when

- Packing is done once offline on small datasets, where a pure-Python packer's seconds don't matter
- You already use LightBinPack and its speed is enough: the margin there is modest

## How it is fast

The default Optimized Best-Fit Decreasing algorithm sorts lengths with a counting sort (O(N) instead of a comparison sort) and answers best-fit queries with a capacity-indexed segment tree in O(log L), using integer-only arithmetic and SmallVec bins; the Python layer passes NumPy arrays without copying. Large inputs can use a Rayon-parallel variant.

## What it costs

- A compiled extension wheel instead of a pure-Python dependency
- Integer lengths and a fixed capacity only

## Problems with the evidence

- No hardware or software versions stated
- The large multiples compare compiled code with pure-Python implementations; the like-for-like native comparison is the 1.2x-1.5x against LightBinPack
- Absolute times for 10,000 sequences are about a millisecond for SeqPacker against seconds for the Python packers in the dashboard data, so the benefit depends on how often packing runs

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-08</summary>

> | vs LightBinPack (C++) | ~1.2-1.5x faster | Equal (98.76%) |
>
> — [github.com/AlphaKhaw/seqpacker/blob/226a96cc072c2f97bf0f761e92c6c6d…](https://github.com/AlphaKhaw/seqpacker/blob/226a96cc072c2f97bf0f761e92c6c6dd98377042/README.md)

> | vs greedy_ffd (Python) | ~400x faster | Equal |
>
> — [github.com/AlphaKhaw/seqpacker/blob/226a96cc072c2f97bf0f761e92c6c6d…](https://github.com/AlphaKhaw/seqpacker/blob/226a96cc072c2f97bf0f761e92c6c6dd98377042/README.md)

> | vs binpacking (Python) | ~1,700x faster | Equal |
>
> — [github.com/AlphaKhaw/seqpacker/blob/226a96cc072c2f97bf0f761e92c6c6d…](https://github.com/AlphaKhaw/seqpacker/blob/226a96cc072c2f97bf0f761e92c6c6dd98377042/README.md)

> | vs prtpy (Python) | ~1,900x faster | Equal |
>
> — [github.com/AlphaKhaw/seqpacker/blob/226a96cc072c2f97bf0f761e92c6c6d…](https://github.com/AlphaKhaw/seqpacker/blob/226a96cc072c2f97bf0f761e92c6c6dd98377042/README.md)

> > Benchmarked on 10,000 sequences across real-world datasets (Alpaca, UltraChat, C4).
>
> — [github.com/AlphaKhaw/seqpacker/blob/226a96cc072c2f97bf0f761e92c6c6d…](https://github.com/AlphaKhaw/seqpacker/blob/226a96cc072c2f97bf0f761e92c6c6dd98377042/README.md)

> 1. **Counting sort** — O(N) instead of comparison sort O(N log N)
>
> — [github.com/AlphaKhaw/seqpacker/blob/226a96cc072c2f97bf0f761e92c6c6d…](https://github.com/AlphaKhaw/seqpacker/blob/226a96cc072c2f97bf0f761e92c6c6dd98377042/docs/performance.md)

> 2. **Capacity-indexed segment tree** — O(log L) best-fit queries instead of O(log B)
>
> — [github.com/AlphaKhaw/seqpacker/blob/226a96cc072c2f97bf0f761e92c6c6d…](https://github.com/AlphaKhaw/seqpacker/blob/226a96cc072c2f97bf0f761e92c6c6dd98377042/docs/performance.md)

> LLM training pipelines pad every sequence to the longest in the batch.
>
> — [users.rust-lang.org/t/seqpacker-11-bin-packing-algorithms-in-rust-f…](https://users.rust-lang.org/t/seqpacker-11-bin-packing-algorithms-in-rust-for-llm-sequence-packing-my-first-rust-project/139252)

</details>
