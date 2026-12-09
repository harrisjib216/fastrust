# ua-parser (uap-rust user-agent parser)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Parsers and CSV](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> The ua-parser project's official Rust user-agent parser; on the same data it ran about 2.5x faster than uap-cpp in the README's single M1 Pro runs.

| | |
|---|---|
| **Beats** | uap-cpp, the C++ implementation of the same uap-core regexes.yaml standard (built on RE2); its version and build settings are not stated |
| **Claimed result** | User CPU time on an M1 Pro MacBook Pro, same uap-core regexes.yaml: uap-cpp's benchmarks/useragents.txt 10 times, uap-cpp 25.13s vs ua-parser 10.10s (wall 25.279 vs 10.169 total); uap-python's samples/useragents.txt 100 times, 246.49s vs 98.46s (wall 4:07.55 vs 1:38.73 total); about 2.5x faster in both cases (derived from page data) |
| **Workload** | Each tool loads uap-core's regexes.yaml, builds its extractors, then extracts user-agent, OS and device data for every line of a user-agent file, repeated 10 times (uap-cpp's benchmarks/useragents.txt) or 100 times (uap-python's samples/useragents.txt). uap-cpp runs its UaParserBench program and ua-parser its examples/bench.rs. Times come from the shell's time builtin for the whole process, so loading and regex compilation are included. |
| **Metric** | time (user CPU and wall clock for the whole process) |
| **Hardware** | Apple MacBook Pro with M1 Pro |
| **OS** | macOS (implied by the MacBook Pro; not stated) |
| **Toolchain** | cargo release profile (workspace sets debug = true); rustc version not stated; uap-cpp compiler and flags not stated |
| **Measured** | 2024-06-22 |
| **Last commit** | 2026-11-23 |
| **Platforms** | Any Rust target (pure Rust; uses regex, aho-corasick and serde) |
| **Install** | cargo add ua-parser (plus a serde format crate such as serde_yaml to load regexes.yaml) |
| **Links** | [repository](https://github.com/ua-parser/uap-rust) · [documentation](https://docs.rs/ua-parser) · [benchmark](https://github.com/ua-parser/uap-rust/blob/d6177e1ca6c5b320f4fb49ebc3bea94c5643d0fc/ua-parser/README.md) |

## Verdict

The README only claims to be 'rather competitive' with uap-cpp, and its numbers show more than that. With the same regexes.yaml and user-agent files on one M1 Pro machine, the Rust bench took 10.10 s vs 25.13 s and 98.46 s vs 246.49 s of user time, about 2.5x faster in both (derived from page data). These are single whole-process runs from June 2024, and the uap-cpp build isn't described.

**Why tier C:** First-party. The Rust bench example and the uap-cpp benchmark command are given and the machine is named, but there is one run per case, the time includes loading the YAML and compiling the regexes, and the rustc and uap-cpp versions and flags are not stated.

## Use it when

- Parsing large volumes of user-agent strings against the standard uap-core regexes.yaml
- Replacing a C++ uap-cpp dependency (RE2, yaml-cpp) with pure Rust
- You want browser, OS and device extraction that follows the shared uap-core test suite

## Skip it when

- You need the data bundled: the crate ships no regexes.yaml or loader, so you supply the file and a serde format
- Start-up matters more than throughput: building the extractors from the full regexes.yaml takes noticeable time and memory

## How it is fast

Matching goes through the sibling regex-filtered crate. For each regex it extracts the literal substrings a match requires, checks a user agent for all of them at once with an aho-corasick automaton, and then runs, in order, only the regexes whose required literals are present, instead of trying the regexes.yaml list one by one.

## What it costs

- Each extractor (user agent, OS, device) builds its own prefilter and compiled regexes, which costs start-up time and memory
- Results borrow from the user-agent string and the parser data unless converted to owned values

## Problems with the evidence

- One run per configuration, timed with the shell's time for the whole process, so YAML loading and regex compilation are included and there is no variance
- How uap-cpp was built (compiler, optimisation level, RE2 version) is not stated
- Numbers date from June 2024 (ua-parser 0.2.0) and haven't been rerun
- The README itself says the package 'has not been profiled or optimised yet'

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-08</summary>

> The package has not been profiled or optimised yet, but it seems rather competitive with uap-cpp (tested on an M1 Pro MBP):
>
> — [github.com/ua-parser/uap-rust/blob/d6177e1ca6c5b320f4fb49ebc3bea94c…](https://github.com/ua-parser/uap-rust/blob/d6177e1ca6c5b320f4fb49ebc3bea94c5643d0fc/ua-parser/README.md)

> > ./UaParserBench ../uap-core/regexes.yaml benchmarks/useragents.txt 10    25.13s user 0.07s system 99% cpu 25.279 total > ./UaParserBench ../uap-core/regexes.yaml ../uap-python/samples/useragents.txt 100   246.49s user 0.47s system 99% cpu 4:07.55 total
>
> — [github.com/ua-parser/uap-rust/blob/d6177e1ca6c5b320f4fb49ebc3bea94c…](https://github.com/ua-parser/uap-rust/blob/d6177e1ca6c5b320f4fb49ebc3bea94c5643d0fc/ua-parser/README.md)

> > target/release/examples/bench -r 10 ../uap-core/regexes.yaml ../uap-cpp/benchmarks/useragents.txt    10.10s user 0.04s system 99% cpu 10.169 total  > target/release/examples/bench -r 100 ../uap-core/regexes.yaml ../uap-python/samples/useragents.txt    98.46s user 0.04s system 99% cpu 1:38.73 total
>
> — [github.com/ua-parser/uap-rust/blob/d6177e1ca6c5b320f4fb49ebc3bea94c…](https://github.com/ua-parser/uap-rust/blob/d6177e1ca6c5b320f4fb49ebc3bea94c5643d0fc/ua-parser/README.md)

> rather competitive with uap-cpp (tested on an M1 Pro MBP):
>
> — [github.com/ua-parser/uap-rust/blob/717a25436c2e5e0cd1971e65c7adc7ba…](https://github.com/ua-parser/uap-rust/blob/717a25436c2e5e0cd1971e65c7adc7ba11df5e09/ua-parser/README.md)

> let r = ua_parser::Extractor::try_from(serde_yaml::from_reader::<_, ua_parser::Regexes>(f)?)?;
>
> — [github.com/ua-parser/uap-rust/blob/d6177e1ca6c5b320f4fb49ebc3bea94c…](https://github.com/ua-parser/uap-rust/blob/d6177e1ca6c5b320f4fb49ebc3bea94c5643d0fc/ua-parser/examples/bench.rs)

> [profile.release] debug = true
>
> — [github.com/ua-parser/uap-rust/blob/d6177e1ca6c5b320f4fb49ebc3bea94c…](https://github.com/ua-parser/uap-rust/blob/d6177e1ca6c5b320f4fb49ebc3bea94c5643d0fc/Cargo.toml)

> regex-filtered = { version = "0.2.1", path = "../regex-filtered" }
>
> — [github.com/ua-parser/uap-rust/blob/d6177e1ca6c5b320f4fb49ebc3bea94c…](https://github.com/ua-parser/uap-rust/blob/d6177e1ca6c5b320f4fb49ebc3bea94c5643d0fc/ua-parser/Cargo.toml)

</details>
