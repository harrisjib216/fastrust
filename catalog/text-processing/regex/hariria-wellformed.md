# wellformed-validate

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Regular expressions](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Hand-written TIN/SSN/ZIP format validators; the README's 94x win over regex compares against a scan of every built-in pattern, not one regex.

| | |
|---|---|
| **Beats** | regex::Regex::is_match for short format checks (SSN, EIN, ZIP) |
| **Claimed result** | SSN format check 1.4 ns hand-written vs 132 ns 'Regex' (94x) and 8,000 ns Vectorscan |
| **Workload** | Validating one short ASCII SSN string |
| **Metric** | time per check |
| **Toolchain** | Criterion |
| **Last commit** | 2026-06-30 |
| **Platforms** | portable; optional Vectorscan backend |
| **Install** | cargo add wellformed-validate |
| **Links** | [repository](https://github.com/hariria/wellformed) · [documentation](https://docs.rs/wellformed-validate) · [benchmark](https://github.com/hariria/wellformed/blob/31b1ac87852cdb5666c5ec9420f78b972b3d57d2/wellformed-validate/README.md) |

## Verdict

A hand-written byte check for an 11-character SSN format at 1.4 ns is plausible and faster than any regex, but the '132 ns' regex figure is not a single Regex::is_match: the repository's regex benchmark (scan_ssn) runs PatternDb::scan, which tries every built-in pattern and collects matches into a set. The 94x ratio therefore overstates the gap against one compiled regex.

**Why tier C:** First-party local Criterion numbers with no hardware, compiler or date; the benchmark code is published and shows what was actually timed.

## Use it when

- You validate US tax IDs or ZIP codes at very high rates and want the IRS rules built in

## Skip it when

- You need arbitrary patterns: a single precompiled regex::Regex is the simpler tool and much faster than the README's 132 ns suggests for one pattern

## How it is fast

Fixed-format checks are direct byte comparisons with early exit, fully inlined, with no automaton or allocation.

## What it costs

- Only the fixed formats the crate ships

## Problems with the evidence

- The regex number comes from PatternDb::scan over all built-in patterns, not a single Regex::is_match as the README table labels it
- The Vectorscan figure includes building a new scanner on every scan call
- No hardware, compiler or date

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-08</summary>

> | Hand-written (`is_ssn_format`) | 1.4 ns | | Regex (`Regex::is_match`) | 132 ns |
>
> — [github.com/hariria/wellformed/blob/31b1ac87852cdb5666c5ec9420f78b97…](https://github.com/hariria/wellformed/blob/31b1ac87852cdb5666c5ec9420f78b972b3d57d2/wellformed-validate/README.md)

> | Hand-written | 1.4 ns | 1x | | Regex | 132 ns | 94x slower | | Vectorscan | 8,000 ns | 5,714x slower |
>
> — [github.com/hariria/wellformed/blob/31b1ac87852cdb5666c5ec9420f78b97…](https://github.com/hariria/wellformed/blob/31b1ac87852cdb5666c5ec9420f78b972b3d57d2/wellformed-validate/README.md)

> These figures come from local criterion benchmarks on short ASCII identifiers.
>
> — [github.com/hariria/wellformed/blob/31b1ac87852cdb5666c5ec9420f78b97…](https://github.com/hariria/wellformed/blob/31b1ac87852cdb5666c5ec9420f78b972b3d57d2/wellformed-validate/README.md)

> group.bench_function("scan_ssn", |b| b.iter(|| db.scan(black_box("123-45-6789"))));
>
> — [github.com/hariria/wellformed/blob/31b1ac87852cdb5666c5ec9420f78b97…](https://github.com/hariria/wellformed/blob/31b1ac87852cdb5666c5ec9420f78b972b3d57d2/wellformed-validate/benches/pattern_matching.rs)

> for (id, regex) in &COMPILED.patterns {                 if regex.is_match(input) {                     result.matches.insert(*id);
>
> — [github.com/hariria/wellformed/blob/31b1ac87852cdb5666c5ec9420f78b97…](https://github.com/hariria/wellformed/blob/31b1ac87852cdb5666c5ec9420f78b972b3d57d2/wellformed-validate/src/patterns.rs)

> let mut scanner = match BlockScanner::new(&self.database) {
>
> — [github.com/hariria/wellformed/blob/31b1ac87852cdb5666c5ec9420f78b97…](https://github.com/hariria/wellformed/blob/31b1ac87852cdb5666c5ec9420f78b972b3d57d2/wellformed-validate/src/patterns.rs)

</details>
