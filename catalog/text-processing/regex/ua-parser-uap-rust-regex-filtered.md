# regex-filtered (FilteredRE2-style prefiltering for regex)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Regular expressions](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `BSD-3-Clause` · 🟢 active

> RE2's FilteredRE2 idea on top of the regex crate: about 13x faster than trying 633 regexes in turn and 1.25x faster than FilteredRE2 in its one published run.

| | |
|---|---|
| **Beats** | The regex crate used directly: a Vec<Regex> tried in order until one matches (RE2's FilteredRE2 in C++ is also measured); regex::RegexSet is not measured |
| **Claimed result** | Loading samples/devices.regexes and matching samples/useragents.txt 100 times on a 2021 Macbook Pro with an M1 Pro: regex-filtered 20.0 s (376 thousand user agents per second), FilteredRE2 25.1 s (299), naive regex 259.0 s (29); about 13x faster than the linear Vec<Regex> scan and about 1.25x faster than FilteredRE2 (derived from page data) |
| **Workload** | examples/bench_filtered.rs builds a regex_filtered matcher (atom length 2) from samples/devices.regexes (633 device regexes) and, for each of the 75,158 lines of samples/useragents.txt, repeated 100 times, takes the first matching regex. examples/bench_regex.rs does the same with Vec<Regex> and Iterator::position over is_match, and re2/bench.cpp with RE2's FilteredRE2 (atom length 2). Reported time is the matching loop, measured inside each program. |
| **Metric** | time (total matching time) and throughput (user agents per second) |
| **Hardware** | 2021 MacBook Pro with M1 Pro |
| **OS** | macOS (implied by the MacBook Pro; not stated) |
| **Toolchain** | cargo release profile (workspace sets debug = true); rustc and RE2 versions not stated |
| **Measured** | 2026-11-22 |
| **Last commit** | 2026-11-23 |
| **Platforms** | Any Rust target (pure Rust on regex, regex-syntax and aho-corasick) |
| **Install** | cargo add regex-filtered |
| **Links** | [repository](https://github.com/ua-parser/uap-rust) · [documentation](https://docs.rs/regex-filtered) · [benchmark](https://github.com/ua-parser/uap-rust/blob/d6177e1ca6c5b320f4fb49ebc3bea94c5643d0fc/regex-filtered/README.md) |

## Verdict

Finding the first of 633 user-agent regexes that matches, regex-filtered took 20.0 s against 259.0 s for a linear scan over Vec<Regex>, about 13x faster, and beat C++ FilteredRE2's 25.1 s by about 1.25x (derived from page data). But regex::RegexSet, the regex crate's own tool for many patterns, isn't measured; the README dismisses it without numbers. There's one run on one dataset, and an earlier version of the table showed regex-filtered at 114.0 MiB peak memory against 40.5 MiB for FilteredRE2, which the author later removed as unrepresentative.

**Why tier C:** First-party. The three bench programs, the regexes and the user agents are in the repository and the machine is stated, but the rustc version, the RE2 version and build and the number of runs are not.

## Use it when

- Matching each input against hundreds of non-trivial regexes where only a few can apply, such as user-agent, log-line or URL classification
- You need to know which pattern matched and then run captures with that specific Regex
- You are porting code that uses RE2's FilteredRE2 to Rust

## Skip it when

- The patterns are few, or mostly literals: regex::RegexSet or a plain aho-corasick search may do as well, and neither was compared
- The regexes have no required literals (for example pure character-class patterns): they cannot be prefiltered and are always tried
- Memory is tight: an earlier run reported a higher peak than FilteredRE2 on this dataset

## How it is fast

Each regex is analysed symbolically, through its concatenations and alternations, for the literal substrings any match must contain. One aho-corasick automaton finds which of those literals occur in the input, a reverse index maps them to candidate regexes, and only those candidates are run. Unlike FilteredRE2, which leaves the literal matching to the caller, the prefilter is built in.

## What it costs

- Returns only which regexes match and their index; captures need a second pass with the returned Regex
- Builds and stores both the regexes and an aho-corasick automaton over their literals, costing build time and memory

## Problems with the evidence

- regex::RegexSet is not benchmarked; the README asserts it 'quickly grows huge and slow' for non-trivial regexes without numbers
- One run on one dataset (uap-core device regexes against one user-agent file) on one machine
- The table was first published with peak memory of 114.0 MiB for regex-filtered vs 40.5 MiB for FilteredRE2 and 151.0 MiB for regex; a day later the author removed those columns, saying the run skipped regex rewriting and that with it peak memory is about 29 MB for RE2 and 38 MB for regex
- The FilteredRE2 side uses RE2::Set for literal matching; the README notes an aho-corasick front end would likely make it faster

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-08</summary>

> Process: load `samples/devices.regexes`, then iterate 100 times on `samples/useragents.txt` trying to find the matching regex.
>
> — [github.com/ua-parser/uap-rust/blob/d6177e1ca6c5b320f4fb49ebc3bea94c…](https://github.com/ua-parser/uap-rust/blob/d6177e1ca6c5b320f4fb49ebc3bea94c5643d0fc/regex-filtered/README.md)

> ||total time (s)|1000 ua/s| |-|-:|-:| |FilteredRE2|25.1|299| |regex-filtered|20.0|376| |regex|259.0|29|
>
> — [github.com/ua-parser/uap-rust/blob/d6177e1ca6c5b320f4fb49ebc3bea94c…](https://github.com/ua-parser/uap-rust/blob/d6177e1ca6c5b320f4fb49ebc3bea94c5643d0fc/regex-filtered/README.md)

> Bench performed on a 2021 Macbook Pro with an M1 Pro
>
> — [github.com/ua-parser/uap-rust/blob/d6177e1ca6c5b320f4fb49ebc3bea94c…](https://github.com/ua-parser/uap-rust/blob/d6177e1ca6c5b320f4fb49ebc3bea94c5643d0fc/regex-filtered/README.md)

> `regex` is the naive and straightforward implementation: load the regexes in a   `Vec<Regex>`, then for each user agent call [`Iterator::position`] to find the   first matching regex, if a any.
>
> — [github.com/ua-parser/uap-rust/blob/d6177e1ca6c5b320f4fb49ebc3bea94c…](https://github.com/ua-parser/uap-rust/blob/d6177e1ca6c5b320f4fb49ebc3bea94c5643d0fc/regex-filtered/README.md)

> This should be preferred to [`regex::RegexSet`] if the regexes are non-trivial (e.g. non-literal), as [`regex::RegexSet`] constructs a single state machine which quickly grows huge and slow.
>
> — [github.com/ua-parser/uap-rust/blob/d6177e1ca6c5b320f4fb49ebc3bea94c…](https://github.com/ua-parser/uap-rust/blob/d6177e1ca6c5b320f4fb49ebc3bea94c5643d0fc/regex-filtered/README.md)

> `FilteredRE2` uses re2's built-in [`RE2::Set`] as it's built-in, using an   aho-corasick automaton in front of [`RE2::FilteredRE2`] would almost   certainly improve performances by some amount.
>
> — [github.com/ua-parser/uap-rust/blob/d6177e1ca6c5b320f4fb49ebc3bea94c…](https://github.com/ua-parser/uap-rust/blob/d6177e1ca6c5b320f4fb49ebc3bea94c5643d0fc/regex-filtered/README.md)

> |FilteredRE2|25.1|299|3.60|40.5| |regex-filtered|20.0|376|3.28|114.0| |regex|259.0|29|2.43|151.0|
>
> — [github.com/ua-parser/uap-rust/blob/e4a3e2b9350097c0ea804fb740fbc962…](https://github.com/ua-parser/uap-rust/blob/e4a3e2b9350097c0ea804fb740fbc962754e64f6/regex-filtered/README.md)

> let f = regex_filtered::Builder::new_atom_len(2)
>
> — [github.com/ua-parser/uap-rust/blob/d6177e1ca6c5b320f4fb49ebc3bea94c…](https://github.com/ua-parser/uap-rust/blob/d6177e1ca6c5b320f4fb49ebc3bea94c5643d0fc/regex-filtered/examples/bench_filtered.rs)

> let n = f.matching(ua).next();
>
> — [github.com/ua-parser/uap-rust/blob/d6177e1ca6c5b320f4fb49ebc3bea94c…](https://github.com/ua-parser/uap-rust/blob/d6177e1ca6c5b320f4fb49ebc3bea94c5643d0fc/regex-filtered/examples/bench_filtered.rs)

> let n = regexes.iter().position(|r| r.is_match(ua));
>
> — [github.com/ua-parser/uap-rust/blob/d6177e1ca6c5b320f4fb49ebc3bea94c…](https://github.com/ua-parser/uap-rust/blob/d6177e1ca6c5b320f4fb49ebc3bea94c5643d0fc/regex-filtered/examples/bench_regex.rs)

> re2::FilteredRE2 f(2);
>
> — [github.com/ua-parser/uap-rust/blob/d6177e1ca6c5b320f4fb49ebc3bea94c…](https://github.com/ua-parser/uap-rust/blob/d6177e1ca6c5b320f4fb49ebc3bea94c5643d0fc/regex-filtered/re2/bench.cpp)

</details>
