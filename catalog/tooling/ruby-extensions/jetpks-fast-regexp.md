# fast_regexp (Ruby bindings to the regex crate)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Ruby gems](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (regex crate; Ruby extension through magnus/rb-sys)` · `MIT` · 🟢 active

> Ruby bindings to Rust's regex: 7-9x faster match? and gsub than Onigmo on log-sized input, but compiling a pattern is about 230x slower.

| | |
|---|---|
| **Beats** | Ruby's built-in ::Regexp (Onigmo) on ruby 4.0.9 |
| **Claimed result** | match? on a line hit 9.3x stdlib (6,844,290 vs 739,347 i/s) and on a 200 KB miss 7.9x (250,465 vs 31,690); gsub with a template on 200 KB 7.0x (1,740 vs 249); scan 2.2–4.9x; Set#match? over four patterns 2.1x a Regexp.union. Slower: compiling 3,903 vs 893,931 per second; MatchData accessors 0.6–1x |
| **Workload** | benchmark/operations.rb: every public operation against its ::Regexp equivalent on a 100-byte log line, a 2 KB page and a 200 KB log, with benchmark-ips (2 s windows after 1 s warmup) and exact allocation counts |
| **Metric** | iterations per second and objects allocated per call |
| **Hardware** | Apple M4 Max (16 cores) |
| **OS** | macOS 26.7.1 |
| **Toolchain** | ruby 4.0.9 +PRISM; fast_regexp 0.9.0 with rust/regex 1.12.3 |
| **Measured** | 2026-11-05 |
| **Last commit** | 2026-11-05 |
| **Platforms** | Precompiled for arm64-darwin and x86_64-linux; source build elsewhere |
| **Install** | gem install fast_regexp |
| **Links** | [repository](https://github.com/jetpks/fast_regexp) · [documentation](https://rubygems.org/gems/fast_regexp) · [benchmark](https://github.com/jetpks/fast_regexp/blob/06f6e53ba6164c2ce63a33973748ae772a11c037/docs/explainers/benchmarks.md) |

## Verdict

Searching holds up: match? is 9.3x stdlib on a line hit and 7.9x on a 200 KB miss, gsub with a template 7.0x on 200 KB and scan 2.2-4.9x. The project is upfront about the losses: compiling a pattern runs at 3,903 per second against Onigmo's 893,931 (about 256 us vs 1 us), and MatchData accessors run at 0.6-1x stdlib.

**Why tier A:** First-party, but the benchmark script is in the repository, the machine, OS, exact Ruby revision and regex crate version are stated, and the run-to-run variance of a repeat run is reported.

## Use it when

- Hot loops that test or rewrite many strings against a few precompiled patterns, such as log processing
- Matching sets of patterns at once (Fast::Regexp::Set)

## Skip it when

- Patterns compiled per call: compilation costs about 256 us against Onigmo's 1 us
- You need backreferences or lookaround, which the regex crate does not support (the gem falls back)
- Code that mostly reads MatchData fields

## How it is fast

The regex crate's automata search in linear time without backtracking and match? or =~ allocate nothing; gsub builds the result in one String instead of one per match.

## What it costs

- Slow compilation; keep compiled patterns in constants
- Different syntax support from Onigmo

## Problems with the evidence

- First-party, single run (a repeat moved rows within 5%)

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> Taken 2026-11-05 on an Apple M4 Max (16 cores, macOS 26.7.1), `ruby 4.0.9 (2026-10-23 revision 3e93b23afc) +PRISM [arm64-darwin25]`, fast_regexp 0.9.0 with rust/regex 1.12.3.
>
> — [github.com/jetpks/fast_regexp/blob/06f6e53ba6164c2ce63a33973748ae77…](https://github.com/jetpks/fast_regexp/blob/06f6e53ba6164c2ce63a33973748ae772a11c037/docs/explainers/benchmarks.md)

> `match?` runs 9.3x stdlib on a line hit (6,844,290 vs 739,347) and 7.9x on a 200 KB miss (250,465 vs 31,690); `scan` 2.2–4.9x; `gsub` with a template 7.0x on 200 KB (1,740 vs 249), in one object where stdlib builds one String per match (4,001 objects vs 1). `Set#match?` over four patterns is 2.1x a `Regexp.union` (15,396,117 vs 7,261,583).
>
> — [github.com/jetpks/fast_regexp/blob/06f6e53ba6164c2ce63a33973748ae77…](https://github.com/jetpks/fast_regexp/blob/06f6e53ba6164c2ce63a33973748ae772a11c037/docs/explainers/benchmarks.md)

> | new, (\w+)=(\d+) | 3,903 | 893,931 | 6 | 3 |
>
> — [github.com/jetpks/fast_regexp/blob/06f6e53ba6164c2ce63a33973748ae77…](https://github.com/jetpks/fast_regexp/blob/06f6e53ba6164c2ce63a33973748ae772a11c037/docs/explainers/benchmarks.md)

> **Reading a match costs the same objects as stdlib, at 0.6–1x its speed.**
>
> — [github.com/jetpks/fast_regexp/blob/06f6e53ba6164c2ce63a33973748ae77…](https://github.com/jetpks/fast_regexp/blob/06f6e53ba6164c2ce63a33973748ae772a11c037/docs/explainers/benchmarks.md)

</details>
