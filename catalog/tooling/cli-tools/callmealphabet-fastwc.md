# fastwc

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> GNU-compatible wc in Rust that counts a 5 GiB random-byte file 72x faster than GNU wc in a UTF-8 locale.

| | |
|---|---|
| **Beats** | GNU wc (coreutils, version not stated) in the C.utf8 locale |
| **Claimed result** | random-5GiB.bin, one file: fastwc 0.2.7 1.169 ± 0.171 s vs GNU wc 84.274 ± 1.053 s (72.1× slower) and cw 15.124 s; four parts: 3.957 s vs GNU wc 89.419 s (22.6× slower) |
| **Workload** | hyperfine (2 runs, no warm-up) of the default wc counts (lines, words, bytes) on a 5 GiB file of random bytes, and on the same data split into four files, with LC_ALL=C.utf8. |
| **Metric** | time (mean wall clock) |
| **OS** | Linux |
| **Toolchain** | cargo build --release |
| **Last commit** | 2026-11-29 |
| **Platforms** | Linux |
| **Install** | cargo install fastwc |
| **Links** | [repository](https://github.com/CallMeAlphabet/fastwc) · [documentation](https://docs.rs/crate/fastwc) · [benchmark](https://github.com/CallMeAlphabet/fastwc/blob/6bf9c9faf2916cd22d111a117a1f51a98284e32a/README.md) |

## Verdict

On one 5 GiB file of random bytes, fastwc 0.2.7 took 1.169 s against 84.274 s for GNU wc, 72.1 times faster, and 3.957 s against 89.419 s on four parts. Random bytes in a UTF-8 locale are GNU wc's slowest path: every byte goes through multibyte decoding to count words. Text files, the C locale and line-only counts (wc -l) weren't measured, and each case has two runs and no warm-up.

**Why tier C:** First-party, with reproducible hyperfine commands, but the hardware is only linked off-site and the coreutils version isn't stated.

## Use it when

- You count words or characters in very large files under a UTF-8 locale

## Skip it when

- You only need wc -l, which GNU wc already does with a fast memchr-style loop
- Your scripts run under LC_ALL=C, where GNU wc avoids multibyte decoding

## How it is fast

It memory-maps the input and splits it across rayon threads, so even a single file is counted on every core, and SIMD kernels count newlines and word boundaries in each chunk. GNU wc reads one file at a time on one thread and decodes every multibyte character in a UTF-8 locale.

## What it costs

- Must track GNU wc's exact word and width rules, including locale-dependent whitespace

## Problems with the evidence

- Random binary data is GNU wc's worst case; no text corpus was measured
- fastwc uses every core on one file while GNU wc is single-threaded, and the core count isn't stated
- Two runs per case with no warm-up
- Measured on 0.2.7; crates.io is at 0.2.27
- Hardware only described on an external page

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-08</summary>

> | **random-5GiB.bin, one file** | **default** | **fastwc 0.2.7** | **1.169 ± 0.171 s** | **—** | | random-5GiB.bin, one file | default | GNU wc | 84.274 ± 1.053 s | 72.1× slower | | random-5GiB.bin, one file | default | cw | 15.124 ± 0.137 s | 12.9× slower |
>
> — [github.com/CallMeAlphabet/fastwc/blob/6bf9c9faf2916cd22d111a117a1f5…](https://github.com/CallMeAlphabet/fastwc/blob/6bf9c9faf2916cd22d111a117a1f51a98284e32a/README.md)

> | **random-5GiB.parts, four files** | **default** | **fastwc 0.2.7** | **3.957 ± 0.285 s** | **—** | | random-5GiB.parts, four files | default | GNU wc | 89.419 ± 4.285 s | 22.6× slower |
>
> — [github.com/CallMeAlphabet/fastwc/blob/6bf9c9faf2916cd22d111a117a1f5…](https://github.com/CallMeAlphabet/fastwc/blob/6bf9c9faf2916cd22d111a117a1f51a98284e32a/README.md)

> hyperfine --shell=default --warmup 0 --runs 2 \   'LC_ALL=C.utf8 ./target/release/fastwc "$HOME/benchmark-inputs/random-5GiB.bin" > /dev/null' \   'LC_ALL=C.utf8 wc "$HOME/benchmark-inputs/random-5GiB.bin" > /dev/null'
>
> — [github.com/CallMeAlphabet/fastwc/blob/6bf9c9faf2916cd22d111a117a1f5…](https://github.com/CallMeAlphabet/fastwc/blob/6bf9c9faf2916cd22d111a117a1f51a98284e32a/README.md)

</details>
