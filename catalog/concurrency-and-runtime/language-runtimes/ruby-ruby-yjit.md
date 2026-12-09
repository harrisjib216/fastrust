# YJIT (CRuby's JIT compiler, written in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Language interpreters and VMs](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust (inside the C codebase of CRuby)` · `Ruby OR BSD-2-Clause` · 🟢 active

> CRuby's Rust-written JIT: about 92% faster than the interpreter on Shopify's benchmarks and 15% faster on its production storefronts, at a memory cost.

| | |
|---|---|
| **Beats** | The CRuby bytecode interpreter (YJIT disabled), same Ruby version |
| **Claimed result** | Benchmarks: "yjit 3.4 is ~92% faster than the interpreter across the headline benchmarks we track", and YJIT 3.4 is 5-7% faster than YJIT 3.3.6. Production: Ruby 3.3 YJIT is 15% faster than the Ruby 3.3 interpreter on Shopify's Storefront Renderer; other reported production speedups: Discourse 15.8-19.6%, Lobsters 26%, CompanyCam 20-40%, GMO Pepabo 18%, Timee 10%, STORES 6.5-7.5%, MedPeer 2.8%. Memory: turning YJIT on in Ruby 3.3 raised memory use 21% on average. |
| **Workload** | yjit-bench headline benchmarks (larger Ruby programs such as Rails apps) on x86-64; production request latency on Shopify's Storefront Renderer (over 220 gems) and other companies' Rails apps |
| **Metric** | throughput / request latency |
| **Hardware** | x86-64 benchmarking server (Xeon Platinum 8488c for the YJIT 3.4 vs 3.3.6 comparison); production fleets for the latency numbers |
| **OS** | Linux |
| **Toolchain** | Ruby 3.3 and 3.4 (YJIT built with rustc >= 1.58) |
| **Measured** | 2025-01 |
| **Last commit** | 2026-12-09 |
| **Platforms** | macOS, Linux and BSD on x86-64 and arm64, and Windows (mswin) on x64 and arm64 |
| **Install** | Build Ruby 3.2+ with rustc available, then run with ruby --yjit or RUBY_YJIT_ENABLE=1 (or RubyVM::YJIT.enable at runtime) |
| **Links** | [repository](https://github.com/ruby/ruby) · [documentation](https://github.com/ruby/ruby/blob/master/doc/jit/yjit.md) · [benchmark](https://railsatscale.com/2025-01-10-yjit-3-4-even-faster-and-more-memory-efficient/) |

## Verdict

Shopify reports YJIT 3.4 about 92% faster than the CRuby interpreter on its headline benchmarks and 15% faster on its Storefront Renderer in production (Ruby 3.3), and several unrelated companies reported 2.8% to 40% production speedups. Rust is the implementation language, not the reason: the speed comes from lazy basic block versioning, and the 2022 port from C to Rust was about maintainability.

**Why tier B:** The benchmarks (yjit-bench, now ruby-bench) are public and the 3.4 comparison names the CPU (Xeon Platinum 8488c), and production speedups from Discourse, Lobsters and others are independent of Shopify; but the headline 92% figure is a summary of a dashboard, and production numbers are traffic-dependent.

## Use it when

- Ruby 3.2+ applications with CPU-bound Ruby code, especially Rails apps, where production users report roughly 3-40% lower latency
- You can afford extra memory per process (tunable with --yjit-mem-size)

## Skip it when

- Memory-constrained processes: YJIT 3.3 added 21% memory on average in Shopify's benchmarks
- Workloads dominated by I/O or C extensions, where there is little Ruby code to compile
- Short-lived scripts that exit before compiled code pays off

## How it is fast

YJIT lazily compiles Ruby bytecode with basic block versioning: it generates machine code for a block only when it is reached and specializes it on the types actually seen there, so type checks are hoisted and dynamic dispatch is inlined. It keeps per-block context metadata, which is the main memory cost. None of this depends on Rust; YJIT was first written in C and ported in 2022.

## What it costs

- Higher memory use for compiled code and metadata
- Building CRuby with YJIT requires a Rust toolchain

## Problems with the evidence

- The 92% headline is against the interpreter on Shopify's own benchmark suite; Shopify itself warns that interpreter regressions can make YJIT look better
- Production comparisons are dashboards that vary with traffic, and Shopify calls its 2025 one "not a very scientific comparison"
- ZJIT, Shopify's newer Rust JIT, was reported "probably as fast as or faster than" YJIT in October 2026 based only on redacted Grafana charts

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-09</summary>

> YJIT 3.4 is ~92% faster than the interpreter across the headline benchmarks we track
>
> — [railsatscale.com/2025-01-10-yjit-3-4-even-faster-and-more-memory-ef…](https://railsatscale.com/2025-01-10-yjit-3-4-even-faster-and-more-memory-efficient/)

> if we only compare YJIT's performance against that of the interpreter, and the interpreter slows down without anyone noticing, it will make YJIT look better
>
> — [railsatscale.com/2025-01-10-yjit-3-4-even-faster-and-more-memory-ef…](https://railsatscale.com/2025-01-10-yjit-3-4-even-faster-and-more-memory-efficient/)

> YJIT 3.4 is 5-7% faster on our benchmarks than YJIT 3.3.6
>
> — [railsatscale.com/2025-01-10-yjit-3-4-even-faster-and-more-memory-ef…](https://railsatscale.com/2025-01-10-yjit-3-4-even-faster-and-more-memory-efficient/)

> The graph below shows a comparison of YJIT 3.4's performance against YJIT 3.3.6 on an x86-64 machine (Xeon Platinum 8488C) on our largest benchmarks
>
> — [railsatscale.com/2025-01-10-yjit-3-4-even-faster-and-more-memory-ef…](https://railsatscale.com/2025-01-10-yjit-3-4-even-faster-and-more-memory-efficient/)

> turning on YJIT with Ruby 3.3 increases memory usage by 21% on average
>
> — [railsatscale.com/2025-01-10-yjit-3-4-even-faster-and-more-memory-ef…](https://railsatscale.com/2025-01-10-yjit-3-4-even-faster-and-more-memory-efficient/)

> this is not a very scientific comparison
>
> — [railsatscale.com/2025-01-10-yjit-3-4-even-faster-and-more-memory-ef…](https://railsatscale.com/2025-01-10-yjit-3-4-even-faster-and-more-memory-efficient/)

> Ruby 3.3 YJIT is 15% faster than the Ruby 3.3 interpreter
>
> — [railsatscale.com/2023-09-18-ruby-3-3-s-yjit-runs-shopify-s-producti…](https://railsatscale.com/2023-09-18-ruby-3-3-s-yjit-runs-shopify-s-production-code-15-faster/)

> Discourse: 15.8-19.6% speedup Lobsters: 26% speedup CompanyCam: 20-40% speedup GMO Pepabo: 18% speedup (in Japanese) Timee: 10% speedup (in Japanese) STORES: 6.5-7.5% speedup (in Japanese) MedPeer: 2.8% speedup
>
> — [railsatscale.com/2023-09-18-ruby-3-3-s-yjit-runs-shopify-s-producti…](https://railsatscale.com/2023-09-18-ruby-3-3-s-yjit-runs-shopify-s-production-code-15-faster/)

> Depends on over 220 Ruby gems
>
> — [railsatscale.com/2023-09-18-ruby-3-3-s-yjit-runs-shopify-s-producti…](https://railsatscale.com/2023-09-18-ruby-3-3-s-yjit-runs-shopify-s-production-code-15-faster/)

> porting YJIT from C to Rust
>
> — [shopify.engineering/porting-yjit-ruby-compiler-to-rust](https://shopify.engineering/porting-yjit-ruby-compiler-to-rust)

> It took us three months to complete the port of YJIT from C to Rust
>
> — [shopify.engineering/porting-yjit-ruby-compiler-to-rust](https://shopify.engineering/porting-yjit-ruby-compiler-to-rust)

> ZJIT is probably as fast as or faster than YJIT
>
> — [railsatscale.com/2026-10-09-zjit-is-now-as-fast-as-yjit/](https://railsatscale.com/2026-10-09-zjit-is-now-as-fast-as-yjit/)

> The absolute numbers on the Y-axis have been redacted
>
> — [railsatscale.com/2026-10-09-zjit-is-now-as-fast-as-yjit/](https://railsatscale.com/2026-10-09-zjit-is-now-as-fast-as-yjit/)

> It lazily compiles code using a Basic Block Versioning (BBV) architecture.
>
> — [github.com/ruby/ruby/blob/0f08009ac550cf3e2d4c6de4b8eca0bf98b5e829/…](https://github.com/ruby/ruby/blob/0f08009ac550cf3e2d4c6de4b8eca0bf98b5e829/doc/jit/yjit.md)

> YJIT is currently supported for macOS, Linux and BSD on x86-64 and arm64/aarch64 CPUs, and for Windows (mswin) on x64 and arm64 CPUs.
>
> — [github.com/ruby/ruby/blob/0f08009ac550cf3e2d4c6de4b8eca0bf98b5e829/…](https://github.com/ruby/ruby/blob/0f08009ac550cf3e2d4c6de4b8eca0bf98b5e829/doc/jit/yjit.md)

> rust-version = "1.58.0" # Minimally supported rust version
>
> — [github.com/ruby/ruby/blob/0f08009ac550cf3e2d4c6de4b8eca0bf98b5e829/…](https://github.com/ruby/ruby/blob/0f08009ac550cf3e2d4c6de4b8eca0bf98b5e829/yjit/Cargo.toml)

</details>
