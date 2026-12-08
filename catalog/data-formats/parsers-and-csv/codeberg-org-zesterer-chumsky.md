# chumsky (parser combinators)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Parsers and CSV](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Parser combinator library built for error recovery; 1.4x faster than nom 8 in a third-party run, and 2.5x faster than nom 7 in its own table.

| | |
|---|---|
| **Beats** | nom 7.1.3 parser combinators (chumsky's own JSON benchmark); nom 8.0.0 in parse-rosetta-rs |
| **Claimed result** | chumsky README: JSON parse 210.43 µs (533 MB/s) vs 526.52 µs (213 MB/s) for nom; check-only mode 140.77 µs; winnow 178.91 µs; serde_json 477.41 µs. parse-rosetta-rs: canada.json 47ms vs 68ms for nom v8.0.0, debug build 5s vs 3s, release binary overhead 161 KiB vs 88 KiB (chumsky v0.12.0). About 2.5x and 1.4x faster than nom (ratios derived from page data) |
| **Workload** | chumsky's README: criterion benchmark parsing a 107 KB sample JSON file into a borrowed JSON tree (strings as &[u8] slices of the input), with each library's parser written idiomatically; serde_json parses into Value with preserve_order. parse-rosetta-rs: each library's example app parses nativejson-benchmark canada.json (number-heavy) once per process, timed with hyperfine; build time is a clean debug build. |
| **Metric** | time |
| **Hardware** | AMD Ryzen 7 3700X, single core (chumsky README); x86_64 Linux machine, CPU model not stated (parse-rosetta-rs) |
| **OS** | Linux 6.17.9-76061709-generic (x86_64) for parse-rosetta-rs; not stated for chumsky's table |
| **Toolchain** | parse-rosetta-rs: rustc 1.94.1 (e408947bf 2026-03-25), cargo -j 8; chumsky's table: not stated (criterion, bench profile with debug = true) |
| **Measured** | 2025-04-06 |
| **Last commit** | 2026-11-30 |
| **Platforms** | portable; no_std |
| **Install** | cargo add chumsky |
| **Links** | [repository](https://codeberg.org/zesterer/chumsky) · [documentation](https://docs.rs/chumsky) · [benchmark](https://github.com/zesterer/chumsky/blob/4879268c589b18927df6ec21331e66d7fb56df86/README.md) |

## Verdict

chumsky's README table has its JSON parser at 210.43 µs against 526.52 µs for nom, but that nom is 7.1.3: a nom 8 benchmark was added a week after the table and never published. The independent parse-rosetta-rs run puts chumsky 0.12 at 47ms against 68ms for nom 8 on canada.json, a 1.4x gap rather than 2.5x, with a slower debug build (5s vs 3s) and nearly twice nom's binary overhead. winnow beats chumsky's full parse in both.

**Why tier B:** Includes a third-party harness (parse-rosetta-rs, maintained by the author of the competing winnow) with rustc and kernel stated but no CPU model; chumsky's own criterion table states the CPU but no toolchain.

## Use it when

- You want error recovery and rich diagnostics (a compiler or language front end) and still need parsing to be quick
- You only need to validate input: check-only mode avoids building output at all

## Skip it when

- Raw speed or build time is the priority: winnow beats chumsky's full parse in both published comparisons and builds faster
- Parsing JSON: serde_json or a SIMD JSON crate is the better tool
- Binary size matters: parse-rosetta-rs measures nearly twice nom's overhead

## How it is fast

Since the 1.0 rewrite, parsers can return slices of the input instead of allocating (zero-copy), and GAT-based modes let the same parser run with or without producing output, so check() skips building values entirely. The error type is a parameter: with EmptyErr, as in the benchmark, failed alternatives carry no diagnostic payload.

## What it costs

- Heavy generic types: parse-rosetta-rs measures a 5s debug build against 3s for nom and 1s for winnow
- Larger binaries than nom or winnow in the same comparison
- About 130 unsafe blocks, functions and impls in the library source
- Frequent breaking releases: 0.10 to 0.14 between March 2025 and November 2026

## Problems with the evidence

- The README's nom row is nom 7.1.3; the json bench gained a nom 8 variant on 2025-04-14, after the table was written, and its numbers were never published
- The README itself says 'Chumsky is faster than X' is too strong a statement, since this is one benchmark with one set of implementations
- The fast rows use EmptyErr; the bench also has Rich-error variants with no published numbers, and errors are chumsky's main selling point
- parse-rosetta-rs times one number-heavy file per process, including startup and file reading, and is maintained by winnow's author; its nom app uses VerboseError
- The README table was measured around the 0.10 release (March-April 2025) and has not been rerun for 0.11 to 0.14; the project moved from GitHub to Codeberg, where the GitHub mirror stopped in March 2026

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-08</summary>

> | 1       | `chumsky` (check-only)                               | 140.77 µs                | 797 MB/s   |
>
> — [github.com/zesterer/chumsky/blob/4879268c589b18927df6ec21331e66d7fb…](https://github.com/zesterer/chumsky/blob/4879268c589b18927df6ec21331e66d7fb56df86/README.md)

> | 2       | [`winnow`](https://github.com/winnow-rs/winnow)      | 178.91 µs                | 627 MB/s   |
>
> — [github.com/zesterer/chumsky/blob/4879268c589b18927df6ec21331e66d7fb…](https://github.com/zesterer/chumsky/blob/4879268c589b18927df6ec21331e66d7fb56df86/README.md)

> | 3       | `chumsky`                                            | 210.43 µs                | 533 MB/s   |
>
> — [github.com/zesterer/chumsky/blob/4879268c589b18927df6ec21331e66d7fb…](https://github.com/zesterer/chumsky/blob/4879268c589b18927df6ec21331e66d7fb56df86/README.md)

> | 5       | [`serde_json`](https://github.com/serde-rs/json)     | 477.41 µs                | 235 MB/s   |
>
> — [github.com/zesterer/chumsky/blob/4879268c589b18927df6ec21331e66d7fb…](https://github.com/zesterer/chumsky/blob/4879268c589b18927df6ec21331e66d7fb56df86/README.md)

> | 6       | [`nom`](https://github.com/rust-bakery/nom)          | 526.52 µs                | 213 MB/s   |
>
> — [github.com/zesterer/chumsky/blob/4879268c589b18927df6ec21331e66d7fb…](https://github.com/zesterer/chumsky/blob/4879268c589b18927df6ec21331e66d7fb56df86/README.md)

> 'Chumsky is faster than X' or 'chumsky is slower than Y' is too strong a statement: this is just one particular benchmark with one particular set of implementations and one particular workload.
>
> — [github.com/zesterer/chumsky/blob/4879268c589b18927df6ec21331e66d7fb…](https://github.com/zesterer/chumsky/blob/4879268c589b18927df6ec21331e66d7fb56df86/README.md)

> Benchmarks were performed on a single core of an AMD Ryzen 7 3700x.
>
> — [github.com/zesterer/chumsky/blob/4879268c589b18927df6ec21331e66d7fb…](https://github.com/zesterer/chumsky/blob/4879268c589b18927df6ec21331e66d7fb56df86/README.md)

> name = "nom" version = "7.1.3"
>
> — [github.com/zesterer/chumsky/blob/d478c32d709311b5e54cfacabff44c470e…](https://github.com/zesterer/chumsky/blob/d478c32d709311b5e54cfacabff44c470e519424/Cargo.lock)

> let json = chumsky_zero_copy::json::<EmptyErr>();
>
> — [github.com/zesterer/chumsky/blob/4879268c589b18927df6ec21331e66d7fb…](https://github.com/zesterer/chumsky/blob/4879268c589b18927df6ec21331e66d7fb56df86/benches/json.rs)

> c.bench_function("json_nom8", {
>
> — [github.com/zesterer/chumsky/blob/4879268c589b18927df6ec21331e66d7fb…](https://github.com/zesterer/chumsky/blob/4879268c589b18927df6ec21331e66d7fb56df86/benches/json.rs)

> serde_json = { version = "1.0", features = ["preserve_order"] }
>
> — [github.com/zesterer/chumsky/blob/4879268c589b18927df6ec21331e66d7fb…](https://github.com/zesterer/chumsky/blob/4879268c589b18927df6ec21331e66d7fb56df86/Cargo.toml)

> chumsky | 161 KiB | 5s | 47ms | ![Download count](https://img.shields.io/crates/dr/chumsky) | v0.12.0
>
> — [github.com/rosetta-rs/parse-rosetta-rs/blob/fb5145752a7189ba2c85ec8…](https://github.com/rosetta-rs/parse-rosetta-rs/blob/fb5145752a7189ba2c85ec874e33ef0cbc9de658/README.md)

> nom | 88 KiB | 3s | 68ms | ![Download count](https://img.shields.io/crates/dr/nom) | v8.0.0
>
> — [github.com/rosetta-rs/parse-rosetta-rs/blob/fb5145752a7189ba2c85ec8…](https://github.com/rosetta-rs/parse-rosetta-rs/blob/fb5145752a7189ba2c85ec874e33ef0cbc9de658/README.md)

> *System: Linux 6.17.9-76061709-generic (x86_64), rustc 1.94.1 (e408947bf 2026-03-25) w/ `-j 8`*
>
> — [github.com/rosetta-rs/parse-rosetta-rs/blob/fb5145752a7189ba2c85ec8…](https://github.com/rosetta-rs/parse-rosetta-rs/blob/fb5145752a7189ba2c85ec874e33ef0cbc9de658/README.md)

</details>
