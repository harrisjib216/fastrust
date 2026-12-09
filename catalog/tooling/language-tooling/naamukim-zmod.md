# zmod (jscodeshift-compatible codemod toolkit on oxc, against jscodeshift)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust core (oxc, napi-rs) with a TypeScript API` · `MIT` · 🟡 stale

> jscodeshift-compatible codemod API on a Rust oxc core: about 8x faster per operation than jscodeshift in its own microbenchmarks.

| | |
|---|---|
| **Beats** | jscodeshift with its babel-based tsx parser |
| **Claimed result** | Per-operation means, zmod vs jscodeshift: parse + toSource (large) 2.57 vs 17.46 ms (6.8x); find + replaceWith (medium) 0.11 vs 1.11 ms (10.2x); complex transform (large) 2.64 vs 30.34 ms (11.5x); findJSXElements 4.9x; avgSpeedup 7.9 across 9 scenarios (README: ~8x) |
| **Workload** | jscodeshift-style operations (parse and print, find, filter, replaceWith, remove, findJSXElements, a multi-step transform) on small, medium and large inline TSX React components |
| **Metric** | mean time per operation (vitest bench) |
| **Last commit** | 2026-05-16 |
| **Platforms** | Node.js prebuilt binaries for Linux x86_64 (glibc), macOS (x86_64 and arm64) and Windows x86_64 |
| **Install** | npm install zmod |
| **Links** | [repository](https://github.com/NaamuKim/zmod) · [documentation](https://naamukim.github.io/zmod) · [benchmark](https://github.com/NaamuKim/zmod/blob/2cd0c4b002e2165ae84f0b2813c6487e916e8737/bench-result.json) |

## Verdict

The repository's comparison harness runs the same nine jscodeshift-API operations through both libraries and records an average 7.9x speedup, from 4.9x (findJSXElements) to 11.5x (a complex transform on a large file, 2.64 ms vs 30.34 ms). These are per-file microbenchmarks on three inline React sources, with no hardware stated, and the speed partly comes from patching source spans instead of reprinting the AST, which is also a behavioural difference from jscodeshift's recast output.

**Why tier C:** First-party; the vitest benchmark file and its JSON results are in the repository, but the machine, Node version and run count are not given and the inputs are three small hand-written components.

## Use it when

- Running jscodeshift-style codemods over large JavaScript or TypeScript codebases
- Migrating existing jscodeshift transforms, which its migrate tool rewrites to zmod imports

## Skip it when

- Your transforms rely on recast's reprinting behaviour or on jscodeshift APIs zmod has not covered
- Platforms without a prebuilt binary, such as Linux arm64

## How it is fast

Parsing and traversal run in Rust on oxc rather than babel in JavaScript, and edits are applied as span patches to the original text instead of reprinting the whole AST through recast.

## What it costs

- Span patching keeps untouched code byte-identical but formats new nodes differently from recast

## Problems with the evidence

- Microbenchmarks on three inline components; no whole-repository run against jscodeshift is published
- No hardware or Node version stated

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Average **~8x faster** than jscodeshift across 9 scenarios (Rust-powered oxc parsing, no AST re-printing).
>
> — [github.com/NaamuKim/zmod/blob/2cd0c4b002e2165ae84f0b2813c6487e916e8…](https://github.com/NaamuKim/zmod/blob/2cd0c4b002e2165ae84f0b2813c6487e916e8737/README.md)

> | parse + toSource   | ~8–11x  | | find + replaceWith | ~8x     | | complex transform  | ~6x     |
>
> — [github.com/NaamuKim/zmod/blob/2cd0c4b002e2165ae84f0b2813c6487e916e8…](https://github.com/NaamuKim/zmod/blob/2cd0c4b002e2165ae84f0b2813c6487e916e8737/README.md)

> "scenario": "parse + toSource (large)",       "zmod_ms": 2.57,       "jscodeshift_ms": 17.46,       "speedup": 6.8
>
> — [github.com/NaamuKim/zmod/blob/2cd0c4b002e2165ae84f0b2813c6487e916e8…](https://github.com/NaamuKim/zmod/blob/2cd0c4b002e2165ae84f0b2813c6487e916e8737/bench-result.json)

> "scenario": "find + replaceWith (medium)",       "zmod_ms": 0.11,       "jscodeshift_ms": 1.11,       "speedup": 10.2
>
> — [github.com/NaamuKim/zmod/blob/2cd0c4b002e2165ae84f0b2813c6487e916e8…](https://github.com/NaamuKim/zmod/blob/2cd0c4b002e2165ae84f0b2813c6487e916e8737/bench-result.json)

> "scenario": "findJSXElements (medium)",       "zmod_ms": 0.13,       "jscodeshift_ms": 0.63,       "speedup": 4.9
>
> — [github.com/NaamuKim/zmod/blob/2cd0c4b002e2165ae84f0b2813c6487e916e8…](https://github.com/NaamuKim/zmod/blob/2cd0c4b002e2165ae84f0b2813c6487e916e8737/bench-result.json)

> "scenario": "complex transform (large)",       "zmod_ms": 2.64,       "jscodeshift_ms": 30.34,       "speedup": 11.5     }   ],   "avgSpeedup": 7.9
>
> — [github.com/NaamuKim/zmod/blob/2cd0c4b002e2165ae84f0b2813c6487e916e8…](https://github.com/NaamuKim/zmod/blob/2cd0c4b002e2165ae84f0b2813c6487e916e8737/bench-result.json)

> const jscodeshift = jscodeshiftBase.withParser("tsx");
>
> — [github.com/NaamuKim/zmod/blob/2cd0c4b002e2165ae84f0b2813c6487e916e8…](https://github.com/NaamuKim/zmod/blob/2cd0c4b002e2165ae84f0b2813c6487e916e8737/benchmark/jscodeshift-compat.bench.ts)

</details>
