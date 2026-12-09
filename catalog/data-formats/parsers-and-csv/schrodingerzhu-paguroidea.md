# Paguroidea (pag, Flap-style fused lexer-parser generator)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Parsers and CSV](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · No open-source license · `Rust` · `MIT OR Apache-2.0` · 🔴 abandoned

> Parser generator that fuses lexing into parsing (Flap's DGNF); about 5-6x faster than pest on CSV and JSON, but behind the csv crate and serde_json on most inputs, nightly-only and abandoned.

| | |
|---|---|
| **Beats** | pest (the usual parser generator), plus the csv crate and serde_json as hand-written specialist parsers |
| **Claimed result** | Random CSV: pag 637.64 µs, csv crate 541.72 µs, pest 3.7364 ms. Random JSON: pag 22.650 ns, serde_json 12.587 ns, pest 178.17 ns. twitter.json: pag 1.0941 ms, serde_json 1.2295 ms, pest 5.3055 ms (Criterion medians). |
| **Workload** | Parsing generated random CSV (1,000 records) and random JSON, and the twitter.json file, from an in-memory string; pag and pest build parse trees, csv collects StringRecords, serde_json builds a Value |
| **Metric** | time per parse (Criterion median) and throughput (MiB/s) |
| **Toolchain** | nightly Rust (1.71+ at the time); snmalloc as global allocator in the benches |
| **Measured** | 2023-06 |
| **Last commit** | 2023-06-19 |
| **Platforms** | Nightly Rust only (portable_simd, core_intrinsics) |
| **Install** | cargo add pag-parser (nightly toolchain) |
| **Links** | [repository](https://github.com/SchrodingerZhu/paguroidea) · [documentation](https://docs.rs/pag-parser) · [benchmark](https://github.com/SchrodingerZhu/paguroidea/blob/c85d214e6401702256752469b73dea09a1ab7788/README.md) |

## Verdict

Against pest the gain is real and large: 637.64 µs vs 3.7364 ms on random CSV (5.9x) and 1.0941 ms vs 5.3055 ms on twitter.json (4.8x). Against the specialist parsers it is mixed: the csv crate was faster (541.72 µs), serde_json was faster on small random JSON (12.587 ns vs 22.650 ns), and the twitter.json win over serde_json (1.0941 ms vs 1.2295 ms) compares a span parse tree with serde_json building a full Value. The project is a nightly-only 0.1.0-alpha.1 that has had no commit since June 2023.

**Why tier C:** First-party Criterion benches in the repository (benches/csv, benches/json) with generated inputs and a snmalloc global allocator for all parsers; no hardware, date or compiler version beyond nightly is given with the table.

## Use it when

- Studying fused lexer-parser generation as an alternative to pest's PEG approach

## Skip it when

- Production parsing: it is an unmaintained alpha that needs nightly Rust
- Parsing CSV or JSON, where the csv crate and serde_json are as fast or faster and produce usable values

## How it is fast

Normalizes the grammar into deterministic Greibach normal form so each parser routine runs a small local lexer instead of a global tokenizer, then fuses lexer and parser into code that only branches on individual characters, with explicit tail calls and batched SIMD or lookup-table lookahead over repeated character sets.

## What it costs

- Grammar syntax was still changing; no arbitrary semantic actions
- Requires nightly-only features in the crate that contains the parser

## Problems with the evidence

- The twitter.json comparison pits pag's parse tree against serde_json allocating a full Value
- Small random JSON input (22 ns per parse) mostly measures fixed overhead
- All benches use snmalloc rather than the system allocator; no hardware stated
- No commits since June 2023

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-09</summary>

> throughput/pag          time:   [635.88 µs 637.64 µs 639.46 µs]
>
> — [github.com/SchrodingerZhu/paguroidea/blob/c85d214e6401702256752469b…](https://github.com/SchrodingerZhu/paguroidea/blob/c85d214e6401702256752469b73dea09a1ab7788/README.md)

> throughput/csv          time:   [528.36 µs 541.72 µs 559.54 µs]
>
> — [github.com/SchrodingerZhu/paguroidea/blob/c85d214e6401702256752469b…](https://github.com/SchrodingerZhu/paguroidea/blob/c85d214e6401702256752469b73dea09a1ab7788/README.md)

> throughput/pest         time:   [3.7278 ms 3.7364 ms 3.7460 ms]
>
> — [github.com/SchrodingerZhu/paguroidea/blob/c85d214e6401702256752469b…](https://github.com/SchrodingerZhu/paguroidea/blob/c85d214e6401702256752469b73dea09a1ab7788/README.md)

> random-json/pag-json    time:   [22.634 ns 22.650 ns 22.666 ns]
>
> — [github.com/SchrodingerZhu/paguroidea/blob/c85d214e6401702256752469b…](https://github.com/SchrodingerZhu/paguroidea/blob/c85d214e6401702256752469b73dea09a1ab7788/README.md)

> random-json/serde-json  time:   [12.493 ns 12.587 ns 12.694 ns]
>
> — [github.com/SchrodingerZhu/paguroidea/blob/c85d214e6401702256752469b…](https://github.com/SchrodingerZhu/paguroidea/blob/c85d214e6401702256752469b73dea09a1ab7788/README.md)

> random-json/pest-json   time:   [177.38 ns 178.17 ns 179.17 ns]
>
> — [github.com/SchrodingerZhu/paguroidea/blob/c85d214e6401702256752469b…](https://github.com/SchrodingerZhu/paguroidea/blob/c85d214e6401702256752469b73dea09a1ab7788/README.md)

> twitter-json/pag-json   time:   [1.0923 ms 1.0941 ms 1.0961 ms]
>
> — [github.com/SchrodingerZhu/paguroidea/blob/c85d214e6401702256752469b…](https://github.com/SchrodingerZhu/paguroidea/blob/c85d214e6401702256752469b73dea09a1ab7788/README.md)

> twitter-json/serde-json time:   [1.2281 ms 1.2295 ms 1.2312 ms]
>
> — [github.com/SchrodingerZhu/paguroidea/blob/c85d214e6401702256752469b…](https://github.com/SchrodingerZhu/paguroidea/blob/c85d214e6401702256752469b73dea09a1ab7788/README.md)

> twitter-json/pest-json  time:   [5.2977 ms 5.3055 ms 5.3148 ms]
>
> — [github.com/SchrodingerZhu/paguroidea/blob/c85d214e6401702256752469b…](https://github.com/SchrodingerZhu/paguroidea/blob/c85d214e6401702256752469b73dea09a1ab7788/README.md)

> For some reasons (mostly performance issues), only nightly rust (1.71+) is supported for now.
>
> — [github.com/SchrodingerZhu/paguroidea/blob/c85d214e6401702256752469b…](https://github.com/SchrodingerZhu/paguroidea/blob/c85d214e6401702256752469b73dea09a1ab7788/README.md)

> serde_json::from_str::<Value>(data).unwrap();
>
> — [github.com/SchrodingerZhu/paguroidea/blob/c85d214e6401702256752469b…](https://github.com/SchrodingerZhu/paguroidea/blob/c85d214e6401702256752469b73dea09a1ab7788/benches/json/benches/benchmarks.rs)

> static ALLOC: snmalloc_rs::SnMalloc = snmalloc_rs::SnMalloc;
>
> — [github.com/SchrodingerZhu/paguroidea/blob/c85d214e6401702256752469b…](https://github.com/SchrodingerZhu/paguroidea/blob/c85d214e6401702256752469b73dea09a1ab7788/benches/json/benches/benchmarks.rs)

> assert_eq!(parse(&data).unwrap().children().len(), 1000);
>
> — [github.com/SchrodingerZhu/paguroidea/blob/c85d214e6401702256752469b…](https://github.com/SchrodingerZhu/paguroidea/blob/c85d214e6401702256752469b73dea09a1ab7788/benches/csv/benches/benchmarks.rs)

> version = "0.1.0-alpha.1"
>
> — [github.com/SchrodingerZhu/paguroidea/blob/c85d214e6401702256752469b…](https://github.com/SchrodingerZhu/paguroidea/blob/c85d214e6401702256752469b73dea09a1ab7788/Cargo.toml)

> throughput/pest time: [3.7278 ms 3.7364 ms 3.7460 ms]
>
> — [users.rust-lang.org/t/introduce-paguroidea-parser-generator/94690](https://users.rust-lang.org/t/introduce-paguroidea-parser-generator/94690)

</details>
