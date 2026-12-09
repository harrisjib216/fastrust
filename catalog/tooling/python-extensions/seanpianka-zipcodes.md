# zipcodes (US ZIP code lookup, Python package)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PyO3) with the dataset compiled in; also a Rust crate` · `MIT` · 🟢 active

> US ZIP code lookup whose 2.0 Rust rewrite cut per-call times from milliseconds to tens or hundreds of microseconds against the old pure-Python version, with the same API.

| | |
|---|---|
| **Beats** | zipcodes 1.x, the same package's earlier pure-Python implementation |
| **Claimed result** | 1.x (pure Python) vs 2.0 (Rust): import ~330 ms vs ~5 ms (dataset then loads on first query, ~200 ms); is_real ~4.2 ms vs ~0.03 ms; matching ~4.2 ms vs ~0.3 ms; similar_to ~7.2 ms vs ~0.3 ms; filter_by(state="TX") ~9.7 ms vs ~3.7 ms; about 140x, 14x, 24x and 2.6x (derived from page data) |
| **Workload** | Single calls of the package's public functions (is_real, matching, similar_to, filter_by) and the module import, in CPython. |
| **Metric** | latency per call |
| **Measured** | 2026-06 |
| **Last commit** | 2026-11-01 |
| **Platforms** | Prebuilt wheels for Linux, macOS and Windows |
| **Install** | pip install zipcodes (or cargo add zipcodes) |
| **Links** | [repository](https://github.com/seanpianka/zipcodes) · [documentation](https://pypi.org/project/zipcodes/) · [benchmark](https://github.com/seanpianka/zipcodes/blob/6a1a2a8d4438c71fcb43b4bbc35e1dcb814a2719/README.md) |

## Verdict

The README gives approximate per-call timings for the 1.x Python version and the 2.0 Rust rewrite: lookups fell from about 4-10 ms to 0.03-3.7 ms, and import from about 330 ms to 5 ms, with the dataset load deferred to the first query (about 200 ms).

**Why tier C:** First-party approximate timings with no hardware, Python version or benchmark script stated.

## Use it when

- You validate or look up many ZIP codes in a Python process
- You import zipcodes in short-lived processes that may never query it

## Skip it when

- You make one lookup per process: the first query still pays about 200 ms to load the dataset
- Your bottleneck is filter_by over large result sets, which improved only about 2.6x

## How it is fast

The bz2-compressed dataset is compiled into the extension module and decompressed lazily on the first query, and lookups run in Rust over that in-memory data instead of over Python dicts loaded at import.

## What it costs

- Native wheels instead of a pure-Python package
- The dataset is frozen into each release, so data updates need a new package version

## Problems with the evidence

- Approximate (~) first-party figures with no machine or method given
- The import gain is mostly deferral: the dataset load moves from import to the first query

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> | Operation | 1.x (pure Python) | 2.0 (Rust) |
>
> — [github.com/seanpianka/zipcodes/blob/6a1a2a8d4438c71fcb43b4bbc35e1dc…](https://github.com/seanpianka/zipcodes/blob/6a1a2a8d4438c71fcb43b4bbc35e1dcb814a2719/README.md)

> | `import zipcodes` | ~330 ms (loads dataset) | ~5 ms (dataset loads lazily on first query, ~200 ms) |
>
> — [github.com/seanpianka/zipcodes/blob/6a1a2a8d4438c71fcb43b4bbc35e1dc…](https://github.com/seanpianka/zipcodes/blob/6a1a2a8d4438c71fcb43b4bbc35e1dcb814a2719/README.md)

> | `is_real("06903")` | ~4.2 ms | ~0.03 ms |
>
> — [github.com/seanpianka/zipcodes/blob/6a1a2a8d4438c71fcb43b4bbc35e1dc…](https://github.com/seanpianka/zipcodes/blob/6a1a2a8d4438c71fcb43b4bbc35e1dcb814a2719/README.md)

> | `matching("77429")` | ~4.2 ms | ~0.3 ms |
>
> — [github.com/seanpianka/zipcodes/blob/6a1a2a8d4438c71fcb43b4bbc35e1dc…](https://github.com/seanpianka/zipcodes/blob/6a1a2a8d4438c71fcb43b4bbc35e1dcb814a2719/README.md)

> | `similar_to("1018")` | ~7.2 ms | ~0.3 ms |
>
> — [github.com/seanpianka/zipcodes/blob/6a1a2a8d4438c71fcb43b4bbc35e1dc…](https://github.com/seanpianka/zipcodes/blob/6a1a2a8d4438c71fcb43b4bbc35e1dcb814a2719/README.md)

> | `filter_by(state="TX")` | ~9.7 ms | ~3.7 ms |
>
> — [github.com/seanpianka/zipcodes/blob/6a1a2a8d4438c71fcb43b4bbc35e1dc…](https://github.com/seanpianka/zipcodes/blob/6a1a2a8d4438c71fcb43b4bbc35e1dcb814a2719/README.md)

> - Implemented in Rust; the dataset is compiled into the extension module and   decompressed lazily on first query, so `import zipcodes` is effectively free.
>
> — [github.com/seanpianka/zipcodes/blob/6a1a2a8d4438c71fcb43b4bbc35e1dc…](https://github.com/seanpianka/zipcodes/blob/6a1a2a8d4438c71fcb43b4bbc35e1dcb814a2719/README.md)

</details>
