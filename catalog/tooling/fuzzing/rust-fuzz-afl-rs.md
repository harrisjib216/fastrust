# afl.rs / cargo-afl (AFL++ for Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Fuzzing](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust (wrapping AFL++, C)` · `Apache-2.0` · 🟢 active

> Runs AFL++ on Rust fuzz targets; an independent 20-crate study found it beat cargo-fuzz on six targets to two with seeds, but tied without them.

| | |
|---|---|
| **Beats** | cargo-fuzz (libFuzzer) with the same project-supplied fuzz targets and seed corpora |
| **Claimed result** | Time to reach unsafe-code locations, default seeds: afl.rs significantly faster than cargo-fuzz on six targets, cargo-fuzz faster on two; unsafe locations reached out of 81: honggfuzz-rs 79, afl.rs 77, cargo-fuzz 71. Empty seed: afl.rs and cargo-fuzz each win on six targets; afl.rs misses six locations, cargo-fuzz seven. On C/C++ FuzzBench targets, AFL++ average rank 2.22 vs libFuzzer 3.78 |
| **Workload** | One project-supplied fuzz target each in 20 widely used crates (aho-corasick, bincode, capnproto, goblin, httparse, image, lz4_flex, naga, pdf, proc-macro2, regex, rocket, cssparser, url, ryu, semver, serde_json, syn, toml, ruzstd), with injected oracles marking each unsafe-code location; 24-hour runs, 30 trials, with a 100-file seed corpus and again with an empty seed |
| **Metric** | time to first execute each unsafe-code location (pairwise significance tests), and number of locations reached |
| **Hardware** | Intel Xeon Gold 6326, 32 cores, 256 GB RAM |
| **OS** | Ubuntu 24.04 LTS, fuzzers in Docker |
| **Toolchain** | Rust 1.88; afl.rs, cargo-fuzz and honggfuzz-rs in their default configurations (versions not stated) |
| **Measured** | 2026-10 |
| **Last commit** | 2026-12-05 |
| **Platforms** | Linux and macOS |
| **Install** | cargo install cargo-afl; cargo add afl; build with cargo afl build and run with cargo afl fuzz |
| **Links** | [repository](https://github.com/rust-fuzz/afl.rs) · [documentation](https://rust-fuzz.github.io/book/afl.html) · [benchmark](https://arxiv.org/html/2610.20315v1) |

## Verdict

In an independent October 2026 study of 20 popular crates (24-hour runs, 30 trials, Rust 1.88), afl.rs reached unsafe-code locations significantly faster than cargo-fuzz on six targets against cargo-fuzz's two, and reached 77 of 81 locations against cargo-fuzz's 71. With an empty seed the two tied, each winning on six targets, and afl.rs missed six locations to cargo-fuzz's seven. Results swung by target: afl.rs won ten locations on aho-corasick but lost on naga.

**Why tier B:** Peer-style academic study independent of the afl.rs and cargo-fuzz maintainers, with hardware, Rust version, run time and trial count stated; fuzzer versions are not given and the artifacts are announced as forthcoming rather than published.

## Use it when

- You have a seed corpus and want a second engine next to cargo-fuzz: the study found the two win on different targets
- Targets guarded by magic values or comparisons, where CMPLOG (on by default) helps
- Long campaigns across several cores, using AFL++'s main and secondary instances

## Skip it when

- Windows, which AFL++ does not support
- No seed corpus: with an empty seed afl.rs and cargo-fuzz tied, and honggfuzz-rs did best
- Short CI fuzz jobs where cargo-fuzz's simpler setup matters more than a target-dependent gain

## How it is fast

cargo-afl builds the target with AFL++'s LLVM instrumentation, optimization level 3, debug assertions and overflow checks, and by default also a CMPLOG build that records comparison operands so AFL++ can copy them into inputs and pass magic-value and checksum checks. AFL++ runs the target through a fork server rather than in-process, and uses its own power schedules and mutators rather than libFuzzer's.

## What it costs

- Separate harness macro (afl::fuzz!) and build command from cargo-fuzz, though the same function body usually works for both
- Fork-server execution is usually slower per input than libFuzzer's in-process loop
- cargo afl system-config needs root to tune the kernel for best results

## Problems with the evidence

- One study; fuzzer versions are not stated and the artifacts are announced on a Google Drive folder rather than published with the paper
- Measures time to reach injected unsafe-code oracles, not crashes or real bugs found
- Results are per target and often large in either direction: afl.rs won ten locations on aho-corasick and lost five to cargo-fuzz on naga
- The FuzzBench AFL++ rank (May 2024) is for AFL++ on C/C++ targets with FuzzBench's own build, not for cargo-afl on Rust

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-08</summary>

> Analyzing the per target performance of the pairwise comparison we find that afl.rs outperforms cargo_fuzz on six targets with statistical significance while cargo_fuzz only manages to perform better compared to afl.rs in two cases.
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

> afl.rs performs well on the search library aho-corasick , clearly outperforming the competition by consistently generating inputs that detect ten unsafe code locations in a shorter time span with statistical significance and a large effect size.
>
> — [arxiv.org/html/2610.20315v1](https://arxiv.org/html/2610.20315v1)

> However, on the shader library naga , both cargo_fuzz as well as honggfuzz_rs perform better compared to afl.rs with statistical significance on five and six unsafe code locations, respectively.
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

> afl.rs in its default configuration enables code optimization on level three to optimize the fuzzing throughput.
>
> — [arxiv.org/html/2610.20315v1](https://arxiv.org/html/2610.20315v1)

> All research artifacts related to our work will be available at:
>
> — [arxiv.org/html/2610.20315v1](https://arxiv.org/html/2610.20315v1)

> average rank fuzzer aflplusplus 2.22 libafl 3.04 libfuzzer 3.78 honggfuzz 4.26
>
> — [fuzzbench.com/reports/2024-05-13-new-cov/index.html](https://www.fuzzbench.com/reports/2024-05-13-new-cov/index.html)

> By default, the AFL++ [CMPLOG](https://github.com/AFLplusplus/AFLplusplus/blob/stable/instrumentation/README.cmplog.md) feature is activated, which helps to achieve good code coverage.
>
> — [github.com/rust-fuzz/afl.rs/blob/41853d421115c7cdc5387dfb4da59f1775…](https://github.com/rust-fuzz/afl.rs/blob/41853d421115c7cdc5387dfb4da59f1775acb401/README.md)

</details>
