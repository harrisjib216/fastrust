# hyperscan (Rust bindings to Intel Hyperscan)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Regular expressions](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust + C++` · `MIT OR Apache-2.0` · 🔴 abandoned

> Rust bindings to Intel's Hyperscan; tops rebar's search ranking and wins big on multi-pattern scans, but with different match semantics and slow compiles.

| | |
|---|---|
| **Beats** | regex 1.12.2 |
| **Claimed result** | Search geometric mean of speed ratios 2.37 (hyperscan, 28 benchmarks) vs 3.08 (rust/regex, 38 benchmarks), lower is better. On the 28 search benchmarks both ran, Hyperscan is faster on 16 (derived from page data). Wins: noseyparker 4.3 GB/s vs 127.7 MB/s; dictionary as separate patterns 8.0 GB/s vs 186.8 MB/s; case-insensitive English literal 29.2 GB/s vs 10.5 GB/s. Losses: sherlock-ru literal 4.3 GB/s vs 35.6 GB/s; cloud-flare-redos 85.0 MB/s vs 563.8 MB/s; date 103.8 MB/s vs 141.6 MB/s. Compile geometric mean 582.92 vs 11.85; date regex compile 642.13ms vs 1.29ms. In the 2023-05-04 head-to-head ranking: 2.03 vs 2.13 over 25 benchmarks. |
| **Workload** | rebar curated set: literal, literal-alternation, date, lexer, ReDoS, word, AWS-key, bounded-repeat, dictionary, Nosey Parker secret-scanning and quadratic benchmarks over English, Russian and Chinese haystacks, plus compile-time benchmarks. |
| **Metric** | throughput |
| **Toolchain** | rebar runner built with fat LTO and codegen-units = 1, linking Hyperscan 5.4.2 through the hyperscan 0.3.2 crate |
| **Measured** | 2025-12-19 |
| **Last commit** | 2022-12-27 |
| **Platforms** | x86_64 with a separately installed Hyperscan library (found through HYPERSCAN_ROOT or pkg-config); vectorscan-rs vendors Vectorscan, which also runs on ARM |
| **Install** | cargo add hyperscan (needs libhs installed); or cargo add vectorscan-rs for the maintained, vendored Vectorscan fork |
| **Links** | [repository](https://github.com/flier/rust-hyperscan) · [documentation](https://docs.rs/hyperscan) · [benchmark](https://github.com/BurntSushi/rebar/blob/463d00f31887e84c38467805b9e3122c314b9521/README.md) |

## Verdict

In the December 2025 rebar run, Hyperscan has the best search geometric mean of any engine (2.37 against 3.08 for the regex crate) and is dramatically faster on multi-pattern and literal-heavy workloads such as noseyparker (4.3 GB/s vs 127.7 MB/s). But it reports overlapping matches with different semantics, has no capture groups, loses on Russian text, dates and ReDoS-style patterns, and compiles patterns far more slowly (compile geometric mean 582.92 vs 11.85).

**Why tier B:** rebar is a public harness independent of Hyperscan's and the bindings' authors, with engine versions recorded, but it states no hardware and is maintained by the regex crate's author.

## Use it when

- Scanning for hundreds or thousands of patterns at once, as in secret scanners, intrusion detection and log classification: noseyparker's 96 regexes ran at 4.3 GB/s vs 127.7 MB/s
- You only need to know which pattern matched and where it ended, and can accept overlapping match reports

## Skip it when

- You need capture groups, leftmost-first semantics or non-overlapping matches like the regex crate's
- Patterns are built at runtime and used briefly: the date regex took 642.13ms to compile vs 1.29ms for regex
- Non-English Unicode text, where rust/regex won the Russian literal benchmark 35.6 GB/s to 4.3 GB/s
- You need a pure-Rust build or a target other than x86_64 with this crate

## How it is fast

Hyperscan decomposes each pattern into literal factors and finite automata, finds candidate positions with SIMD multi-literal matchers (its FDR and Teddy algorithms), and runs automata only around those candidates. Many patterns are compiled into one database and scanned in a single pass, and by default it reports match ends without computing match starts, which avoids extra work.

## What it costs

- C++ library dependency that must be installed separately; the bindings have had no commits since December 2022
- unsafe FFI and a large API surface
- Different match semantics from the regex crate, and no captures without the PCRE-based Chimera mode

## Problems with the evidence

- Geometric means cover different benchmark subsets (28 for hyperscan, 38 for rust/regex); Hyperscan skips benchmarks it can't run, such as captures and some Unicode cases
- Hyperscan's counts include overlapping matches and the count model does not request match starts, so some benchmarks do different work for Hyperscan than for regex
- The measured library is Hyperscan 5.4.2 from 2023, the last open-source release; Intel's later releases are proprietary
- The 2023-05-04 head-to-head ranking used regex 1.8.1 and Hyperscan 5.4.1
- rebar measures the C++ library through its own Rust runner on top of the hyperscan crate, not the crate's API ergonomics; no hardware stated, and rebar is maintained by the regex crate's author

## Evidence

<details>
<summary>24 quotes from the sources, checked 2026-12-05</summary>

> | hyperscan | 5.4.2 2023-04-22 | 2.37 | 28 |
>
> — [github.com/BurntSushi/rebar/blob/463d00f31887e84c38467805b9e3122c31…](https://github.com/BurntSushi/rebar/blob/463d00f31887e84c38467805b9e3122c314b9521/README.md)

> | rust/regex | 1.12.2 | 3.08 | 38 |
>
> — [github.com/BurntSushi/rebar/blob/463d00f31887e84c38467805b9e3122c31…](https://github.com/BurntSushi/rebar/blob/463d00f31887e84c38467805b9e3122c314b9521/README.md)

> | hyperscan | 5.4.2 2023-04-22 | 582.92 | 7 |
>
> — [github.com/BurntSushi/rebar/blob/463d00f31887e84c38467805b9e3122c31…](https://github.com/BurntSushi/rebar/blob/463d00f31887e84c38467805b9e3122c314b9521/README.md)

> | rust/regex | 1.12.2 | 11.85 | 14 |
>
> — [github.com/BurntSushi/rebar/blob/463d00f31887e84c38467805b9e3122c31…](https://github.com/BurntSushi/rebar/blob/463d00f31887e84c38467805b9e3122c314b9521/README.md)

> $ rebar rank record/all/2023-05-04/*.csv -f '^curated/' -e '^(rust/regex|hyperscan)$' --intersection -M compile
>
> — [github.com/BurntSushi/rebar/blob/463d00f31887e84c38467805b9e3122c31…](https://github.com/BurntSushi/rebar/blob/463d00f31887e84c38467805b9e3122c314b9521/README.md)

> hyperscan   5.4.1 2023-02-22  2.03                            25 rust/regex  1.8.1             2.13                            25
>
> — [github.com/BurntSushi/rebar/blob/463d00f31887e84c38467805b9e3122c31…](https://github.com/BurntSushi/rebar/blob/463d00f31887e84c38467805b9e3122c314b9521/README.md)

> Filter by excluding a model by a name regex pattern.
>
> — [github.com/BurntSushi/rebar/blob/463d00f31887e84c38467805b9e3122c31…](https://github.com/BurntSushi/rebar/blob/463d00f31887e84c38467805b9e3122c314b9521/src/args.rs)

> | hyperscan | **4.3 GB/s** | **4.3 GB/s** | 212.42ms | 132.96ms |
>
> — [github.com/BurntSushi/rebar/blob/463d00f31887e84c38467805b9e3122c31…](https://github.com/BurntSushi/rebar/blob/463d00f31887e84c38467805b9e3122c314b9521/README.md)

> | rust/regex | 127.7 MB/s | 103.6 MB/s | 2.02ms | **2.41ms** |
>
> — [github.com/BurntSushi/rebar/blob/463d00f31887e84c38467805b9e3122c31…](https://github.com/BurntSushi/rebar/blob/463d00f31887e84c38467805b9e3122c314b9521/README.md)

> I went through each of its rules and extracted a total of 96 regular expressions
>
> — [github.com/BurntSushi/rebar/blob/463d00f31887e84c38467805b9e3122c31…](https://github.com/BurntSushi/rebar/blob/463d00f31887e84c38467805b9e3122c314b9521/README.md)

> | hyperscan | - | **8.0 GB/s** | - | 19.62ms |
>
> — [github.com/BurntSushi/rebar/blob/463d00f31887e84c38467805b9e3122c31…](https://github.com/BurntSushi/rebar/blob/463d00f31887e84c38467805b9e3122c314b9521/README.md)

> | rust/regex | **712.6 MB/s** | 186.8 MB/s | 7.71ms | **13.06ms** |
>
> — [github.com/BurntSushi/rebar/blob/463d00f31887e84c38467805b9e3122c31…](https://github.com/BurntSushi/rebar/blob/463d00f31887e84c38467805b9e3122c314b9521/README.md)

> | hyperscan | **32.0 GB/s** | **29.2 GB/s** | 4.3 GB/s | 7.4 GB/s | 45.0 GB/s |
>
> — [github.com/BurntSushi/rebar/blob/463d00f31887e84c38467805b9e3122c31…](https://github.com/BurntSushi/rebar/blob/463d00f31887e84c38467805b9e3122c314b9521/README.md)

> | rust/regex | 29.4 GB/s | 10.5 GB/s | 35.6 GB/s | 8.4 GB/s | 47.7 GB/s |
>
> — [github.com/BurntSushi/rebar/blob/463d00f31887e84c38467805b9e3122c31…](https://github.com/BurntSushi/rebar/blob/463d00f31887e84c38467805b9e3122c314b9521/README.md)

> | hyperscan | 85.0 MB/s | 82.4 MB/s | 82.9 MB/s |
>
> — [github.com/BurntSushi/rebar/blob/463d00f31887e84c38467805b9e3122c31…](https://github.com/BurntSushi/rebar/blob/463d00f31887e84c38467805b9e3122c314b9521/README.md)

> | rust/regex | **563.8 MB/s** | 1677.2 MB/s | **79.6 GB/s** |
>
> — [github.com/BurntSushi/rebar/blob/463d00f31887e84c38467805b9e3122c31…](https://github.com/BurntSushi/rebar/blob/463d00f31887e84c38467805b9e3122c314b9521/README.md)

> | hyperscan | 103.8 MB/s | - | 642.13ms | - |
>
> — [github.com/BurntSushi/rebar/blob/463d00f31887e84c38467805b9e3122c31…](https://github.com/BurntSushi/rebar/blob/463d00f31887e84c38467805b9e3122c314b9521/README.md)

> | rust/regex | 141.6 MB/s | **144.0 MB/s** | 1.29ms | 4.99ms |
>
> — [github.com/BurntSushi/rebar/blob/463d00f31887e84c38467805b9e3122c31…](https://github.com/BurntSushi/rebar/blob/463d00f31887e84c38467805b9e3122c314b9521/README.md)

> curated/01-literal/sherlock-en,count,0.1.0 (rev 79305bcb5f),hyperscan,5.4.2 2023-04-22
>
> — [github.com/BurntSushi/rebar/blob/463d00f31887e84c38467805b9e3122c31…](https://github.com/BurntSushi/rebar/blob/463d00f31887e84c38467805b9e3122c314b9521/record/curated/2025-12-19/hyperscan.csv)

> hyperscan = "0.3.2"
>
> — [github.com/BurntSushi/rebar/blob/463d00f31887e84c38467805b9e3122c31…](https://github.com/BurntSushi/rebar/blob/463d00f31887e84c38467805b9e3122c314b9521/engines/hyperscan/Cargo.toml)

> Hyperscan differs from most other regex engines in that it reports the locations of all possible matches, including overlapping matches.
>
> — [github.com/BurntSushi/rebar/blob/463d00f31887e84c38467805b9e3122c31…](https://github.com/BurntSushi/rebar/blob/463d00f31887e84c38467805b9e3122c314b9521/engines/hyperscan/README.md)

> The `count` model does _not_ ask for the start of a match (SOM), which usually causes Hyperscan to run quite a bit faster
>
> — [github.com/BurntSushi/rebar/blob/463d00f31887e84c38467805b9e3122c31…](https://github.com/BurntSushi/rebar/blob/463d00f31887e84c38467805b9e3122c314b9521/engines/hyperscan/README.md)

> None of the "captures" models are implemented because Hyperscan does not support reporting the match locations of capture groups.
>
> — [github.com/BurntSushi/rebar/blob/463d00f31887e84c38467805b9e3122c31…](https://github.com/BurntSushi/rebar/blob/463d00f31887e84c38467805b9e3122c314b9521/engines/hyperscan/README.md)

> The latest open-source version (BSD-3 license) of Hyperscan on Github is 5.4. Intel conducts continuous internal > development and delivers new Hyperscan releases under Intel Proprietary License (IPL) beginning from 5.5
>
> — [github.com/VectorCamp/vectorscan/blob/179bedf1c9b171bdb95f870c1f846…](https://github.com/VectorCamp/vectorscan/blob/179bedf1c9b171bdb95f870c1f846831fa4d0be0/README.md)

</details>
