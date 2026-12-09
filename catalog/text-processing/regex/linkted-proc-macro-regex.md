# proc-macro-regex (regex compiled to Rust code at build time)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Regular expressions](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `BSD-3-Clause` · 🟡 stale

> Macro that turns a fixed regex into a dependency-free matching function at compile time; 13% to 68% more throughput than regex 1.x in 2021 on three short anchored patterns.

| | |
|---|---|
| **Beats** | regex crate 1.x (Regex::is_match), as of 2021 |
| **Claimed result** | Throughput, proc-macro-regex vs regex: E-Mail 743.95 vs 441.67 MiB/s (68.44 %), URL 584.62 vs 519.00 MiB/s (12.64 %), IPv6 746.92 vs 473.38 MiB/s (57.78 %). |
| **Workload** | is_match of anchored (^...$) patterns on single short strings: example@example.org, https://www.example.org/page?param=value and fe80::1ff:fe23:4567:890a |
| **Metric** | throughput (MiB/s, Criterion) |
| **Toolchain** | rustc 1.53.0-nightly (392ba2ba1 2021-04-17) |
| **Measured** | 2021-04 |
| **Last commit** | 2022-06-05 |
| **Platforms** | Any Rust target; generated code works in no_std |
| **Install** | cargo add proc-macro-regex |
| **Links** | [repository](https://github.com/LinkTed/proc-macro-regex) · [documentation](https://docs.rs/proc-macro-regex) · [benchmark](https://github.com/LinkTed/proc-macro-regex/blob/66608f2a270ee45852f00d8ceaec08d8e29cead4/README.md) |

## Verdict

The README table shows 12.64% to 68.44% more throughput than regex for whole-string is_match on an e-mail, a URL and an IPv6 pattern, but those inputs are 19 to 40 bytes, so the numbers mostly reflect per-call overhead, and they were measured in April 2021 with a rustc 1.53 nightly against a regex release that predates the 1.9 rewrite of regex's engines. The author notes it is slower than regex for pattern or word matching, and the crate has had no commit since June 2022.

**Why tier C:** First-party Criterion bench in the repository (benches/compare.rs) with the compiler stated; no hardware given and only three short inputs.

## Use it when

- You match a fixed pattern against many short strings and want no runtime regex dependency
- You need regex-style validation in no_std code

## Skip it when

- You need captures or runtime-built patterns, which it does not support
- You search for words or literals in longer text, where the author says regex is faster thanks to aho-corasick

## How it is fast

The regex! macro parses the pattern with regex-syntax at compile time and emits a DFA as plain Rust code, so there is no runtime compilation, lazy initialization or heap allocation, and LLVM can optimize the matcher for the one pattern.

## What it costs

- Compile time and code size grow with the pattern's DFA
- No group captures

## Problems with the evidence

- Measured against regex in April 2021; regex 1.9 (2023) replaced its matching engines, and the comparison was not rerun
- Inputs of 19 to 40 bytes make per-call overhead dominate
- No hardware stated

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> | E-Mail |  743.95 MiB/s | 441.67 MiB/s | 68.44 % | | URL    |  584.62 MiB/s | 519.00 MiB/s | 12.64 % | | IPv6   |  746.92 MiB/s | 473.38 MiB/s | 57.78 % |
>
> — [github.com/LinkTed/proc-macro-regex/blob/66608f2a270ee45852f00d8cea…](https://github.com/LinkTed/proc-macro-regex/blob/66608f2a270ee45852f00d8ceaec08d8e29cead4/README.md)

> This was compiled with `rustc 1.53.0-nightly (392ba2ba1 2021-04-17)`.
>
> — [github.com/LinkTed/proc-macro-regex/blob/66608f2a270ee45852f00d8cea…](https://github.com/LinkTed/proc-macro-regex/blob/66608f2a270ee45852f00d8ceaec08d8e29cead4/README.md)

> For pattern/word matching it is slower      because the [regex](https://crates.io/crates/regex) library uses      [aho-corasick](https://crates.io/crates/aho-corasick/).
>
> — [github.com/LinkTed/proc-macro-regex/blob/66608f2a270ee45852f00d8cea…](https://github.com/LinkTed/proc-macro-regex/blob/66608f2a270ee45852f00d8ceaec08d8e29cead4/README.md)

> * Currently, no group captures * No runtime regex generation
>
> — [github.com/LinkTed/proc-macro-regex/blob/66608f2a270ee45852f00d8cea…](https://github.com/LinkTed/proc-macro-regex/blob/66608f2a270ee45852f00d8ceaec08d8e29cead4/README.md)

> const INPUT_EMAIL: &str = "example@example.org"; const INPUT_URL: &str = "https://www.example.org/page?param=value"; const INPUT_IPV6: &str = "fe80::1ff:fe23:4567:890a";
>
> — [github.com/LinkTed/proc-macro-regex/blob/66608f2a270ee45852f00d8cea…](https://github.com/LinkTed/proc-macro-regex/blob/66608f2a270ee45852f00d8ceaec08d8e29cead4/benches/compare.rs)

> b.iter(|| regex_email.is_match(input))
>
> — [github.com/LinkTed/proc-macro-regex/blob/66608f2a270ee45852f00d8cea…](https://github.com/LinkTed/proc-macro-regex/blob/66608f2a270ee45852f00d8ceaec08d8e29cead4/benches/compare.rs)

> Approximately 12%-68% faster for no trivia regex
>
> — [users.rust-lang.org/t/proc-macro-regex-version-1-0-0/58851](https://users.rust-lang.org/t/proc-macro-regex-version-1-0-0/58851)

</details>
