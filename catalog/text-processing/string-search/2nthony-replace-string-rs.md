# replace-string-rs (Rust str::replace exposed to Node.js, against String.prototype.replace/replaceAll)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [String and byte search](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> A one-function Node binding of Rust's str::replace that is 4x slower than String.replace on short strings and 1.2x to 1.6x faster on long ones.

| | |
|---|---|
| **Beats** | V8's String.prototype.replace with a global RegExp and String.prototype.replaceAll |
| **Claimed result** | ops/s, binding vs replace(/word/g) vs replaceAll: 1 word 3 704 023 vs 14 836 889 vs 12 363 590; 10 words 1 620 937 vs 2 714 526 vs 2 598 590; 100 words 354 206 vs 303 954 vs 303 908; 1000 words 44 418 vs 30 664 vs 30 590; 10000 words 4 734 vs 2 926 vs 2 921. That is 0.25x and 0.6x on short strings and 1.17x, 1.45x and 1.62x from 100 words up (derived from page data) |
| **Workload** | Replacing every 'word' with 'world' in 'hello word!' repeated 1 to 10,000 times |
| **Metric** | operations per second (benny) |
| **Toolchain** | napi-rs 2 (@napi-rs/cli ^2.10.1), benny ^3.7.1; Node.js version not stated |
| **Measured** | 2022-07-28 |
| **Last commit** | 2022-07-28 |
| **Platforms** | Node.js addon (napi-rs) for Windows, macOS, Linux (gnu and musl), FreeBSD and Android |
| **Install** | npm install replace-string-rs |
| **Links** | [repository](https://github.com/2nthony/replace-string-rs) · [documentation](https://www.npmjs.com/package/replace-string-rs) · [benchmark](https://github.com/2nthony/replace-string-rs/blob/e23724b47f586f6d3097b2e10466f1a234b2715d/README.md) |

## Verdict

The README's own table has the binding 4x slower than replace(/word/g) on a one-word string and 1.7x slower at 10 words; it only pulls ahead from 100 repetitions, by 1.17x at 100, 1.45x at 1,000 and 1.62x at 10,000. The README states the 100-word threshold honestly, so the claim holds only in that narrow form, on one synthetic pattern.

**Why tier C:** First-party benny run with the script in the repository; no hardware, OS or Node.js version.

## Use it when

- You replace a literal substring in very long strings (thousands of matches) in a hot path

## Skip it when

- Your strings are short or the replacements few: V8's built-in replace was up to 4x faster
- You need regular expressions or replacement callbacks; the binding takes literal strings only

## How it is fast

Rust's str::replace scans with a substring searcher and builds the output in one growing buffer. The cost is the Node-API round trip, which copies the input and the result between V8 strings and UTF-8, so short strings lose to V8's built-in replace and only long inputs amortise it.

## What it costs

- A native addon for an operation every JavaScript engine has built in

## Problems with the evidence

- Version 0.0.1 marked WIP, never updated after release
- One synthetic pattern and no machine or Node.js version

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> Faster than `String.prototype.{replace,replaceAll}` if over 100 words, see the [Benchmark](#benchmark) for details.
>
> — [github.com/2nthony/replace-string-rs/blob/e23724b47f586f6d3097b2e10…](https://github.com/2nthony/replace-string-rs/blob/e23724b47f586f6d3097b2e10466f1a234b2715d/README.md)

> Running "Replace 1 words" suite... Progress: 100%    Native replace string:     3 704 023 ops/s, ±0.17%    | slowest, 75.04% slower    JavaScript replace via RegExp:     14 836 889 ops/s, ±0.15%   | fastest    JavaScript replaceAll:     12 363 590 ops/s, ±0.09%   | 16.67% slower
>
> — [github.com/2nthony/replace-string-rs/blob/e23724b47f586f6d3097b2e10…](https://github.com/2nthony/replace-string-rs/blob/e23724b47f586f6d3097b2e10466f1a234b2715d/README.md)

> Running "Replace 10 words" suite... Progress: 100%    Native replace string:     1 620 937 ops/s, ±0.10%   | slowest, 40.29% slower    JavaScript replace via RegExp:     2 714 526 ops/s, ±0.05%   | fastest    JavaScript replaceAll:     2 598 590 ops/s, ±0.24%   | 4.27% slower
>
> — [github.com/2nthony/replace-string-rs/blob/e23724b47f586f6d3097b2e10…](https://github.com/2nthony/replace-string-rs/blob/e23724b47f586f6d3097b2e10466f1a234b2715d/README.md)

> Running "Replace 100 words" suite... Progress: 100%    Native replace string:     354 206 ops/s, ±0.44%   | fastest    JavaScript replace via RegExp:     303 954 ops/s, ±0.35%   | 14.19% slower    JavaScript replaceAll:     303 908 ops/s, ±0.05%   | slowest, 14.2% slower
>
> — [github.com/2nthony/replace-string-rs/blob/e23724b47f586f6d3097b2e10…](https://github.com/2nthony/replace-string-rs/blob/e23724b47f586f6d3097b2e10466f1a234b2715d/README.md)

> Running "Replace 1000 words" suite... Progress: 100%    Native replace string:     44 418 ops/s, ±0.09%   | fastest    JavaScript replace via RegExp:     30 664 ops/s, ±0.76%   | 30.96% slower    JavaScript replaceAll:     30 590 ops/s, ±0.06%   | slowest, 31.13% slower
>
> — [github.com/2nthony/replace-string-rs/blob/e23724b47f586f6d3097b2e10…](https://github.com/2nthony/replace-string-rs/blob/e23724b47f586f6d3097b2e10466f1a234b2715d/README.md)

> Running "Replace 10000 words" suite... Progress: 100%    Native replace string:     4 734 ops/s, ±0.05%   | fastest    JavaScript replace via RegExp:     2 926 ops/s, ±0.37%   | 38.19% slower    JavaScript replaceAll:     2 921 ops/s, ±0.12%   | slowest, 38.3% slower
>
> — [github.com/2nthony/replace-string-rs/blob/e23724b47f586f6d3097b2e10…](https://github.com/2nthony/replace-string-rs/blob/e23724b47f586f6d3097b2e10466f1a234b2715d/README.md)

> const str = "hello word!".repeat(count);
>
> — [github.com/2nthony/replace-string-rs/blob/e23724b47f586f6d3097b2e10…](https://github.com/2nthony/replace-string-rs/blob/e23724b47f586f6d3097b2e10466f1a234b2715d/benchmark/bench.ts)

> input.replace(&substr, &new_substr)
>
> — [github.com/2nthony/replace-string-rs/blob/e23724b47f586f6d3097b2e10…](https://github.com/2nthony/replace-string-rs/blob/e23724b47f586f6d3097b2e10466f1a234b2715d/src/lib.rs)

</details>
