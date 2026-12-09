# ini_core (streaming INI parser)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Parsers and CSV](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🔴 abandoned

> Streaming, zero-allocation INI tokenizer; 19x to 33x faster than configparser and 3x to 18x faster than the streaming light_ini in the author's 2021 runs.

| | |
|---|---|
| **Beats** | configparser, the most downloaded document-model INI parser it was tested against (also light_ini, simpleini and tini); rust-ini was not tested |
| **Claimed result** | 241 KB, 7640-line file: ini_core 99,860 ns/iter (2472 MB/s) vs configparser 1,921,162 ns/iter (128 MB/s), light_ini 320,363 ns/iter (770 MB/s), simpleini 7,814,605 ns/iter, tini 2,613,870 ns/iter. 17.2 KB, 800-line file: ini_core 8,179 ns/iter (2159 MB/s) vs configparser 266,602 ns/iter (66 MB/s), light_ini 149,990 ns/iter (117 MB/s). That is 19x and 33x faster than configparser and 3.2x and 18x faster than light_ini (derived from page data). |
| **Workload** | Parsing one 241 KB INI file (7640 lines) and one 17.2 KB INI file (800 lines) with each crate's parser, using the nightly libtest bench harness |
| **Metric** | time per parse (ns/iter) and throughput (MB/s) |
| **Hardware** | AMD Ryzen 5 3600X |
| **Toolchain** | -C target-cpu=native; libtest #[bench] (nightly); rustc version not stated |
| **Measured** | 2021-07 |
| **Last commit** | 2023-01-21 |
| **Platforms** | Any Rust target; no_std; AVX2 and SSE2 paths on x86, SWAR elsewhere |
| **Install** | cargo add ini_core |
| **Links** | [repository](https://github.com/CasualX/ini_core) · [documentation](https://docs.rs/ini_core) · [benchmark](https://github.com/CasualX/ini_core/blob/707d11381919670c0419b9355c01c28acb2d977e/readme.md) |

## Verdict

In the author's runs ini_core parsed a 241 KB file in 99,860 ns against configparser's 1,921,162 ns (19x) and a 17.2 KB file 33x faster, and it also beat the only other streaming parser, light_ini, by 3.2x and 18x. The author notes the document-model parsers pay for HashMap and String allocation, so part of the gap is doing less work.

**Why tier C:** First-party; CPU and -C target-cpu=native are stated, but the benchmark code sits on a separate benchmarks branch, competitor versions and the rustc version are not given, and the numbers are from 2021.

## Use it when

- You parse large or many INI files and can work with a stream of sections and key/value pairs
- You need INI parsing in no_std or without allocation

## Skip it when

- You want a document you can query and edit by section and key, which configparser or rust-ini give you directly
- You need INI dialect features such as multi-line values, escapes or interpolation; ini_core is deliberately bare-bones

## How it is fast

It yields borrowed &str items (section, property, comment) from an iterator instead of building a HashMap of owned Strings, and finds line ends with AVX2, SSE2 or SWAR scans for '\n' and '\r' rather than a byte-at-a-time loop.

## What it costs

- You build any lookup structure yourself
- Minimal error handling: malformed lines come back as Item::Error or a property with no value

## Problems with the evidence

- Apples-to-oranges by the author's own account: every crate but light_ini builds an allocated document model
- rust-ini, the most downloaded INI crate, is not in the comparison
- 2021 numbers with target-cpu=native on one CPU; the benchmark code is on the repository's benchmarks branch, not main

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-08</summary>

> Tested against the other INI parsers available on crates.io. Fair warning all parsers except `light_ini` use a document model which allocate using `HashMap` and `String` which isn't exactly fair... In any case `ini_core` still mops the floor with `light_ini` which is a callback-based streaming parser.
>
> — [github.com/CasualX/ini_core/blob/707d11381919670c0419b9355c01c28acb…](https://github.com/CasualX/ini_core/blob/707d11381919670c0419b9355c01c28acb2d977e/readme.md)

> These tests were run with `-C target-cpu=native` on an AMD Ryzen 5 3600X.
>
> — [github.com/CasualX/ini_core/blob/707d11381919670c0419b9355c01c28acb…](https://github.com/CasualX/ini_core/blob/707d11381919670c0419b9355c01c28acb2d977e/readme.md)

> Parsing a big INI file (241 KB, 7640 lines):
>
> — [github.com/CasualX/ini_core/blob/707d11381919670c0419b9355c01c28acb…](https://github.com/CasualX/ini_core/blob/707d11381919670c0419b9355c01c28acb2d977e/readme.md)

> test configparser ... bench:   1,921,162 ns/iter (+/- 207,479) = 128 MB/s test ini_core     ... bench:      99,860 ns/iter (+/- 2,396) = 2472 MB/s test light_ini    ... bench:     320,363 ns/iter (+/- 33,904) = 770 MB/s test simpleini    ... bench:   7,814,605 ns/iter (+/- 271,016) = 31 MB/s test tini         ... bench:   2,613,870 ns/iter (+/- 188,756) = 94 MB/s
>
> — [github.com/CasualX/ini_core/blob/707d11381919670c0419b9355c01c28acb…](https://github.com/CasualX/ini_core/blob/707d11381919670c0419b9355c01c28acb2d977e/readme.md)

> Parsing a smaller INI file (17.2 KB, 800 lines):
>
> — [github.com/CasualX/ini_core/blob/707d11381919670c0419b9355c01c28acb…](https://github.com/CasualX/ini_core/blob/707d11381919670c0419b9355c01c28acb2d977e/readme.md)

> test configparser ... bench:     266,602 ns/iter (+/- 21,394) = 66 MB/s test ini_core     ... bench:       8,179 ns/iter (+/- 845) = 2159 MB/s test light_ini    ... bench:     149,990 ns/iter (+/- 16,379) = 117 MB/s
>
> — [github.com/CasualX/ini_core/blob/707d11381919670c0419b9355c01c28acb…](https://github.com/CasualX/ini_core/blob/707d11381919670c0419b9355c01c28acb2d977e/readme.md)

</details>
