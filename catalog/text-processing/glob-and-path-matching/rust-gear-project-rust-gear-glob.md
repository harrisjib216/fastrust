# @rust-gear/glob (file globbing for Node.js, against fast-glob)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Glob and path matching](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Rust glob for Node.js (globset matching and a rayon-parallel directory walk) whose globSync ran 2.4x-2.9x faster than fast-glob's sync API and 1.3x-1.6x faster than its async API on a 50k-file tree.

| | |
|---|---|
| **Beats** | fast-glob 3 (sync and async APIs), the most used glob package in Node.js; glob is named in the claim but not in the published table |
| **Claimed result** | Apple Silicon, ~50k-file synthetic tree, medians: **/*.js (10k matches) 26 ms vs fast-glob sync 74 ms and async 41 ms; **/*.{js,ts} (18k) 27 vs 78 and 40 ms; **/* with exclude (37.8k) 30 vs 78 and 41 ms; mod1/**/*.rs (400) 1.4 vs 3.4 and 1.8 ms. That is 2.4x-2.9x over the sync API and 1.3x-1.6x over the async API (derived from page data) |
| **Workload** | globSync over a generated tree of about 50,000 files with four patterns (10k, 18k, 37.8k and 400 matches), against fast-glob's sync and async calls |
| **Metric** | median wall time per call |
| **Hardware** | Apple Silicon Mac (4P+4E cores for the thread-scaling run; model not stated) |
| **OS** | macOS (APFS) |
| **Toolchain** | @rust-gear/glob (globset 0.4, ignore 0.4, rayon; release profile with fat LTO); fast-glob version and Node.js version not stated |
| **Measured** | 2026-09 |
| **Last commit** | 2026-09-29 |
| **Platforms** | Node.js addon (napi-rs); thread pool sized per OS (all logical CPUs on Linux and Windows, performance cores on macOS) |
| **Install** | npm install @rust-gear/glob |
| **Links** | [repository](https://github.com/rust-gear-project/rust-gear) · [documentation](https://www.npmjs.com/package/@rust-gear/glob) · [benchmark](https://github.com/rust-gear-project/rust-gear/blob/dc0d5fd920d6c6c4008327ac195e9fbcd47b54cc/packages/glob/README.md) |

## Verdict

On a synthetic 50k-file tree on Apple Silicon, globSync took 26-30 ms where fast-glob's sync API took 74-78 ms (2.6x-2.9x) and its async API 40-41 ms (1.4x-1.6x); on a 400-match subtree the gaps were 2.4x and 1.3x. That supports roughly 3x and 1.6x against fast-glob at the top of the range, but the README's claim about glob has no published numbers.

**Why tier C:** First-party medians from a public script that generates a deterministic fixture, but hardware is only 'Apple Silicon', with no Node.js or fast-glob version.

## Use it when

- Build tools, linters or test runners glob large trees synchronously at startup
- You want sync-API latency close to or better than async fast-glob without restructuring code

## Skip it when

- Your globs match a few files in a small tree: on the 400-match case the async gap was 0.4 ms
- You rely on fast-glob or glob options and result ordering that this package does not replicate

## How it is fast

Patterns compile into a globset matcher and the directory walk is split into rayon tasks on a dedicated thread pool (the ignore crate handles .gitignore rules), so globSync enumerates many directories at once instead of fast-glob's single-threaded sync walk or its async walk that multiplexes fs calls through libuv. The README notes that on macOS APFS serialises enumeration, so the walk is capped at the performance-core count.

## What it costs

- A native addon per platform
- Uses multiple threads for every call, which competes with other work on busy machines

## Problems with the evidence

- Only fast-glob appears in the published table; the README's claim of ~3x over glob is not backed by numbers
- Hardware, Node.js and fast-glob versions are not stated; the tree is synthetic
- The Rust side uses several threads while fast-glob's sync API uses one

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-08</summary>

> Measured against `fast-glob` on a synthetic tree of ~50k files (Apple Silicon, `node bench/bench.mjs`, medians):
>
> — [github.com/rust-gear-project/rust-gear/blob/dc0d5fd920d6c6c4008327a…](https://github.com/rust-gear-project/rust-gear/blob/dc0d5fd920d6c6c4008327ac195e9fbcd47b54cc/packages/glob/README.md)

> | `**/*.js` (10k matches)  |      26 ms |            74 ms |             41 ms | | `**/*.{js,ts}` (18k)     |      27 ms |            78 ms |             40 ms | | `**/*` + exclude (37.8k) |      30 ms |            78 ms |             41 ms | | `mod1/**/*.rs` (400)     |     1.4 ms |           3.4 ms |            1.8 ms |
>
> — [github.com/rust-gear-project/rust-gear/blob/dc0d5fd920d6c6c4008327a…](https://github.com/rust-gear-project/rust-gear/blob/dc0d5fd920d6c6c4008327ac195e9fbcd47b54cc/packages/glob/README.md)

> - **~3x faster** than the synchronous APIs of `fast-glob` and `glob`.
>
> — [github.com/rust-gear-project/rust-gear/blob/dc0d5fd920d6c6c4008327a…](https://github.com/rust-gear-project/rust-gear/blob/dc0d5fd920d6c6c4008327ac195e9fbcd47b54cc/packages/glob/README.md)

> - **~1.6x faster** than their async APIs, with ~0.04 ms fixed overhead   per call.
>
> — [github.com/rust-gear-project/rust-gear/blob/dc0d5fd920d6c6c4008327a…](https://github.com/rust-gear-project/rust-gear/blob/dc0d5fd920d6c6c4008327ac195e9fbcd47b54cc/packages/glob/README.md)

> $ node bench/threads.mjs      # macOS, Apple Silicon 4P+4E, APFS
>
> — [github.com/rust-gear-project/rust-gear/blob/dc0d5fd920d6c6c4008327a…](https://github.com/rust-gear-project/rust-gear/blob/dc0d5fd920d6c6c4008327ac195e9fbcd47b54cc/packages/glob/README.md)

> globset = "0.4" ignore = "0.4" rayon = "1"
>
> — [github.com/rust-gear-project/rust-gear/blob/dc0d5fd920d6c6c4008327a…](https://github.com/rust-gear-project/rust-gear/blob/dc0d5fd920d6c6c4008327ac195e9fbcd47b54cc/packages/glob/Cargo.toml)

> // Benchmark for @rust-gear/glob vs fast-glob.
>
> — [github.com/rust-gear-project/rust-gear/blob/dc0d5fd920d6c6c4008327a…](https://github.com/rust-gear-project/rust-gear/blob/dc0d5fd920d6c6c4008327ac195e9fbcd47b54cc/packages/glob/bench/bench.mjs)

</details>
