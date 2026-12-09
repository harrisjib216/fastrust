# LibAFL (fuzzing library, and libafl_libfuzzer as a drop-in for cargo-fuzz)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Fuzzing](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Rust fuzzing library whose FuzzBench fuzzer tops libFuzzer's coverage score (98.92 vs 93.02), with a drop-in libFuzzer replacement for cargo-fuzz harnesses.

| | |
|---|---|
| **Beats** | libFuzzer, the engine behind cargo-fuzz (FuzzBench's libfuzzer fuzzer, LLVM's in-process coverage-guided fuzzer) |
| **Claimed result** | Average normalized coverage score (higher is better), FuzzBench 2024-05-13: LibAFL 98.92, honggfuzz 94.88, AFL++ 93.35, libFuzzer 93.02; average rank (lower is better) AFL++ 2.22, LibAFL 3.04, libFuzzer 3.78. FuzzBench 2023-12-10: LibAFL 98.67 vs libFuzzer 93.95, rank 3.30 vs 4.52, AFL++ rank 2.26. Drop-in libafl_libfuzzer runtime (2023-09-21): score 94.03 vs libFuzzer 93.05, rank 2.78 vs 5.48. Per benchmark in 2024-05-13, median relative coverage LibAFL vs libFuzzer: sqlite3 99.00 vs 78.00, mbedtls 92.00 vs 73.00, zlib 94.00 vs 99.00 |
| **Workload** | FuzzBench code-coverage experiments: 23 real-world C/C++ fuzz targets (bloaty, curl, freetype2, harfbuzz, libxml2, openssl, sqlite3, zlib and others), 20 trials per fuzzer and target, 23 hours each, scored by median branch coverage relative to the best fuzzer on each target |
| **Metric** | code coverage reached in a fixed 23-hour campaign (normalized score and average rank) |
| **Hardware** | Google Cloud preemptible VMs, 1 CPU core and 12 GB RAM per trial (FuzzBench defaults) |
| **Toolchain** | 2024-05-13 run: LibAFL commit b4efb615 built with Rust nightly-2024-03-12 and LLVM 17 (release-fuzzbench profile); libafl_libfuzzer run: LibAFL commit defe9084 with nightly-2023-08-23 |
| **Measured** | 2024-05-13 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux, macOS, Windows, Android and more; libafl_libfuzzer supports Rust harnesses on Linux and macOS and needs nightly Rust |
| **Install** | For cargo-fuzz harnesses: in fuzz/Cargo.toml, libfuzzer-sys = { version = "0.11.0", package = "libafl_libfuzzer" }; or build a custom fuzzer with cargo add libafl |
| **Links** | [repository](https://github.com/AFLplusplus/LibAFL) · [documentation](https://docs.rs/libafl) · [benchmark](https://www.fuzzbench.com/reports/2024-05-13-new-cov/index.html) |

## Verdict

In Google's FuzzBench service, 20 trials of 23 hours on 23 C/C++ benchmarks, LibAFL's FuzzBench fuzzer had the highest average normalized coverage score in both standard reports checked (98.92 vs libFuzzer's 93.02 in May 2024; 98.67 vs 93.95 in December 2023) and a better average rank than libFuzzer (3.04 vs 3.78; 3.30 vs 4.52). But AFL++ had the best average rank in both, the measured fuzzer is a tuned C/C++ frontend rather than a cargo-fuzz harness, and the drop-in libafl_libfuzzer runtime that Rust users would actually swap in was only a little ahead of libFuzzer on score in its one standard-suite run (94.03 vs 93.05), though well ahead on rank (2.78 vs 5.48).

**Why tier A:** FuzzBench is run by Google, not by the LibAFL authors; the fuzzer build files pin the LibAFL commit and Rust nightly, the service config fixes trials, duration and per-trial CPU and memory, and the raw data is published with each report. The LibAFL authors wrote and tuned their own fuzzer integrations.

## Use it when

- Long fuzzing campaigns on parsers and decoders where coverage plateaus under libFuzzer
- Existing cargo-fuzz harnesses you can point at libafl_libfuzzer with a one-line Cargo.toml change
- Building a custom fuzzer (structure-aware inputs, emulation through QEMU or Frida, differential fuzzing) instead of configuring a fixed tool

## Skip it when

- You need stable Rust: libafl_libfuzzer asks for a recent nightly
- Windows Rust harnesses: libafl_libfuzzer supports Rust targets only on Linux and macOS
- You want the best average rank rather than score: AFL++ (cargo afl for Rust) ranked first in both standard reports

## How it is fast

LibAFL builds fuzzers from generic Rust components resolved at compile time, so schedulers, mutators, feedbacks and executors can be swapped without runtime dispatch. Its FuzzBench fuzzer combines techniques libFuzzer lacks or does not enable by default: comparison logging (cmplog, input-to-state matching), a weighted corpus scheduler with AFL-style power schedules, and MOpt mutation scheduling. libafl_libfuzzer keeps libFuzzer's interface and SanitizerCoverage instrumentation but runs a LibAFL engine underneath, so existing libfuzzer-sys harnesses link against it unchanged.

## What it costs

- A library first: beyond the shim, you assemble a fuzzer from components, which is more work than cargo fuzz run
- Nightly Rust and an LLVM/clang install are needed for the compiler wrappers and the shim

## Problems with the evidence

- All FuzzBench numbers are on C/C++ targets; no published FuzzBench-style comparison runs LibAFL on Rust crates
- The headline fuzzer is LibAFL's own FuzzBench frontend with cmplog and tuned schedulers, not the libafl_libfuzzer shim that cargo-fuzz users would install
- The libafl_libfuzzer numbers come from an experimental report requested by the LibAFL authors in September 2023; its score lead over libFuzzer was 94.03 vs 93.05
- In the SBFT 2023 fuzzing competition, run on FuzzBench, libafl_libfuzzer scored 85.01 against libFuzzer's 56.83, but libFuzzer had no result on several targets; on mean relative coverage the gap was 87.54 vs 86.32
- Average score and average rank disagree: LibAFL leads on score, AFL++ on rank, and the per-benchmark tables show libFuzzer ahead on some targets (zlib 99.00 vs 94.00 in May 2024)
- Coverage, not executions per second, is what FuzzBench ranks; the LibAFL README's 120k execs/sec figure is for Frida mode on a phone and has no comparison

## Evidence

<details>
<summary>26 quotes from the sources, checked 2026-12-08</summary>

> FuzzBench: 2024-05-13-new-cov report
>
> — [fuzzbench.com/reports/2024-05-13-new-cov/index.html](https://www.fuzzbench.com/reports/2024-05-13-new-cov/index.html)

> average normalized score fuzzer libafl 98.92 honggfuzz 94.88 aflplusplus 93.35 libfuzzer 93.02
>
> — [fuzzbench.com/reports/2024-05-13-new-cov/index.html](https://www.fuzzbench.com/reports/2024-05-13-new-cov/index.html)

> average rank fuzzer aflplusplus 2.22 libafl 3.04 libfuzzer 3.78 honggfuzz 4.26
>
> — [fuzzbench.com/reports/2024-05-13-new-cov/index.html](https://www.fuzzbench.com/reports/2024-05-13-new-cov/index.html)

> trial_relative_coverage = trial_coverage / experiment_max_coverage libafl aflplusplus honggfuzz libfuzzer afl mopt aflsmart centipede FuzzerMedian 98.00 98.00 97.00 93.00 94.00 93.00 94.00 91.00 FuzzerMean 95.70 94.73 91.83 90.04
>
> — [fuzzbench.com/reports/2024-05-13-new-cov/index.html](https://www.fuzzbench.com/reports/2024-05-13-new-cov/index.html)

> sqlite3_ossfuzz 99.00 96.00 69.00 78.00
>
> — [fuzzbench.com/reports/2024-05-13-new-cov/index.html](https://www.fuzzbench.com/reports/2024-05-13-new-cov/index.html)

> mbedtls_fuzz_dtlsclient 92.00 76.00 73.00 73.00
>
> — [fuzzbench.com/reports/2024-05-13-new-cov/index.html](https://www.fuzzbench.com/reports/2024-05-13-new-cov/index.html)

> zlib_zlib_uncompress_fuzzer 94.00 97.00 97.00 99.00
>
> — [fuzzbench.com/reports/2024-05-13-new-cov/index.html](https://www.fuzzbench.com/reports/2024-05-13-new-cov/index.html)

> FuzzBench: 2023-12-10-standard-cov report
>
> — [fuzzbench.com/reports/2023-12-10-standard-cov/index.html](https://www.fuzzbench.com/reports/2023-12-10-standard-cov/index.html)

> average normalized score fuzzer libafl 98.67 aflplusplus 97.70 honggfuzz 95.66 libfuzzer 93.95
>
> — [fuzzbench.com/reports/2023-12-10-standard-cov/index.html](https://www.fuzzbench.com/reports/2023-12-10-standard-cov/index.html)

> average rank fuzzer aflplusplus 2.26 libafl 3.30 honggfuzz 4.48 libfuzzer 4.52
>
> — [fuzzbench.com/reports/2023-12-10-standard-cov/index.html](https://www.fuzzbench.com/reports/2023-12-10-standard-cov/index.html)

> FuzzBench: 2023-09-21-libafl report
>
> — [fuzzbench.com/reports/experimental/2023-09-21-libafl/index.html](https://www.fuzzbench.com/reports/experimental/2023-09-21-libafl/index.html)

> average normalized score fuzzer aflplusplus 97.07 libafl 95.82 libafl_libfuzzer 94.03 libfuzzer 93.05
>
> — [fuzzbench.com/reports/experimental/2023-09-21-libafl/index.html](https://www.fuzzbench.com/reports/experimental/2023-09-21-libafl/index.html)

> average rank fuzzer libafl_libfuzzer 2.78 aflplusplus 2.96 libafl 5.00 libfuzzer 5.48
>
> — [fuzzbench.com/reports/experimental/2023-09-21-libafl/index.html](https://www.fuzzbench.com/reports/experimental/2023-09-21-libafl/index.html)

> libafl_libfuzzer 85.01
>
> — [fuzzbench.com/reports/experimental/2023-03-06-sbft23-cov/index.html](https://www.fuzzbench.com/reports/experimental/2023-03-06-sbft23-cov/index.html)

> libfuzzer 56.83
>
> — [fuzzbench.com/reports/experimental/2023-03-06-sbft23-cov/index.html](https://www.fuzzbench.com/reports/experimental/2023-03-06-sbft23-cov/index.html)

> aflplusplusplus hastefuzz symsan aflplusplus honggfuzz aflrustrust libafl_libfuzzer libfuzzer pastis afl aflsmart_plusplus learnperffuzz FuzzerMedian 96.00 95.00 94.00 95.00 95.00 93.00 96.00 92.00 92.00 92.00 87.00 60.50 FuzzerMean 89.90 89.35 89.06 88.07 87.94 87.69 87.54 86.32
>
> — [fuzzbench.com/reports/experimental/2023-03-06-sbft23-cov/index.html](https://www.fuzzbench.com/reports/experimental/2023-03-06-sbft23-cov/index.html)

> trials: 20 max_total_time: 82800  # 23 hours, the default time for preemptible experiments.
>
> — [github.com/google/fuzzbench/blob/05beb54105d3873237a40bad9afcdd4763…](https://github.com/google/fuzzbench/blob/05beb54105d3873237a40bad9afcdd47639144b6/service/experiment-config.yaml)

> config['runner_num_cpu_cores'] = config.get('runner_num_cpu_cores', 1)
>
> — [github.com/google/fuzzbench/blob/05beb54105d3873237a40bad9afcdd4763…](https://github.com/google/fuzzbench/blob/05beb54105d3873237a40bad9afcdd47639144b6/experiment/run_experiment.py)

> config['runner_memory'] = config.get('runner_memory', '12GB')
>
> — [github.com/google/fuzzbench/blob/05beb54105d3873237a40bad9afcdd4763…](https://github.com/google/fuzzbench/blob/05beb54105d3873237a40bad9afcdd47639144b6/experiment/run_experiment.py)

> RUN cd /libafl && git pull && git checkout b4efb6151550a37f61a869acf2957a1b07894a93 || true
>
> — [github.com/google/fuzzbench/blob/05beb54105d3873237a40bad9afcdd4763…](https://github.com/google/fuzzbench/blob/05beb54105d3873237a40bad9afcdd47639144b6/fuzzers/libafl/builder.Dockerfile)

> sh /rustup.sh --default-toolchain nightly-2024-03-12 -y
>
> — [github.com/google/fuzzbench/blob/05beb54105d3873237a40bad9afcdd4763…](https://github.com/google/fuzzbench/blob/05beb54105d3873237a40bad9afcdd47639144b6/fuzzers/libafl/builder.Dockerfile)

> git checkout defe9084aed5a80ac32fe9a1f3ff00baf97738c6
>
> — [github.com/google/fuzzbench/blob/7c70037a73d2cc66627c6109d53d20b359…](https://github.com/google/fuzzbench/blob/7c70037a73d2cc66627c6109d53d20b3594f85c9/fuzzers/libafl_libfuzzer/builder.Dockerfile)

> cp ./target/release-fuzzbench/libafl_libfuzzer_runtime.a /usr/lib/libFuzzer.a
>
> — [github.com/google/fuzzbench/blob/7c70037a73d2cc66627c6109d53d20b359…](https://github.com/google/fuzzbench/blob/7c70037a73d2cc66627c6109d53d20b3594f85c9/fuzzers/libafl_libfuzzer/builder.Dockerfile)

> To use `libafl_libfuzzer` on Rust harnesses which use `libfuzzer-sys`, all you need to do is change the following line in your Cargo.toml:
>
> — [github.com/AFLplusplus/LibAFL/blob/29307f7cc04f18d672889d2688b70193…](https://github.com/AFLplusplus/LibAFL/blob/29307f7cc04f18d672889d2688b701933557e92c/crates/libafl_libfuzzer/README.md)

> `libafl_libfuzzer` currently has known support for Rust, C, and C++ targets on Linux and macOS.
>
> — [github.com/AFLplusplus/LibAFL/blob/29307f7cc04f18d672889d2688b70193…](https://github.com/AFLplusplus/LibAFL/blob/29307f7cc04f18d672889d2688b701933557e92c/crates/libafl_libfuzzer/README.md)

> Users reach 120k execs/sec in frida-mode on a phone (using all cores).
>
> — [github.com/AFLplusplus/LibAFL/blob/29307f7cc04f18d672889d2688b70193…](https://github.com/AFLplusplus/LibAFL/blob/29307f7cc04f18d672889d2688b701933557e92c/README.md)

</details>
