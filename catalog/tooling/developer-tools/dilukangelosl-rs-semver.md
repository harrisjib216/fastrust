# rs-semver (node-semver drop-in backed by Rust through NAPI-RS)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (NAPI-RS addon) with a JavaScript wrapper` · `MIT` · 🟢 active

> node-semver API on a Rust engine through NAPI-RS: 2-12x faster for satisfies, sort and maxSatisfying, but 2x slower than the JavaScript package at parsing.

| | |
|---|---|
| **Beats** | The semver npm package (node-semver) 7.8.5, the JavaScript implementation npm itself uses, called from the same Node.js process |
| **Claimed result** | Node.js, rs-semver vs semver: satisfies on 10,000 pairs 9.37 ms vs 38.95 ms (4.2x); sort 1,000 versions 0.42 ms vs 4.93 ms (11.9x); maxSatisfying 500 × 50 4.84 ms vs 9.81 ms (2.0x); parse 10,000 versions 6.05 ms vs 2.95 ms (0.5x, slower). |
| **Workload** | Generated version strings and ranges, identical for both packages: 10,000 parses, 10,000 satisfies checks, a sort of 1,000 versions, and maxSatisfying over 500 candidates for each of 50 ranges. |
| **Metric** | time per batch (ms) |
| **Hardware** | One Apple Silicon (arm64) development machine |
| **OS** | macOS |
| **Toolchain** | cargo build --release (rustc and Node versions not stated) |
| **Measured** | 2026 |
| **Last commit** | 2026-07-20 |
| **Platforms** | Prebuilt npm binaries for macOS arm64, Linux x64/arm64 (glibc) and Windows x64; no macOS Intel or musl builds |
| **Install** | npm install rs-semver |
| **Links** | [repository](https://github.com/dilukangelosl/rs-semver) · [benchmark](https://github.com/dilukangelosl/rs-semver/blob/62cd71f65b125cc7a5fb040ba7db2fea0fa83cb6/README.md) |

## Verdict

The README's own comparison is mixed: satisfies 4.2x, sort 11.9x and maxSatisfying 2.0x faster, but parsing 10,000 versions is twice as slow (6.05 ms vs 2.95 ms) because each call returns a SemVer object across the FFI boundary. The numbers come from one Apple Silicon machine and the authors call them directional, so the win depends on calling patterns that do a lot of work per call.

**Why tier C:** First-party; the comparison script and lockfile are public, but it is one unnamed Apple Silicon machine, described as one run each (and best-of-5 in the same section), with no Node or rustc version.

## Use it when

- You run many satisfies, sort or maxSatisfying calls in Node.js, for example in resolver or audit tooling
- You can batch work so each call into the addon does a lot

## Skip it when

- Your hot path is parsing versions into SemVer objects one at a time, where node-semver is faster
- You need a pure-JavaScript dependency (browsers, unsupported platforms such as musl/Alpine or Intel macOS)

## How it is fast

Versions are parsed by a single-pass hand-written parser instead of regular expressions, and ranges are compiled once into plain comparator lists, so matching is a linear scan. Calls that return a boolean, string or array amortize the NAPI boundary; calls that return a SemVer object per version pay marshaling that outweighs the faster parse.

## What it costs

- A native addon: platform-specific binaries, install-time optional dependencies and no browser build
- Small project versus a package npm itself depends on

## Problems with the evidence

- One machine and directional numbers by the authors' own description
- coerce(), subset(), simplifyRange() and intersects() are simplified compared with node-semver
- Range checking in a real package manager is rarely the bottleneck next to network and disk

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-08</summary>

> | Parse 10,000 versions | 6.05 ms | 2.95 ms | **0.5x (slower)** |
>
> — [github.com/dilukangelosl/rs-semver/blob/62cd71f65b125cc7a5fb040ba7d…](https://github.com/dilukangelosl/rs-semver/blob/62cd71f65b125cc7a5fb040ba7db2fea0fa83cb6/README.md)

> | `satisfies`, 10,000 pairs | 9.37 ms | 38.95 ms | **4.2x** |
>
> — [github.com/dilukangelosl/rs-semver/blob/62cd71f65b125cc7a5fb040ba7d…](https://github.com/dilukangelosl/rs-semver/blob/62cd71f65b125cc7a5fb040ba7db2fea0fa83cb6/README.md)

> | Sort 1,000 versions | 0.42 ms | 4.93 ms | **11.9x** |
>
> — [github.com/dilukangelosl/rs-semver/blob/62cd71f65b125cc7a5fb040ba7d…](https://github.com/dilukangelosl/rs-semver/blob/62cd71f65b125cc7a5fb040ba7db2fea0fa83cb6/README.md)

> | `maxSatisfying`, 500 × 50 | 4.84 ms | 9.81 ms | **2.0x** |
>
> — [github.com/dilukangelosl/rs-semver/blob/62cd71f65b125cc7a5fb040ba7d…](https://github.com/dilukangelosl/rs-semver/blob/62cd71f65b125cc7a5fb040ba7db2fea0fa83cb6/README.md)

> Measured on a single Apple Silicon (arm64) dev machine, one run each, `cargo build --release`. Not a controlled, multi-machine, statistically rigorous benchmark suite — treat these as directional
>
> — [github.com/dilukangelosl/rs-semver/blob/62cd71f65b125cc7a5fb040ba7d…](https://github.com/dilukangelosl/rs-semver/blob/62cd71f65b125cc7a5fb040ba7db2fea0fa83cb6/README.md)

> (`benchmarks/compare.js`, same generated data for both, best-of-5, identical process)
>
> — [github.com/dilukangelosl/rs-semver/blob/62cd71f65b125cc7a5fb040ba7d…](https://github.com/dilukangelosl/rs-semver/blob/62cd71f65b125cc7a5fb040ba7db2fea0fa83cb6/README.md)

> calling `parse` 10,000 times each returns a full `SemVer` class instance across the FFI boundary, and that per-call marshaling cost currently outweighs what the Rust parser saves
>
> — [github.com/dilukangelosl/rs-semver/blob/62cd71f65b125cc7a5fb040ba7d…](https://github.com/dilukangelosl/rs-semver/blob/62cd71f65b125cc7a5fb040ba7db2fea0fa83cb6/README.md)

> - **macOS x64 (Intel) isn't built**
>
> — [github.com/dilukangelosl/rs-semver/blob/62cd71f65b125cc7a5fb040ba7d…](https://github.com/dilukangelosl/rs-semver/blob/62cd71f65b125cc7a5fb040ba7db2fea0fa83cb6/README.md)

> "resolved": "https://registry.npmjs.org/semver/-/semver-7.8.5.tgz"
>
> — [github.com/dilukangelosl/rs-semver/blob/62cd71f65b125cc7a5fb040ba7d…](https://github.com/dilukangelosl/rs-semver/blob/62cd71f65b125cc7a5fb040ba7db2fea0fa83cb6/benchmarks/package-lock.json)

</details>
