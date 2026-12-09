# rure-go (Go bindings to Rust's regex)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Regular expressions](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Go and C (cgo) over Rust's regex-capi` · `Unlicense OR MIT` · 🟡 stale

> cgo bindings that let Go programs use Rust's regex engine; 1.4x to 411x faster than Go's regexp on large haystacks in 2016, but slower on tiny inputs because of cgo call overhead.

| | |
|---|---|
| **Beats** | Go's standard library regexp package (as of April 2016, Go 1.6 era) |
| **Claimed result** | Rust regex's suite ported to Go, FindAll on one 0.5MB haystack, MB/s Go vs rure: Sherlock 3805.25 vs 7861.29 (2.07x); SherlockNoCase 9.76 vs 509.87 (52.24x); HolmesCowordWatson 2.15 vs 883.32 (410.85x); NoMatchUncommon 15335.81 vs 21447.14 (1.40x); RepeatedClassNegation 4.68 vs 1.09 (0.23x). Go's own regexp suite, ns/op Go vs rure: Literal 140 vs 229; MatchEasy1_32 86.0 vs 229; MatchEasy0_1K 648 vs 222; MatchHard_1M 99616880 vs 229 |
| **Workload** | Two suites run with go test -bench and compared with benchcmp: Go's regexp benchmarks (literal, anchored, one-pass and Easy/Medium/Hard patterns over haystacks of 32 bytes to 32 MB), and Rust regex's 'sherlock' benchmarks ported to Go, which iterate matches in C to avoid per-match cgo calls. |
| **Metric** | throughput |
| **Toolchain** | go test -cpu 1; Rust regex built with cargo build --release from regex-capi; versions not stated (2016) |
| **Measured** | 2016-04 |
| **Last commit** | 2023-12-11 |
| **Platforms** | Anywhere cgo and Rust's regex-capi build; you link the C library yourself |
| **Install** | cargo build --release --manifest-path regex/regex-capi/Cargo.toml, set CGO_LDFLAGS to its target/release, then go get github.com/BurntSushi/rure-go |
| **Links** | [repository](https://github.com/BurntSushi/rure-go) · [documentation](https://pkg.go.dev/github.com/BurntSushi/rure-go) · [benchmark](https://github.com/BurntSushi/rure-go/blob/8a0f52724b9120f12ee9529a398e65988bf56527/README.md) |

## Verdict

On Rust's own regex benchmarks over a 0.5 MB haystack, calling Rust's regex from Go is 1.4x to 411x faster than Go's regexp on all but one pattern, largely because Rust has a lazy DFA and Go's regexp does not. But cgo call overhead of about 220 ns makes it slower on small inputs (Go's MatchEasy1_32 is 86 ns vs 229 ns), RepeatedClassNegation is 4x slower, the author warns that Go's own suite is distorted by Rust's literal optimizations, and every number dates from 2016.

**Why tier C:** First-party; the benchmark packages are in the repository and the README shows benchcmp output, but no machine, Go or Rust versions are given.

## Use it when

- Go services that search large texts (logs, documents) with case-insensitive or alternation-heavy regexes
- You already accept cgo and can ship the regex-capi library

## Skip it when

- Matching many short strings: each cgo call costs around 220 ns, which loses to Go's regexp on 32-byte inputs
- You need a pure-Go build, cross-compilation without a C toolchain, or Go's exact regexp semantics
- Haystacks larger than Go's int can index: offsets are converted unchecked

## How it is fast

Rust's regex (like RE2) runs a lazy DFA, expands alternations and classes into literal prefixes for memchr, Boyer-Moore or Aho-Corasick prefilters, unrolls the DFA inner loop, and runs end-anchored regexes in reverse from the end of the haystack, where Go's regexp falls back to NFA simulation or backtracking. FindAll loops in C so only one cgo call is paid per search batch.

## What it costs

- cgo: slower calls, harder builds and cross-compilation, and a C library to distribute
- Unchecked size_t to int offset conversion

## Problems with the evidence

- All numbers are from April 2016; Go's regexp and Rust's regex have both changed since and none of it has been rerun
- The author says Go's own suite is dramatically distorted: Hard1 never runs the regex engine and the anchored Easy/Medium/Hard cases run in constant time in reverse
- No machine or version information

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-08</summary>

> Rust's regex engine hits a performance ceiling because of cgo function call    overhead. As a result, Go is faster on some benchmarks.
>
> — [github.com/BurntSushi/rure-go/blob/8a0f52724b9120f12ee9529a398e6598…](https://github.com/BurntSushi/rure-go/blob/8a0f52724b9120f12ee9529a398e65988bf56527/README.md)

> Several of the benchmarks are dramatically distorted because of    optimizations in Rust's regex engine.
>
> — [github.com/BurntSushi/rure-go/blob/8a0f52724b9120f12ee9529a398e6598…](https://github.com/BurntSushi/rure-go/blob/8a0f52724b9120f12ee9529a398e65988bf56527/README.md)

> BenchmarkLiteral                          140             229           +63.57%
>
> — [github.com/BurntSushi/rure-go/blob/8a0f52724b9120f12ee9529a398e6598…](https://github.com/BurntSushi/rure-go/blob/8a0f52724b9120f12ee9529a398e65988bf56527/README.md)

> BenchmarkMatchEasy0_1K                    648             222           -65.74%
>
> — [github.com/BurntSushi/rure-go/blob/8a0f52724b9120f12ee9529a398e6598…](https://github.com/BurntSushi/rure-go/blob/8a0f52724b9120f12ee9529a398e65988bf56527/README.md)

> BenchmarkMatchEasy1_32                    86.0            229           +166.28%
>
> — [github.com/BurntSushi/rure-go/blob/8a0f52724b9120f12ee9529a398e6598…](https://github.com/BurntSushi/rure-go/blob/8a0f52724b9120f12ee9529a398e65988bf56527/README.md)

> BenchmarkMatchHard_1M                     99616880        229           -100.00%
>
> — [github.com/BurntSushi/rure-go/blob/8a0f52724b9120f12ee9529a398e6598…](https://github.com/BurntSushi/rure-go/blob/8a0f52724b9120f12ee9529a398e65988bf56527/README.md)

> In particular, they use `FindAll()` on a single `0.5MB` haystack, which iterates over successive matches in C to avoid cgo function call overhead.
>
> — [github.com/BurntSushi/rure-go/blob/8a0f52724b9120f12ee9529a398e6598…](https://github.com/BurntSushi/rure-go/blob/8a0f52724b9120f12ee9529a398e65988bf56527/README.md)

> BenchmarkSherlock                       3805.25      7861.29      2.07x
>
> — [github.com/BurntSushi/rure-go/blob/8a0f52724b9120f12ee9529a398e6598…](https://github.com/BurntSushi/rure-go/blob/8a0f52724b9120f12ee9529a398e65988bf56527/README.md)

> BenchmarkSherlockNoCase                 9.76         509.87       52.24x
>
> — [github.com/BurntSushi/rure-go/blob/8a0f52724b9120f12ee9529a398e6598…](https://github.com/BurntSushi/rure-go/blob/8a0f52724b9120f12ee9529a398e65988bf56527/README.md)

> BenchmarkNoMatchUncommon                15335.81     21447.14     1.40x
>
> — [github.com/BurntSushi/rure-go/blob/8a0f52724b9120f12ee9529a398e6598…](https://github.com/BurntSushi/rure-go/blob/8a0f52724b9120f12ee9529a398e65988bf56527/README.md)

> BenchmarkHolmesCowordWatson             2.15         883.32       410.85x
>
> — [github.com/BurntSushi/rure-go/blob/8a0f52724b9120f12ee9529a398e6598…](https://github.com/BurntSushi/rure-go/blob/8a0f52724b9120f12ee9529a398e65988bf56527/README.md)

> BenchmarkRepeatedClassNegation          4.68         1.09         0.23x
>
> — [github.com/BurntSushi/rure-go/blob/8a0f52724b9120f12ee9529a398e6598…](https://github.com/BurntSushi/rure-go/blob/8a0f52724b9120f12ee9529a398e65988bf56527/README.md)

> The principal reason for the performance difference is that Rust's regex engine (like RE2) has a lazy DFA.
>
> — [github.com/BurntSushi/rure-go/blob/8a0f52724b9120f12ee9529a398e6598…](https://github.com/BurntSushi/rure-go/blob/8a0f52724b9120f12ee9529a398e65988bf56527/README.md)

> $ go test github.com/BurntSushi/rure-go/bench/rust -cpu 1 -run / -bench .
>
> — [github.com/BurntSushi/rure-go/blob/8a0f52724b9120f12ee9529a398e6598…](https://github.com/BurntSushi/rure-go/blob/8a0f52724b9120f12ee9529a398e65988bf56527/README.md)

</details>
