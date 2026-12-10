# Bun 1.4 (the Rust port of Bun)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Language interpreters and VMs](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (ported from Zig), with C++ bindings to JavaScriptCore` · `MIT` · 🟢 active

> Bun's JavaScript runtime and toolkit, ported from Zig to Rust in v1.4; 2-5% faster on HTTP and build benchmarks than the last Zig release, and no longer leaks memory across repeated builds.

| | |
|---|---|
| **Beats** | Bun v1.3.14, the last release of Bun written in Zig, on the same machine |
| **Claimed result** | Bun v1.3.14 (Zig) vs v1.4.0 (Rust), HTTP req/s (avg of 3 rounds): Bun.serve 169.6k vs 177.7k (+4.8%); node:http 103.8k vs 108.5k (+4.5%); Elysia 158.9k vs 163.3k (+2.8%); express 64.5k vs 66.6k (+3.2%); fastify 91.5k vs 95.9k (+4.8%). hyperfine: next build 13.62 s vs 13.03 s (+4.5%); vite build 1.69 s vs 1.65 s (+2.2%); tsc -b --force 0.94 s vs 0.89 s (+4.7%). Claude Code startup 10% faster on Linux. Memory after 2,000 in-process Bun.build() calls: 6,745 MB vs 609 MB |
| **Workload** | Hello-world HTTP servers under five frameworks loaded with oha; next build, vite build (tsc + vite) and tsc -b --force under hyperfine; and a leak test bundling the same 60-module project 2,000 times in one process. |
| **Metric** | throughput |
| **Hardware** | AWS EC2, Intel Xeon Platinum 8488C, Linux x64 |
| **OS** | Linux |
| **Toolchain** | Release builds of Bun v1.3.14 (Zig) and v1.4.0 (Rust with cross-language LTO against the C++ JavaScriptCore bindings); compiler versions not stated |
| **Measured** | 2026-07-08 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux, macOS and Windows on x64 and arm64 |
| **Install** | curl -fsSL https://bun.com/install \| bash, or bun upgrade; v1.4.0 and later are the Rust build (v1.4.5 is the latest tag) |
| **Links** | [repository](https://github.com/oven-sh/bun) · [documentation](https://bun.com/docs) · [benchmark](https://bun.com/blog/bun-in-rust) |

## Verdict

The claim is modest and the table supports it: Bun v1.4.0 serves 2.8-4.8% more hello-world requests per second across five frameworks and runs next build, vite build and tsc 2.2-4.7% faster than v1.3.14. The post credits cross-language LTO between C++ and Rust rather than Rust itself, the 10% Claude Code startup gain comes with no data, and the bigger change is memory: a leak in repeated Bun.build() calls is gone.

**Why tier C:** First-party: the machine (EC2, Xeon Platinum 8488C) and tools (oha, hyperfine) are named, but the benchmark scripts, the number of runs beyond 'avg of 3 rounds' and the build flags are not published.

## Use it when

- You already run Bun: upgrading to 1.4 is a drop-in change with a few percent more throughput and less memory growth in long-running bundling
- Dev servers or tools that call Bun.build() repeatedly in one process

## Skip it when

- You expect a large speedup from the language change alone: the measured gain is 2-5%
- You depend on exact v1.3 behaviour in edge cases; it is a mechanical port of a very large codebase

## How it is fast

The speed gain is attributed to cross-language link-time optimization: Rust and the C/C++ JavaScriptCore bindings are optimized together, so calls across the language boundary can be inlined. Drop-based cleanup fixed leaks that Zig's per-call-site defer had missed, and LLVM lifetime markers let large recursive-descent parser functions reuse stack slots.

## What it costs

- A freshly ported codebase: the post lists porting mistakes found after the switch
- Bun statically links JavaScriptCore, which is LGPL-2

## Problems with the evidence

- First-party benchmarks of hello-world servers and three build tools; scripts and per-run variance are not published
- The 10% startup improvement for Claude Code is a single sentence with no measurement
- The memory numbers measure a fixed leak, not a property of Rust versus Zig
- About 4% of the Rust code is inside unsafe blocks, per the same post
- Independent check: Appwrite (a hosting platform that offers Bun as a runtime, not a competitor) deployed a 640-package Next.js app five times per runtime on 4 vCPU / 4 GB build machines in August 2026 and got a median of 152 s on Bun 1.4 against 195 s on Bun 1.3 (22% faster), but each build ran bun install from scratch with no lockfile plus next build, so the gain mixes 1.4's new installer and linker work with the Rust port and does not isolate the 2-5% the release post attributes to it; the tier stays C for that reason.

## Evidence

<details>
<summary>22 quotes from the sources, checked 2026-12-10</summary>

> We benchmarked Bun v1.3.14 against Bun v1.4.0 on Linux x64 (EC2, Xeon Platinum 8488C).
>
> — [bun.com/blog/bun-in-rust](https://bun.com/blog/bun-in-rust)

> HTTP throughput (req/s, avg of 3 rounds)
>
> — [bun.com/blog/bun-in-rust](https://bun.com/blog/bun-in-rust)

> Bun.serve 169.6k 177.7k +4.8%
>
> — [bun.com/blog/bun-in-rust](https://bun.com/blog/bun-in-rust)

> node:http 103.8k 108.5k +4.5%
>
> — [bun.com/blog/bun-in-rust](https://bun.com/blog/bun-in-rust)

> Elysia 158.9k 163.3k +2.8%
>
> — [bun.com/blog/bun-in-rust](https://bun.com/blog/bun-in-rust)

> express 64.5k 66.6k +3.2%
>
> — [bun.com/blog/bun-in-rust](https://bun.com/blog/bun-in-rust)

> fastify 91.5k 95.9k +4.8%
>
> — [bun.com/blog/bun-in-rust](https://bun.com/blog/bun-in-rust)

> next build 13.62 s 13.03 s +4.5%
>
> — [bun.com/blog/bun-in-rust](https://bun.com/blog/bun-in-rust)

> vite build (tsc + vite) 1.69 s 1.65 s +2.2%
>
> — [bun.com/blog/bun-in-rust](https://bun.com/blog/bun-in-rust)

> tsc -b --force 0.94 s 0.89 s +4.7%
>
> — [bun.com/blog/bun-in-rust](https://bun.com/blog/bun-in-rust)

> Rust supports cross-language link-time optimization between C/C++ and Rust, which enables inlining across programming languages
>
> — [bun.com/blog/bun-in-rust](https://bun.com/blog/bun-in-rust)

> Startup got 10% faster on Linux but otherwise, barely anyone noticed.
>
> — [bun.com/blog/bun-in-rust](https://bun.com/blog/bun-in-rust)

> 2,000 6,745 MB 609 MB
>
> — [bun.com/blog/bun-in-rust](https://bun.com/blog/bun-in-rust)

> Bun v1.3.14 was the last version of Bun written in Zig. Bun v1.4.0 will be the first version of Bun written in Rust.
>
> — [bun.com/blog/bun-in-rust](https://bun.com/blog/bun-in-rust)

> Bun itself is MIT-licensed.
>
> — [github.com/oven-sh/bun/blob/b05d24ecfe2b2e7e80b80746d173f9dbf7e1156…](https://github.com/oven-sh/bun/blob/b05d24ecfe2b2e7e80b80746d173f9dbf7e11564/LICENSE.md)

> We deployed the same app five times per runtime on Appwrite Cloud and compared Bun 1.4 against Bun 1.3 and Node 26.
>
> — [appwrite.io/blog/post/announcing-bun-1-4-runtime](https://appwrite.io/blog/post/announcing-bun-1-4-runtime)

> Build resources set to 4 vCPU and 4 GB RAM, in the Frankfurt region
>
> — [appwrite.io/blog/post/announcing-bun-1-4-runtime](https://appwrite.io/blog/post/announcing-bun-1-4-runtime)

> No lockfile committed, so every build resolves and installs from scratch
>
> — [appwrite.io/blog/post/announcing-bun-1-4-runtime](https://appwrite.io/blog/post/announcing-bun-1-4-runtime)

> Build duration as reported by the Appwrite deployment, which covers install and next build together
>
> — [appwrite.io/blog/post/announcing-bun-1-4-runtime](https://appwrite.io/blog/post/announcing-bun-1-4-runtime)

> 141, 142, 152, 165, 181
>
> — [appwrite.io/blog/post/announcing-bun-1-4-runtime](https://appwrite.io/blog/post/announcing-bun-1-4-runtime)

> 142, 187, 195, 200, 211
>
> — [appwrite.io/blog/post/announcing-bun-1-4-runtime](https://appwrite.io/blog/post/announcing-bun-1-4-runtime)

> median build is 22% faster than Bun 1.3 on the identical app
>
> — [appwrite.io/blog/post/announcing-bun-1-4-runtime](https://appwrite.io/blog/post/announcing-bun-1-4-runtime)

</details>
