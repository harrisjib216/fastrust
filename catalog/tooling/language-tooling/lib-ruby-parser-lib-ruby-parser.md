# lib-ruby-parser (Ruby parser in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Rust port of MRI's parse.y that parses a 4M-line gem corpus about 5x faster than Ripper and 56x faster than whitequark/parser, but it is pinned to the Ruby 3.1 grammar.

| | |
|---|---|
| **Beats** | Ruby's own parsers: MRI's Ripper (Ripper.sexp) and the whitequark/parser gem |
| **Claimed result** | Corpus of 4,176,379 LOC: lib-ruby-parser ~4.4s vs Ripper ~24s ("~5 times faster", about 5.5x derived from page data) vs whitequark/parser ~245s (about 56x, derived from page data); March 2024 runs 4.4287733330 s vs Ripper 24.790103999897838 s on run 1. |
| **Workload** | Parse every .rb file of the top 300 gems (17,895 files, 170 MB) in one process; file reading done before the timer |
| **Metric** | total wall-clock parse time for the corpus |
| **Measured** | 2024-03 |
| **Last commit** | 2024-06-14 |
| **Platforms** | Any Rust target; no Ruby runtime needed |
| **Install** | cargo add lib-ruby-parser |
| **Links** | [repository](https://github.com/lib-ruby-parser/lib-ruby-parser) · [documentation](https://docs.rs/lib-ruby-parser) · [benchmark](https://github.com/lib-ruby-parser/lib-ruby-parser/blob/2682333b34f30c65846639982b27cda22eb363fd/README.md) |

## Verdict

The README's March 2024 runs over a 4.2M-line corpus of the top 300 gems take about 4.4 s against Ripper's 23 to 26 s and whitequark/parser's 245 s, and the harness is fair: both sides read every file before the timer starts and Ripper runs with GC disabled. The comparison has since aged out. Ruby 3.4 made Prism its default parser and Prism ships its own Rust bindings, while lib-ruby-parser still targets the Ruby 3.1.2 grammar and its last commit was in June 2024. The 5x figure is against a parser Ruby itself is moving away from.

**Why tier C:** First-party runs with the bench scripts and corpus download script in the repository; hardware, OS and Ruby/rustc versions not stated.

## Use it when

- Static analysis of Ruby 3.1-era code from Rust without a Ruby interpreter
- Batch parsing large Ruby corpora where whitequark/parser is the bottleneck

## Skip it when

- You need Ruby 3.2+ syntax: the crate follows the Ruby 3.1.2 grammar
- You can use Prism, which Ruby 3.4 ships as its default parser and which has maintained Rust bindings

## How it is fast

Generated from MRI's parse.y with a hand-written Rust lexer, producing a strongly typed AST directly in native code, with no Ruby VM objects, no GC and no per-node Ruby allocations.

## What it costs

- Grammar frozen at Ruby 3.1.2
- AST differs from whitequark/parser in places (strongly typed nullable fields)

## Problems with the evidence

- Ripper baseline runs with GC disabled; lib-ruby-parser run uses --drop-tokens
- Hardware and Ruby version not stated
- Ruby has since replaced Ripper-era parsing with Prism, which was not benchmarked

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> It's ~5 times faster than `Ripper`, Ripper parses 4M LOC in ~24s, `lib-ruby-parser` does it in ~4.5s.
>
> — [github.com/lib-ruby-parser/lib-ruby-parser/blob/2682333b34f30c65846…](https://github.com/lib-ruby-parser/lib-ruby-parser/blob/2682333b34f30c65846639982b27cda22eb363fd/README.md)

> It's much faster (the same corpus of 4M LOC can be parsed in 245s on the same machine)
>
> — [github.com/lib-ruby-parser/lib-ruby-parser/blob/2682333b34f30c65846…](https://github.com/lib-ruby-parser/lib-ruby-parser/blob/2682333b34f30c65846639982b27cda22eb363fd/README.md)

> Testing corpus has `4,176,379` LOC and `170,114,575` bytes so approximate parsing speed on my local machine is:
>
> — [github.com/lib-ruby-parser/lib-ruby-parser/blob/2682333b34f30c65846…](https://github.com/lib-ruby-parser/lib-ruby-parser/blob/2682333b34f30c65846639982b27cda22eb363fd/README.md)

> | lib-ruby-parser   | ~4.4s      | ~38,000,000      | ~950,000         |
>
> — [github.com/lib-ruby-parser/lib-ruby-parser/blob/2682333b34f30c65846…](https://github.com/lib-ruby-parser/lib-ruby-parser/blob/2682333b34f30c65846639982b27cda22eb363fd/README.md)

> | ripper            | ~24s       | ~7,000,000       | ~175,000         |
>
> — [github.com/lib-ruby-parser/lib-ruby-parser/blob/2682333b34f30c65846…](https://github.com/lib-ruby-parser/lib-ruby-parser/blob/2682333b34f30c65846639982b27cda22eb363fd/README.md)

> | whitequark/parser | ~245s      | ~700,000         | ~17,000          |
>
> — [github.com/lib-ruby-parser/lib-ruby-parser/blob/2682333b34f30c65846…](https://github.com/lib-ruby-parser/lib-ruby-parser/blob/2682333b34f30c65846639982b27cda22eb363fd/README.md)

> Then, run a script that compares `Ripper` and `lib-ruby-parser` (attached results are from Mar 2024):
>
> — [github.com/lib-ruby-parser/lib-ruby-parser/blob/2682333b34f30c65846…](https://github.com/lib-ruby-parser/lib-ruby-parser/blob/2682333b34f30c65846639982b27cda22eb363fd/README.md)

> Time taken: 4.4287733330 (total files: 17895)
>
> — [github.com/lib-ruby-parser/lib-ruby-parser/blob/2682333b34f30c65846…](https://github.com/lib-ruby-parser/lib-ruby-parser/blob/2682333b34f30c65846639982b27cda22eb363fd/README.md)

> Time taken: 24.790103999897838 (total files: 17894)
>
> — [github.com/lib-ruby-parser/lib-ruby-parser/blob/2682333b34f30c65846…](https://github.com/lib-ruby-parser/lib-ruby-parser/blob/2682333b34f30c65846639982b27cda22eb363fd/README.md)

> GC.disable
>
> — [github.com/lib-ruby-parser/lib-ruby-parser/blob/2682333b34f30c65846…](https://github.com/lib-ruby-parser/lib-ruby-parser/blob/2682333b34f30c65846639982b27cda22eb363fd/scripts/bench.rb)

> ./target/release/parse --print=N --drop-tokens --run-timer --glob "gems/repos/**/*.rb"
>
> — [github.com/lib-ruby-parser/lib-ruby-parser/blob/2682333b34f30c65846…](https://github.com/lib-ruby-parser/lib-ruby-parser/blob/2682333b34f30c65846639982b27cda22eb363fd/scripts/bench.sh)

</details>
