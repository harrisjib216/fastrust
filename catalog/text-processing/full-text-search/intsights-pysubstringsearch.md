# PySubstringSearch (suffix-array substring search for Python, in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Full-text search](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust (PyO3, rayon) with libsais (C) for suffix-array construction` · `MIT` · 🟢 active

> A suffix-array substring index for Python whose 95-4100x over ripgrep compares indexed lookups with full scans, without the index build cost.

| | |
|---|---|
| **Beats** | ripgrep through ripgrepy, scanning the raw file |
| **Claimed result** | 500MB: 'google' 497µs vs ripgrepy 47.2ms (95x), 'text_two' 14.9µs vs 44.7ms (3000x); 6000mb: 10.1ms vs 900ms (89.1x), 200µs vs 820ms (4100x); index build time not included |
| **Workload** | Substring search over a large text file (prebuilt index vs raw scan) |
| **Metric** | time per query |
| **Last commit** | 2026-11-02 |
| **Platforms** | CPython wheels |
| **Install** | pip install PySubstringSearch |
| **Links** | [repository](https://github.com/Intsights/PySubstringSearch) · [documentation](https://pypi.org/project/PySubstringSearch/) · [benchmark](https://github.com/Intsights/PySubstringSearch/blob/68e69487e83936277fc0ca70ab2a5ab72022656c/README.md#performance) |

## Verdict

The 95x-4100x 'Improvement Factor' compares a lookup in a prebuilt suffix-array index (reader.search) with ripgrepy, which launches the ripgrep binary as a subprocess, scans the whole unindexed file and has its output split in Python. The time and disk space needed to build the index with the Writer are not reported, so the figures only hold for repeated queries over a static corpus already indexed. Searches run in parallel with rayon over index chunks. No harness, hardware or run count is published. The second table is headed '7500MB File' but its rows say '6000mb'. Result counts match on both sides.

**Why tier D:** First-party README table with no script or hardware; index build cost omitted.

## Use it when

- You run many substring queries over a large corpus that rarely changes

## Skip it when

- You search a file once or the data changes often (ripgrep needs no index)

## How it is fast

Builds a suffix array once with libsais, then answers each query by binary search over the index chunks in parallel.

## What it costs

- An index file must be built and stored before searching

## Problems with the evidence

- Index build time and size not reported
- Baseline runs a subprocess
- No hardware or harness

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> | [ripgrepy](https://pypi.org/project/ripgrepy/) | Ripgrepy('google', '500mb').run().as_string.split('\n') | 47.2ms | 5943 | 1.0x |
>
> — [github.com/Intsights/PySubstringSearch/blob/68e69487e83936277fc0ca7…](https://github.com/Intsights/PySubstringSearch/blob/68e69487e83936277fc0ca70ab2a5ab72022656c/README.md)

> | [PySubstringSearch](https://github.com/Intsights/PySubstringSearch) | reader.search('google') | 497µs | 5943 | 95x |
>
> — [github.com/Intsights/PySubstringSearch/blob/68e69487e83936277fc0ca7…](https://github.com/Intsights/PySubstringSearch/blob/68e69487e83936277fc0ca70ab2a5ab72022656c/README.md)

> | [ripgrepy](https://pypi.org/project/ripgrepy/) | Ripgrepy('text_two', '500mb').run().as_string.split('\n') | 44.7ms | 159 | 1.0x |
>
> — [github.com/Intsights/PySubstringSearch/blob/68e69487e83936277fc0ca7…](https://github.com/Intsights/PySubstringSearch/blob/68e69487e83936277fc0ca70ab2a5ab72022656c/README.md)

> | [PySubstringSearch](https://github.com/Intsights/PySubstringSearch) | reader.search('text_two') | 14.9µs | 159 | 3000x |
>
> — [github.com/Intsights/PySubstringSearch/blob/68e69487e83936277fc0ca7…](https://github.com/Intsights/PySubstringSearch/blob/68e69487e83936277fc0ca70ab2a5ab72022656c/README.md)

> #### 7500MB File
>
> — [github.com/Intsights/PySubstringSearch/blob/68e69487e83936277fc0ca7…](https://github.com/Intsights/PySubstringSearch/blob/68e69487e83936277fc0ca70ab2a5ab72022656c/README.md)

> | [ripgrepy](https://pypi.org/project/ripgrepy/) | Ripgrepy('google', '6000mb').run().as_string.split('\n') | 900ms | 62834 | 1.0x |
>
> — [github.com/Intsights/PySubstringSearch/blob/68e69487e83936277fc0ca7…](https://github.com/Intsights/PySubstringSearch/blob/68e69487e83936277fc0ca70ab2a5ab72022656c/README.md)

> | [PySubstringSearch](https://github.com/Intsights/PySubstringSearch) | reader.search('google') | 10.1ms | 62834 | 89.1x |
>
> — [github.com/Intsights/PySubstringSearch/blob/68e69487e83936277fc0ca7…](https://github.com/Intsights/PySubstringSearch/blob/68e69487e83936277fc0ca70ab2a5ab72022656c/README.md)

> | [ripgrepy](https://pypi.org/project/ripgrepy/) | Ripgrepy('text_two', '6000mb').run().as_string.split('\n') | 820ms | 0 | 1.0x |
>
> — [github.com/Intsights/PySubstringSearch/blob/68e69487e83936277fc0ca7…](https://github.com/Intsights/PySubstringSearch/blob/68e69487e83936277fc0ca70ab2a5ab72022656c/README.md)

> | [PySubstringSearch](https://github.com/Intsights/PySubstringSearch) | reader.search('text_two') | 200µs | 0 | 4100x |
>
> — [github.com/Intsights/PySubstringSearch/blob/68e69487e83936277fc0ca7…](https://github.com/Intsights/PySubstringSearch/blob/68e69487e83936277fc0ca70ab2a5ab72022656c/README.md)

> `search` - Find different entries with the same substring concurrently.
>
> — [github.com/Intsights/PySubstringSearch/blob/68e69487e83936277fc0ca7…](https://github.com/Intsights/PySubstringSearch/blob/68e69487e83936277fc0ca70ab2a5ab72022656c/README.md)

</details>
