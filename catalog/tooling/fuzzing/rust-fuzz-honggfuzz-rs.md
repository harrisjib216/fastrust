# honggfuzz-rs (Honggfuzz for Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Fuzzing](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust (wrapping Honggfuzz, C)` · `MIT/Apache-2.0/Unlicense/WTFPL` · 🟢 active

> Runs Google's Honggfuzz on Rust fuzz targets; an independent 20-crate study found it beat cargo-fuzz on eight targets to three and reached the most unsafe code.

| | |
|---|---|
| **Beats** | cargo-fuzz (libFuzzer) with the same project-supplied fuzz targets and seed corpora |
| **Claimed result** | Time to reach unsafe-code locations, default seeds: honggfuzz-rs significantly faster than cargo-fuzz on eight targets, cargo-fuzz faster on three; unsafe locations reached out of 81: honggfuzz-rs 79, afl.rs 77, cargo-fuzz 71. Empty seed: honggfuzz-rs and cargo-fuzz each win on five targets; honggfuzz-rs misses one location, cargo-fuzz seven; honggfuzz-rs beats afl.rs on nine targets to four |
| **Workload** | One project-supplied fuzz target each in 20 widely used crates (aho-corasick, bincode, capnproto, goblin, httparse, image, lz4_flex, naga, pdf, proc-macro2, regex, rocket, cssparser, url, ryu, semver, serde_json, syn, toml, ruzstd), with injected oracles marking each unsafe-code location; 24-hour runs, 30 trials, with a 100-file seed corpus and again with an empty seed |
| **Metric** | time to first execute each unsafe-code location (pairwise significance tests), and number of locations reached |
| **Hardware** | Intel Xeon Gold 6326, 32 cores, 256 GB RAM |
| **OS** | Ubuntu 24.04 LTS, fuzzers in Docker |
| **Toolchain** | Rust 1.88; afl.rs, cargo-fuzz and honggfuzz-rs in their default configurations (versions not stated) |
| **Measured** | 2026-10 |
| **Last commit** | 2026-11-22 |
| **Platforms** | Linux, macOS, FreeBSD, NetBSD, Android and WSL; x86_64, x86, arm64 and armv7 |
| **Install** | cargo install honggfuzz; cargo add honggfuzz; run with cargo hfuzz run <target> (Linux needs libbfd and libunwind development files) |
| **Links** | [repository](https://github.com/rust-fuzz/honggfuzz-rs) · [documentation](https://docs.rs/honggfuzz) · [benchmark](https://arxiv.org/html/2610.20315v1) |

## Verdict

In an independent October 2026 study of 20 popular crates (24-hour runs, 30 trials, Rust 1.88), honggfuzz-rs reached unsafe-code locations significantly faster than cargo-fuzz on eight targets against cargo-fuzz's three, and reached the most locations: 79 of 81 against cargo-fuzz's 71. With an empty seed it tied cargo-fuzz on targets won (five each) but missed only one location to cargo-fuzz's seven. It holds as the strongest of the three Rust fuzzers in that study, but per-target results go both ways and it is one study with unstated fuzzer versions.

**Why tier B:** Academic study independent of the honggfuzz-rs and cargo-fuzz maintainers, with hardware, Rust version, run time and trial count stated; fuzzer versions are not given and the artifacts are announced as forthcoming rather than published.

## Use it when

- You want an engine beyond cargo-fuzz for long campaigns on parsers and decoders
- You have no good seed corpus: with an empty seed honggfuzz-rs missed one unsafe location against six for afl.rs and seven for cargo-fuzz
- Multi-core machines where its built-in multi-threaded fuzzing is convenient

## Skip it when

- Native Windows (only WSL is supported)
- Targets like aho-corasick or zstd decoding, where afl.rs won clearly in the study
- You cannot install system libraries such as libbfd and libunwind in CI

## How it is fast

cargo hfuzz builds the target with SanitizerCoverage instrumentation and Honggfuzz runs it in a persistent loop across several threads by default, with its own evolutionary input selection and mutators, and optional hardware-based feedback on Linux. The study does not isolate which of these explains the difference from libFuzzer.

## What it costs

- Separate harness macro (honggfuzz::fuzz!) and build command from cargo-fuzz
- Needs a C toolchain and extra system libraries to build

## Problems with the evidence

- One study; fuzzer versions are not stated and the artifacts are announced on a Google Drive folder rather than published with the paper
- Measures time to reach injected unsafe-code oracles, not crashes or real bugs found
- On C/C++ targets in FuzzBench (May 2024) Honggfuzz scored above libFuzzer (94.88 vs 93.02) but ranked behind it on average (4.26 vs 3.78)

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-08</summary>

> Similar to afl.rs, honggfuzz_rs clearly outperforms cargo_fuzz on a total of eight programs while at the same time cargo_fuzz manages the same feat on just three projects in our test set.
>
> — [arxiv.org/html/2610.20315v1](https://arxiv.org/html/2610.20315v1)

> Overall, the test set contains 81 unsafe code locations that are detected by at least one fuzzer in any of the runs. honggfuzz_rs has the highest coverage of unsafe code locations with 79 detected unsafe code locations. afl.rs and cargo_fuzz detect 77 and 71 unsafe code locations, respectively.
>
> — [arxiv.org/html/2610.20315v1](https://arxiv.org/html/2610.20315v1)

> Overall, the comparison of afl.rs vs. cargo_fuzz as well as cargo_fuzz vs. honggfuzz_rs show that they perform equally well, outperforming the other fuzzer on six and five targets each, respectively.
>
> — [arxiv.org/html/2610.20315v1](https://arxiv.org/html/2610.20315v1)

> we observe that honggfuzz_rs is unable to detect just one unsafe code location, while afl.rs and cargo_fuzz fail to generate an input that triggers six and seven unsafe code locations, respectively.
>
> — [arxiv.org/html/2610.20315v1](https://arxiv.org/html/2610.20315v1)

> The only decisive overall result is honggfuzz_rs outperforming afl.rs on nine targets while afl.rs performs better on four targets with statistical significance.
>
> — [arxiv.org/html/2610.20315v1](https://arxiv.org/html/2610.20315v1)

> namely the time a fuzzer requires to generate an input that is able to execute an unsafe code location.
>
> — [arxiv.org/html/2610.20315v1](https://arxiv.org/html/2610.20315v1)

> All Rust code, including the fuzz targets, are compiled with Rust version 1.88.
>
> — [arxiv.org/html/2610.20315v1](https://arxiv.org/html/2610.20315v1)

> All experiments are conducted on an Intel Xeon Gold 6326 CPU with 32 cores and 256 GB of memory running Ubuntu 24.04. LTS.
>
> — [arxiv.org/html/2610.20315v1](https://arxiv.org/html/2610.20315v1)

> found that a run time of 24h and 30 trials are reasonable and practically viable choices. We therefore employ the same run-time as well as number of trials during our experiments.
>
> — [arxiv.org/html/2610.20315v1](https://arxiv.org/html/2610.20315v1)

> Our test set consists of 20 programs that we choose according to the previously discussed criteria
>
> — [arxiv.org/html/2610.20315v1](https://arxiv.org/html/2610.20315v1)

> All research artifacts related to our work will be available at:
>
> — [arxiv.org/html/2610.20315v1](https://arxiv.org/html/2610.20315v1)

> average normalized score fuzzer libafl 98.92 honggfuzz 94.88 aflplusplus 93.35 libfuzzer 93.02
>
> — [fuzzbench.com/reports/2024-05-13-new-cov/index.html](https://www.fuzzbench.com/reports/2024-05-13-new-cov/index.html)

> average rank fuzzer aflplusplus 2.22 libafl 3.04 libfuzzer 3.78 honggfuzz 4.26
>
> — [fuzzbench.com/reports/2024-05-13-new-cov/index.html](https://www.fuzzbench.com/reports/2024-05-13-new-cov/index.html)

> * __OS__: GNU/Linux, macOS, FreeBSD, NetBSD, Android, WSL (Windows Subsystem for Linux)
>
> — [github.com/rust-fuzz/honggfuzz-rs/blob/e12231aeaf67243ab9c0ee2ed97b…](https://github.com/rust-fuzz/honggfuzz-rs/blob/e12231aeaf67243ab9c0ee2ed97beb186214be2c/README.md)

</details>
