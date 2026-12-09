# rosu-pp (osu! difficulty and performance calculation)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Game rules, scoring and difficulty calculation](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Rust port of osu!lazer's star rating and pp calculators for all four modes; about 6-7x faster than the C# originals in its author's 100-map benchmark.

| | |
|---|---|
| **Beats** | osu!lazer's own C# difficulty and performance calculators (osu.Game rulesets) |
| **Claimed result** | Median over 100 random maps: decoding 325.18ms (osu!lazer) vs 46.03ms, difficulties 568.63ms vs 82.11ms, performances 256.00µs vs 40.57µs; about 7.1x, 6.9x and 6.3x (derived from page data) |
| **Workload** | 100 random .osu beatmaps: decode all maps; compute difficulty attributes for all; compute performance attributes from those |
| **Metric** | Wall time per pass over all 100 maps, median of 10-pass chunks over 10 s |
| **Measured** | 2024-12-03 |
| **Last commit** | 2026-04-12 |
| **Platforms** | Any Rust target |
| **Install** | cargo add rosu-pp |
| **Links** | [repository](https://github.com/MaxOhn/rosu-pp) · [documentation](https://docs.rs/rosu-pp) · [benchmark](https://github.com/MaxOhn/rosu-pp/blob/27a67242cad155a2767f5a25a423ca4ec3e3c274/README.md) |

## Verdict

The author's benchmark runs the same 100 maps through osu!lazer's C# calculators and rosu-pp with matching harnesses: decoding 325.18 vs 46.03 ms, difficulty 568.63 vs 82.11 ms and performance 256.00 vs 40.57 µs, roughly 6-7x faster. Both harnesses are public and warm up before timing. The machine and .NET version are not given. The C# harness also swaps its Median and Mean labels, and its decimal formatting can misprint; neither changes the size of the gap. The README notes that release builds differ from osu!lazer in the last floating-point digits.

**Why tier C:** Both harnesses are published as a gist, but no hardware, OS or toolchain versions; first-party.

## Use it when

- Bots, score trackers or private servers that compute pp for many scores
- You need gradual (per-hit) difficulty or pp during a replay

## Skip it when

- You need bit-identical values to osu!lazer in release builds
- You already run inside .NET and call osu!lazer's calculators directly

## How it is fast

A faithful port compiled ahead of time, with a lean .osu parser that keeps only what the calculators need and no .NET object model or JIT warm-up.

## What it costs

- Has to track osu!lazer's algorithm changes; each rosu-pp version targets one osu!lazer commit

## Problems with the evidence

- Machine and .NET version not stated
- The C# harness prints its mean under the Median label and vice versa
- First-party benchmark

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> snuck in wherever possible, providing a significantly faster runtime than the native C# code.
>
> — [github.com/MaxOhn/rosu-pp/blob/27a67242cad155a2767f5a25a423ca4ec3e3…](https://github.com/MaxOhn/rosu-pp/blob/27a67242cad155a2767f5a25a423ca4ec3e3c274/README.md)

> osu!lazer: Decoding maps:            Median: 325.18ms | Mean: 325.50ms Calculating difficulties: Median: 568.63ms | Mean: 575.97ms Calculating performances: Median: 256.00µs | Mean: 240.40µs
>
> — [github.com/MaxOhn/rosu-pp/blob/27a67242cad155a2767f5a25a423ca4ec3e3…](https://github.com/MaxOhn/rosu-pp/blob/27a67242cad155a2767f5a25a423ca4ec3e3c274/README.md)

> rosu-pp: Decoding maps:            Median: 46.03ms | Mean: 47.13ms Calculating difficulties: Median: 82.11ms | Mean: 84.27ms Calculating performances: Median: 40.57µs | Mean: 43.41µs
>
> — [github.com/MaxOhn/rosu-pp/blob/27a67242cad155a2767f5a25a423ca4ec3e3…](https://github.com/MaxOhn/rosu-pp/blob/27a67242cad155a2767f5a25a423ca4ec3e3c274/README.md)

> values that matched osu!lazer perfectly down to the last decimal place.
>
> — [github.com/MaxOhn/rosu-pp/blob/27a67242cad155a2767f5a25a423ca4ec3e3…](https://github.com/MaxOhn/rosu-pp/blob/27a67242cad155a2767f5a25a423ca4ec3e3c274/README.md)

> // 100 random map ids
>
> — [gist.githubusercontent.com/MaxOhn/625af10011f6d7e13a171b08ccf959ff/…](https://gist.githubusercontent.com/MaxOhn/625af10011f6d7e13a171b08ccf959ff/raw/77f8530055db708c683126e182b82d33ef907dfc/main.rs)

> Console.WriteLine($"Median: {FormatTimeSpan(mean)} | Mean: {FormatTimeSpan(median)}");
>
> — [gist.githubusercontent.com/MaxOhn/625af10011f6d7e13a171b08ccf959ff/…](https://gist.githubusercontent.com/MaxOhn/625af10011f6d7e13a171b08ccf959ff/raw/77f8530055db708c683126e182b82d33ef907dfc/Program.cs)

</details>
