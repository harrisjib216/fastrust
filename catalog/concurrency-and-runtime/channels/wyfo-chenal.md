# chenal (bounded MPSC/SPSC/MPMC channels)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Channels](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Bounded channels claiming 2x crossbeam_channel and 1.5-10x tachyonix, stated as ratios without published results.

| | |
|---|---|
| **Beats** | crossbeam_channel (the implementation behind std::sync::mpsc), tokio::sync::mpsc, tachyonix and kanal |
| **Claimed result** | 2x faster than crossbeam_channel on average (its own benchmark); 1.5x to 10x faster in tachyonix's benchmark; 3x faster on average in kanal's benchmark |
| **Workload** | The benchmark suites of crossbeam_channel, tachyonix and kanal |
| **Metric** | throughput (ratios only) |
| **Last commit** | 2026-06-08 |
| **Platforms** | Any with atomics; sync and async APIs |
| **Install** | cargo add chenal |
| **Links** | [repository](https://github.com/wyfo/chenal) · [documentation](https://docs.rs/chenal) · [benchmark](https://github.com/wyfo/chenal/blob/2f93de8344a733b10e54613fa0c9335ec7f57e84/README.md) |

## Verdict

The README gives only ratios from other crates' benchmark suites: 2x faster than crossbeam_channel on average, 1.5x to 10x faster in tachyonix's benchmark and 3x faster on average in kanal's. No results, machine, toolchain or date are published, and against tokio's mpsc there is only a qualitative claim. The design argument (at most one atomic RMW per operation) is plausible, but the numbers cannot be checked from the page.

**Why tier D:** First-party ratios only; the benchmark harness is in the repository but no results or hardware are given.

## Use it when

- You want bounded channels usable from both sync and async code and can benchmark them on your own workload

## Skip it when

- You need unbounded channels (not provided yet)
- You need a mature, audited channel; this is an alpha

## How it is fast

At most one atomic read-modify-write per send or receive in the hot path, slots never written by the receiver, waiting primitives whose hot path is a single atomic load, and hot paths inlined with type-erased cold paths.

## What it costs

- Capacity limited to 2^31 on 64-bit platforms

## Problems with the evidence

- Ratios only, from other crates' benchmark suites; no results, hardware or date
- Alpha, bounded channels only
- The MPMC and SPMC algorithms rely on behaviour the README calls undefined in the Rust memory model

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> On its own benchmark, `chenal` is 2x faster than `crossbeam_channel` on average.
>
> — [github.com/wyfo/chenal/blob/2f93de8344a733b10e54613fa0c9335ec7f57e8…](https://github.com/wyfo/chenal/blob/2f93de8344a733b10e54613fa0c9335ec7f57e84/README.md)

> In `tachyonix`'s own benchmark, `chenal` is between 1.5x and 10x faster.
>
> — [github.com/wyfo/chenal/blob/2f93de8344a733b10e54613fa0c9335ec7f57e8…](https://github.com/wyfo/chenal/blob/2f93de8344a733b10e54613fa0c9335ec7f57e84/README.md)

> In `kanal`'s own benchmark, `chenal` is 3x faster on average.
>
> — [github.com/wyfo/chenal/blob/2f93de8344a733b10e54613fa0c9335ec7f57e8…](https://github.com/wyfo/chenal/blob/2f93de8344a733b10e54613fa0c9335ec7f57e84/README.md)

> MPMC and SPMC channels' algorithms rely on an **undefined behavior** in the Rust memory model
>
> — [github.com/wyfo/chenal/blob/2f93de8344a733b10e54613fa0c9335ec7f57e8…](https://github.com/wyfo/chenal/blob/2f93de8344a733b10e54613fa0c9335ec7f57e84/README.md)

</details>
