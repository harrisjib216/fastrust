# @stll/regex-set (regex-automata multi-pattern matching for Node.js and Bun, against JS RegExp)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Regular expressions](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Rust regex-automata bindings that match many regexes in one pass, 2x to 6x faster than JavaScript RegExps on multi-pattern and backtracking-prone scans and slower on simple single patterns.

| | |
|---|---|
| **Beats** | JavaScript's built-in RegExp with the g flag, one RegExp per pattern (JavaScriptCore under Bun) |
| **Claimed result** | Bun 1.3.10 on macOS 26.4.1 (Darwin arm64), against JS RegExp: mariomka 3 patterns over 6.2 MB 19.08 ms vs 102.67 ms (5.4x); Twain suffix [a-zA-Z]+ing 15.79 ms vs 91.93 ms (5.8x); Bible 5 patterns 12.20 ms vs 57.52 ms (4.7x); but Twain literal 9.47 ms vs 1.21 ms (0.13x) and char class [a-z]shing 10.38 ms vs 8.01 ms (0.77x) |
| **Workload** | Counting matches of one to five patterns over the mariomka regex-benchmark input, Mark Twain (16 MB) and the Bible (4 MB) |
| **Metric** | time per scan |
| **Hardware** | Apple Silicon Mac (Darwin arm64; model not stated) |
| **OS** | macOS 26.4.1 |
| **Toolchain** | Bun 1.3.10; @stll/regex-set 1.x on napi-rs |
| **Measured** | 2026-04-16 |
| **Last commit** | 2026-11-19 |
| **Platforms** | Node.js and Bun native addon for macOS (x64, arm64) and Linux glibc (x64, arm64); @stll/regex-set-wasm for browsers |
| **Install** | npm install @stll/regex-set |
| **Links** | [repository](https://github.com/stella/regex-set) · [documentation](https://www.npmjs.com/package/@stll/regex-set) · [benchmark](https://github.com/stella/regex-set/blob/d9cceb542d6e804e38ac346e310707b06f1e45c8/README.md) |

## Verdict

Scanning for several patterns in one pass was 2.3x to 5.8x faster than running JavaScript RegExps, but on a single literal the binding took 9.47 ms where RegExp took 1.21 ms (0.13x), and a simple character class was also slower (0.77x).

**Why tier C:** First-party run from a checked-in harness on public corpora, with Bun and macOS versions stated but no CPU model, and Bun rather than Node.js.

## Use it when

- You run several regexes over the same large text and need to know which matched
- Your patterns backtrack heavily in RegExp, or you need guaranteed linear time on untrusted input

## Skip it when

- You have one literal or simple pattern: a JavaScript RegExp was faster
- You need full JavaScript regex syntax (lookaround is only partly supported through a fancy-regex fallback)

## How it is fast

All patterns compile into one regex-automata DFA that reports which pattern matched, so the haystack is scanned once instead of once per pattern, and there is no backtracking on patterns like [a-zA-Z]+ing that make RegExp retry at every position. On a plain literal, the engine's own literal search has nothing to gain over the JavaScript engine's, and the fixed cost of passing a 16 MB string across Node-API appears to dominate (an inference: the binding takes 9 to 16 ms on every Twain row whatever the pattern).

## What it costs

- A native addon per platform; Linux musl and Windows have no prebuilt binary
- Patterns with lookaround fall back to fancy-regex, about 5x slower in the README's microbenchmark

## Problems with the evidence

- The JavaScript baseline runs one RegExp per pattern rather than a single alternation, which favors the set on multi-pattern rows
- Measured on Bun (JavaScriptCore), not Node.js (V8)
- No CPU model

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> [NAPI-RS](https://napi.rs/) bindings to Rust's [regex-automata](https://github.com/rust-lang/regex/tree/main/regex-automata) crate for Node.js and Bun.
>
> — [github.com/stella/regex-set/blob/d9cceb542d6e804e38ac346e310707b06f…](https://github.com/stella/regex-set/blob/d9cceb542d6e804e38ac346e310707b06f1e45c8/README.md)

> Multi-pattern regex matching in a single pass. Backtracking-free on the main DFA path, with a targeted fallback for some lookaround cases.
>
> — [github.com/stella/regex-set/blob/d9cceb542d6e804e38ac346e310707b06f…](https://github.com/stella/regex-set/blob/d9cceb542d6e804e38ac346e310707b06f1e45c8/README.md)

> - runtime: Bun `1.3.10` - platform: macOS `26.4.1` (`Darwin arm64`)
>
> — [github.com/stella/regex-set/blob/d9cceb542d6e804e38ac346e310707b06f…](https://github.com/stella/regex-set/blob/d9cceb542d6e804e38ac346e310707b06f1e45c8/README.md)

> | mariomka, 3 patterns, 6.2 MB                                     |          19.08 ms |   102.67 ms | `5.4x` faster | | Twain literal `Twain`, 16.0 MB                                   |           9.47 ms |     1.21 ms |       `0.13x` | | Twain char class `[a-z]shing`, 16.0 MB                           |          10.38 ms |     8.01 ms |       `0.77x` |
>
> — [github.com/stella/regex-set/blob/d9cceb542d6e804e38ac346e310707b06f…](https://github.com/stella/regex-set/blob/d9cceb542d6e804e38ac346e310707b06f1e45c8/README.md)

> | Twain suffix `[a-zA-Z]+ing`, 16.0 MB                             |          15.79 ms |    91.93 ms | `5.8x` faster | | Bible, 5 patterns, 4.0 MB                                        |          12.20 ms |    57.52 ms | `4.7x` faster |
>
> — [github.com/stella/regex-set/blob/d9cceb542d6e804e38ac346e310707b06f…](https://github.com/stella/regex-set/blob/d9cceb542d6e804e38ac346e310707b06f1e45c8/README.md)

> | baseline DFA, no lookaround       | 0.168 ms | | verifier present, no fallback     | 0.134 ms | | verifier + `fancy-regex` fallback | 0.829 ms |
>
> — [github.com/stella/regex-set/blob/d9cceb542d6e804e38ac346e310707b06f…](https://github.com/stella/regex-set/blob/d9cceb542d6e804e38ac346e310707b06f1e45c8/README.md)

> mariomkaPatterns.map((p) => new RegExp(p, "g")),
>
> — [github.com/stella/regex-set/blob/d9cceb542d6e804e38ac346e310707b06f…](https://github.com/stella/regex-set/blob/d9cceb542d6e804e38ac346e310707b06f1e45c8/__bench__/speed.ts)

</details>
