# diff-match-patch-rs

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Diffing](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Rust port of Google's diff-match-patch; patch_apply is 17x to 23x faster than other Rust ports, but diffing is roughly level with them and behind go-diff.

| | |
|---|---|
| **Beats** | The diff_match_patch 0.1.1 and dmp 0.2.0 crates (ports of Google diff-match-patch); go-diff, the npm and PyPI diff-match-patch packages alongside |
| **Claimed result** | README table, mean per run on one pair of texts: diff 32.699 ms (Efficient mode) and 33.171 ms (Compat) vs 56.618 ms (diff_match_patch 0.1.1), 56.609 ms (dmp 0.2.0) and 30.31 ms (go-diff); patch_apply 533.17 µs (Efficient) and 993.90 µs (Compat) vs 9.00 ms, 12.25 ms, 118.2 ms (go-diff), 1.07 ms (npm) and 0.25 ms (Python). Benchmark repository table: diff 64.66 ms vs 68.108 ms, 69.019 ms and 50.31 ms (go-diff); patch 631.13 µs vs 10.596 ms, 14.654 ms and 135.2 ms. |
| **Workload** | diff_main and patch_apply on one pair of English texts of about 15 KB (testdata/txt_old.txt and txt_new.txt), criterion for the Rust crates, go test, tinybench and timeit for the others. |
| **Metric** | time |
| **Toolchain** | criterion; Go, Node and Python harnesses in the companion repository; versions not stated |
| **Measured** | 2025-01 |
| **Last commit** | 2026-03-27 |
| **Platforms** | Any Rust target, including wasm32 |
| **Install** | cargo add diff-match-patch-rs |
| **Links** | [repository](https://github.com/AnubhabB/diff-match-patch-rs) · [documentation](https://docs.rs/diff-match-patch-rs) · [benchmark](https://github.com/AnubhabB/diff-match-patch-rs/blob/0b5931ce7c4cee3dad07e2fbfa9ff9f948702b9b/README.md) |

## Verdict

The big win is in patch_apply: 533 µs against 9.00 ms and 12.25 ms for the other Rust ports in the README table. Diffing, which the crates.io tagline calls "the fastest implementation of Myer's diff", is not clearly faster: the README shows 32.7 vs 56.6 ms, but the linked benchmark repository shows 64.66 vs 68.108 ms, about 5% (derived from page data), and go-diff diffed faster in both tables.

**Why tier C:** First-party. The benchmark harnesses for Rust, Go, Node and Python are in a public companion repository with the test texts, but no machine, OS or compiler versions are given and the two published tables disagree.

## Use it when

- Applying diff-match-patch patches in Rust, where it was 17x to 23x faster than the other Rust ports (derived from the README table)
- You need patches that interoperate with the JavaScript, Python or Go implementations (Compat mode)

## Skip it when

- Plain line or word diffs, where the similar or imara-diff crates are the usual choice and dmp-style character diffs are not needed
- You expect a large diff-speed gain over other Rust ports: the companion benchmark shows about 5%

## How it is fast

Efficient mode diffs and patches raw bytes (&[u8]) instead of chars, and the patch path avoids the clone that diff_match_patch needs because its patch_apply takes the diffs mutably. Compat mode works on &[char] to keep patches interchangeable with other implementations, at about twice the patch time.

## What it costs

- Efficient-mode diffs and patches are not compatible with other diff-match-patch implementations
- Compat mode roughly doubles patch time

## Problems with the evidence

- The README and the benchmark repository it links publish different numbers for the same libraries (diff 32.7 vs 64.7 ms for this crate), with no explanation
- One 15 KB text pair; no hardware or toolchain stated
- The Python diff_main mean of 1.01 s matches diff-match-patch's default Diff_Timeout of one second, so that row is likely a cut-off rather than a completed diff
- go-diff produced more diff operations than the others (about 3000 vs 2300), per the README
- No independent benchmark found

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-08</summary>

> **Fastest**, **accurate** and **wasm ready** implementation of [Diff Match Patch](https://github.com/dmsnell/diff-match-patch) in Rust based on [Myers' diff algorithm](https://neil.fraser.name/writing/diff/myers.pdf).
>
> — [github.com/AnubhabB/diff-match-patch-rs/blob/0b5931ce7c4cee3dad07e2…](https://github.com/AnubhabB/diff-match-patch-rs/blob/0b5931ce7c4cee3dad07e2fbfa9ff9f948702b9b/README.md)

> - Exposes two modes of operating with `diff-match-patch`, a `Efficient` mode and `Compat` mode. While the `Efficient` mode squeezes out the max performance the `Compat` mode ensures compatibility across other libraries or implementations (rust or otherwise). According to [Benchmarks](#benchmarks), our slower `Compat` mode is still faster than other implementations in rust.
>
> — [github.com/AnubhabB/diff-match-patch-rs/blob/0b5931ce7c4cee3dad07e2…](https://github.com/AnubhabB/diff-match-patch-rs/blob/0b5931ce7c4cee3dad07e2fbfa9ff9f948702b9b/README.md)

> | `rust`  | [diff_match_patch v0.1.1](https://crates.io/crates/diff_match_patch)[^1]                 | 56.618 ms | 9.00 ms    | Criterion   | -          |    ✅   | | `rust`  | [dmp v0.2.0](https://crates.io/crates/dmp)                                               | 56.609 ms | 12.25 ms   | Criterion   | -          |    ✅   | | `rust`  | [diff-match-patch-rs](https://github.com/AnubhabB/diff-match…
>
> — [github.com/AnubhabB/diff-match-patch-rs/blob/0b5931ce7c4cee3dad07e2…](https://github.com/AnubhabB/diff-match-patch-rs/blob/0b5931ce7c4cee3dad07e2fbfa9ff9f948702b9b/README.md)

> [^2]: [go-diff](https://github.com/sergi/go-diff) is technically a correct implementation but it generates far more diffs than any other implementation I've tested. E.g. In our test data [here](https://github.com/AnubhabB/diff-match-patch-rs-bench/testdata) the go lib ends up generating `~3000` diffs while other implementations are generating `~2300` diffs. My guess is one of the cleanup passes ar…
>
> — [github.com/AnubhabB/diff-match-patch-rs/blob/0b5931ce7c4cee3dad07e2…](https://github.com/AnubhabB/diff-match-patch-rs/blob/0b5931ce7c4cee3dad07e2fbfa9ff9f948702b9b/README.md)

> | `rust`  | [diff_match_patch v0.1.1<sup>**</sup>](https://crates.io/crates/diff_match_patch)        | 68.108 ms | 10.596 ms | Criterion   | -           |    ✅   |
>
> — [github.com/AnubhabB/diff-match-patch-rs-bench/blob/46bfa7ace36ee21b…](https://github.com/AnubhabB/diff-match-patch-rs-bench/blob/46bfa7ace36ee21b124e8c2a5ea496bbc9ac2192/README.md)

> | `rust`  | [dmp v0.2.0](https://crates.io/crates/dmp)                                               | 69.019 ms | 14.654 ms | Criterion   | -           |    ✅   | | `rust`  | [diff-match-patch-rs](https://github.com/AnubhabB/diff-match-patch-rs.git)<sup>our</sup> | 64.66 ms  | 631.13 µs | Criterion   | `Efficient` |    ✅   | | `rust`  | [diff-match-patch-rs](https://github.com/AnubhabB/diff-match…
>
> — [github.com/AnubhabB/diff-match-patch-rs-bench/blob/46bfa7ace36ee21b…](https://github.com/AnubhabB/diff-match-patch-rs-bench/blob/46bfa7ace36ee21b124e8c2a5ea496bbc9ac2192/README.md)

> elapsed = timeit.timeit(stmt="dmp.diff_main(TEXT_OLD, TEXT_NEW)", globals=locals(), number=EXEC_COUNT)
>
> — [github.com/AnubhabB/diff-match-patch-rs-bench/blob/46bfa7ace36ee21b…](https://github.com/AnubhabB/diff-match-patch-rs-bench/blob/46bfa7ace36ee21b124e8c2a5ea496bbc9ac2192/py/bench.py)

> The fastest implementation of Myer's diff algorithm
>
> — [crates.io/api/v1/crates/diff-match-patch-rs](https://crates.io/api/v1/crates/diff-match-patch-rs)

</details>
