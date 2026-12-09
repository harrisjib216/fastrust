# cassetter (HTTP cassette recording for Python tests)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PyO3, serde-saphyr for YAML) with a Python pytest plugin` · `MIT` · 🟢 active

> Rust-core drop-in for vcrpy/pytest-recording; 2-3x faster cassette loading and constant-time request matching (13.7x-1573.7x) in its own benchmark.

| | |
|---|---|
| **Beats** | vcrpy (VCR.py) with libyaml, its fastest configuration, as used through pytest-recording |
| **Claimed result** | 10 interactions: load 205 us vs 471 us (2.3x), match 0.9 us vs 12.6 us (13.7x), save 252 us vs 456 us (1.8x). 1000 interactions: load 18.1 ms vs 52.8 ms (2.9x), match 0.8 us vs 1.22 ms (1573.7x), save 6.5 ms vs 42.5 ms (6.5x). TOML cassettes load ~2.8x faster than YAML (18.6 ms vs 53 ms) but save slower (18.0 ms vs 10.7 ms) |
| **Workload** | Loading, matching a request against, and saving YAML cassettes of 10 and 1,000 recorded HTTP interactions, cassetter vs vcrpy with libyaml. |
| **Metric** | time per operation |
| **Toolchain** | Rust core built with lto = "thin" and codegen-units = 1 (versions not stated) |
| **Measured** | 2026-08 |
| **Last commit** | 2026-11-10 |
| **Platforms** | Python wheels on PyPI |
| **Install** | pip install cassetter |
| **Links** | [repository](https://github.com/Kludex/cassetter) · [documentation](https://kludex.github.io/cassetter/) · [benchmark](https://github.com/Kludex/cassetter/blob/9958630e27b4fc0a43317d5d1c6225ab6197a8ef/README.md) |

## Verdict

The README's table has cassetter loading cassettes 2.3x-2.9x faster, saving 1.8x-6.5x faster and matching requests 13.7x faster on a 10-interaction cassette and 1573.7x on a 1,000-interaction one, where vcrpy's per-request linear scan grows with cassette size.

**Why tier C:** First-party; the benchmark scripts (benchmarks/bench.py, bench_formats.py) are in the repository, but no hardware, Python version or date is given.

## Use it when

- Your test suite replays large cassettes with many requests each, where vcrpy's matching cost grows with cassette size
- You want cassette loading that cannot execute code: vcrpy uses an unsafe YAML loader

## Skip it when

- Your cassettes are tiny and few: load and save gains are about 2x on microsecond operations
- You rely on vcrpy features or custom serializers cassetter does not implement

## How it is fast

Cassettes are parsed in Rust with serde-saphyr, and a method+URI index is built once per cassette, so matching is a lookup against interactions Rust already holds rather than vcrpy's linear scan of Python objects per request.

## What it costs

- Native wheels instead of pure Python
- TOML cassettes load faster but save slower than YAML

## Problems with the evidence

- First-party numbers with no machine or Python version; the README says only the ratios are portable
- Load speedup depends on cassette shape (many small interactions is the hardest case for the parser)

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Cassetter's Rust core is faster than vcrpy (compared against vcrpy with libyaml, its fastest configuration).
>
> — [github.com/Kludex/cassetter/blob/9958630e27b4fc0a43317d5d1c6225ab61…](https://github.com/Kludex/cassetter/blob/9958630e27b4fc0a43317d5d1c6225ab6197a8ef/README.md)

>   10 interactions   load              205 us       471 us       2.3x   match             0.9 us       12.6 us      13.7x   save              252 us       456 us       1.8x
>
> — [github.com/Kludex/cassetter/blob/9958630e27b4fc0a43317d5d1c6225ab61…](https://github.com/Kludex/cassetter/blob/9958630e27b4fc0a43317d5d1c6225ab6197a8ef/README.md)

>   1000 interactions   load              18.1 ms      52.8 ms      2.9x   match             0.8 us       1.22 ms      1573.7x   save              6.5 ms       42.5 ms      6.5x
>
> — [github.com/Kludex/cassetter/blob/9958630e27b4fc0a43317d5d1c6225ab61…](https://github.com/Kludex/cassetter/blob/9958630e27b4fc0a43317d5d1c6225ab6197a8ef/README.md)

> TOML cassettes (`.toml`) load ~2.8x faster than YAML and produce ~12% smaller files (at the cost of slower saves):
>
> — [github.com/Kludex/cassetter/blob/9958630e27b4fc0a43317d5d1c6225ab61…](https://github.com/Kludex/cassetter/blob/9958630e27b4fc0a43317d5d1c6225ab6197a8ef/README.md)

>   save                10.7 ms      18.0 ms
>
> — [github.com/Kludex/cassetter/blob/9958630e27b4fc0a43317d5d1c6225ab61…](https://github.com/Kludex/cassetter/blob/9958630e27b4fc0a43317d5d1c6225ab6197a8ef/README.md)

>   load                53 ms        18.6 ms
>
> — [github.com/Kludex/cassetter/blob/9958630e27b4fc0a43317d5d1c6225ab61…](https://github.com/Kludex/cassetter/blob/9958630e27b4fc0a43317d5d1c6225ab6197a8ef/README.md)

> Absolute timings are machine dependent; the speedup ratios are the portable part.
>
> — [github.com/Kludex/cassetter/blob/9958630e27b4fc0a43317d5d1c6225ab61…](https://github.com/Kludex/cassetter/blob/9958630e27b4fc0a43317d5d1c6225ab6197a8ef/README.md)

</details>
