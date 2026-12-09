# rapid-diff (jsdiff's line diff ported to Rust, native addon and WebAssembly, against jsdiff)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Diffing](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (napi-rs native addon and wasm-bindgen WebAssembly)` · `MIT` · 🟢 active

> Rust port of jsdiff's line diff and patch functions with identical output; 3-10x faster natively in Node, but its WebAssembly build is only 1.4-2x faster than jsdiff 10.

| | |
|---|---|
| **Beats** | jsdiff (the diff package) 9, and its unreleased 10.0 from the master branch |
| **Claimed result** | Node 24, Apple M1 Max, native build, jsdiff 9 / jsdiff 10 (unreleased) / rapid-diff: 360 KB file with ~2% of lines changed diffLines 17 / 6.5 / 1.6 ms (10× / 4.0×); 20 KB source file 0.94 / 0.35 / 0.09 ms (10× / 3.7×); 1,000 small diffs 14 / 9.2 / 5.3 ms (2.6× / 1.7×); completely different 2,000-line files 425 / 118 / 0.06 ms. WebAssembly against jsdiff 10: 1.4–2× on real files, 0.9–1.0× on many small diffs |
| **Workload** | diffLines and createTwoFilesPatch on a 360 KB file with small edits, a 20 KB source file, 1,000 2 KB diffs and two unrelated 2,000-line files, through the public API including string transfer |
| **Metric** | time per call (median of 5; lower is better) |
| **Hardware** | Apple M1 Max |
| **Toolchain** | Node 24; jsdiff 9 and jsdiff master (10.0, Nov 2026); napi-rs and wasm-bindgen builds |
| **Measured** | 2026-11 |
| **Last commit** | 2026-12-05 |
| **Platforms** | Native addon for Node and Bun; WebAssembly (20 KB gzipped) for browsers, Deno and edge runtimes |
| **Install** | npm install rapid-diff |
| **Links** | [repository](https://github.com/imnitish-dev/rapid-diff) · [documentation](https://www.npmjs.com/package/rapid-diff) · [benchmark](https://github.com/imnitish-dev/rapid-diff/blob/127ead4a80472fcbf33c161e2c57498b1c688bc0/README.md) |

## Verdict

The headline 3-10x over jsdiff (1.6-10x vs jsdiff 9, 1.3-4.0x vs jsdiff 10) is the native Node addon. The WebAssembly build that browsers, Deno and edge runtimes get is described only as 1.4-2x faster than jsdiff 10 on real files and 0.9-1.0x on many small diffs, with no table, and the 'huge' rows come from an algorithmic shortcut jsdiff has under review.

**Why tier C:** First-party; the bench script is in the repository and the machine (Apple M1 Max) and Node version are given, but the WebAssembly results are summarised in one sentence and median of 5 runs only.

## Use it when

- You diff large files or generate unified patches in Node or Bun with jsdiff's line functions

## Skip it when

- You diff many small texts in the browser: the WebAssembly build is about level with jsdiff 10
- You need character or word diffs, applying patches or custom comparators, which are not implemented

## How it is fast

Strings are read in JavaScript's own UTF-16 form without re-encoding, lines are interned and compared as integers, lines that exist on only one side are set aside before the Myers search, and text is not copied back to JavaScript. In WebAssembly the copy of the text into Wasm memory eats much of the gain on small inputs.

## What it costs

- Only line diffs and patch creation
- Native binaries per platform, or a WebAssembly fallback that is slower

## Problems with the evidence

- The published table is the native addon; the WebAssembly build has only a one-line summary
- jsdiff 10 (unreleased) narrows the gap to 1.3-4.0x natively
- The 'completely different files' rows come from skipping lines that exist on one side only, which jsdiff has in review (PR #744)

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> Public API on both sides (including moving strings between JS and Rust and building change objects), median of 5. Node 24, Apple M1 Max, native build.
>
> — [github.com/imnitish-dev/rapid-diff/blob/127ead4a80472fcbf33c161e2c5…](https://github.com/imnitish-dev/rapid-diff/blob/127ead4a80472fcbf33c161e2c57498b1c688bc0/README.md)

> | Large file, small edit (360 KB, ~2% of lines) | `diffLines` | 17 ms | 6.5 ms | **1.6 ms** | **10×** | **4.0×** |
>
> — [github.com/imnitish-dev/rapid-diff/blob/127ead4a80472fcbf33c161e2c5…](https://github.com/imnitish-dev/rapid-diff/blob/127ead4a80472fcbf33c161e2c57498b1c688bc0/README.md)

> | Typical source file (20 KB, a few edits) | `diffLines` | 0.94 ms | 0.35 ms | **0.09 ms** | **10×** | **3.7×** |
>
> — [github.com/imnitish-dev/rapid-diff/blob/127ead4a80472fcbf33c161e2c5…](https://github.com/imnitish-dev/rapid-diff/blob/127ead4a80472fcbf33c161e2c57498b1c688bc0/README.md)

> | 1,000 small diffs (2 KB each) | `diffLines` | 14 ms | 9.2 ms | **5.3 ms** | **2.6×** | **1.7×** |
>
> — [github.com/imnitish-dev/rapid-diff/blob/127ead4a80472fcbf33c161e2c5…](https://github.com/imnitish-dev/rapid-diff/blob/127ead4a80472fcbf33c161e2c57498b1c688bc0/README.md)

> | Completely different files (2,000 lines each) | `diffLines` | 425 ms | 118 ms | **0.06 ms** | huge | huge |
>
> — [github.com/imnitish-dev/rapid-diff/blob/127ead4a80472fcbf33c161e2c5…](https://github.com/imnitish-dev/rapid-diff/blob/127ead4a80472fcbf33c161e2c57498b1c688bc0/README.md)

> **WebAssembly** (browsers, Deno, edge) is slower than native: against jsdiff 10 it's 1.4–2× faster on real files and about the same (0.9–1.0×) on many small diffs.
>
> — [github.com/imnitish-dev/rapid-diff/blob/127ead4a80472fcbf33c161e2c5…](https://github.com/imnitish-dev/rapid-diff/blob/127ead4a80472fcbf33c161e2c57498b1c688bc0/README.md)

> jsdiff has the same idea in review ([PR #744](https://github.com/kpdecker/jsdiff/pull/744)) and will close most of that gap if it ships.
>
> — [github.com/imnitish-dev/rapid-diff/blob/127ead4a80472fcbf33c161e2c5…](https://github.com/imnitish-dev/rapid-diff/blob/127ead4a80472fcbf33c161e2c57498b1c688bc0/README.md)

> jsdiff's unreleased 10.0 (its `master` branch, Nov 2026) is much faster than 9.0, so both are shown:
>
> — [github.com/imnitish-dev/rapid-diff/blob/127ead4a80472fcbf33c161e2c5…](https://github.com/imnitish-dev/rapid-diff/blob/127ead4a80472fcbf33c161e2c57498b1c688bc0/README.md)

</details>
