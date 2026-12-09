# Fuzzing

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md)</sub>

**The default:** cargo-fuzz (libFuzzer through libfuzzer-sys).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**LibAFL (fuzzing library, and libafl_libfuzzer as a drop-in for cargo-fuzz)**](aflplusplus-libafl.md) | Rust fuzzing library whose FuzzBench fuzzer tops libFuzzer's coverage score (98.92 vs 93.02), with a drop-in libFuzzer replacement for cargo-fuzz harnesses. | A | 🟡 Holds up in part |
| [**afl.rs / cargo-afl (AFL++ for Rust)**](rust-fuzz-afl-rs.md) | Runs AFL++ on Rust fuzz targets; an independent 20-crate study found it beat cargo-fuzz on six targets to two with seeds, but tied without them. | B | 🟡 Holds up in part |
| [**honggfuzz-rs (Honggfuzz for Rust)**](rust-fuzz-honggfuzz-rs.md) | Runs Google's Honggfuzz on Rust fuzz targets; an independent 20-crate study found it beat cargo-fuzz on eight targets to three and reached the most unsafe code. | B | 🟡 Holds up in part |
| [**fzero (grammar-based fuzz input generator)**](gamozolabs-fzero-fuzzer.md) | Compiles a JSON grammar into a standalone Rust input generator; against the F1 fuzzer it was 1.14x to 5.05x faster on an HTML grammar but tied or up to 16% slower on a JSON grammar. | C | 🟡 Holds up in part |
| [**FANDANGO-RS (constrained grammar-based input generator)**](fandango-fuzzer-fandango-rs.md) | Rust reimplementation of the FANDANGO constrained input generator, reported 3-4 orders of magnitude faster than the Python original. | D | 🟡 Holds up in part |
