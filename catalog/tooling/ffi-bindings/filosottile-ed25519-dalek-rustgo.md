# rustgo (calling Rust from Go without cgo)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [FFI binding generators](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust, Go and Go assembly` · `MIT` · 🔴 abandoned

> A 2017 hack that called a Rust staticlib from Go through an assembly trampoline, 15x cheaper per call than cgo then; it no longer builds on current Go, and cgo has since got much cheaper.

| | |
|---|---|
| **Beats** | cgo, Go's standard foreign-function interface, calling the same Rust staticlib through the C ABI |
| **Claimed result** | Call to an empty Rust function: rustgo 5.11ns ± 4% vs cgo 73.6ns ± 0% on macOS (a plain Go call 4.60ns), and 4.58ns ± 3% vs 69.4ns ± 0% on Linux; "almost 15 times faster than cgo". Basepoint scalar multiplication (RustScalarBaseMult): 23.7µs ± 1% via cgo vs 22.3µs ± 4% via rustgo (-5.88%), against 66.1µs ± 2% for the pure-Go GoScalarBaseMult |
| **Workload** | Go benchmarks calling a Rust function that increments a uint64 (inline, //go:noinline Go, rustgo, cgo), and ScalarBaseMult from curve25519-dalek 0.9 through rustgo vs cgo |
| **Metric** | time per call (ns/op, µs/op) |
| **Hardware** | 2.9GHz Intel Core i5 (macOS); the Linux machine is not described |
| **OS** | macOS and Linux |
| **Toolchain** | Go 1.8.1; nightly Rust with -g -O (cargo build --release for the dalek demo) |
| **Measured** | 2017-08 |
| **Last commit** | 2017-08-14 |
| **Platforms** | amd64 (Go 1.8-era toolchains); does not build on current Go |
| **Install** | Not installable on current Go: the demo needs //go:cgo_import_static and //go:binary-only-package, both removed |
| **Links** | [repository](https://github.com/FiloSottile/ed25519-dalek-rustgo) · [documentation](https://blog.filippo.io/rustgo/) · [benchmark](https://blog.filippo.io/rustgo/) |

## Verdict

In 2017 a rustgo call to an empty Rust function cost 5.11 ns against 73.6 ns through cgo on macOS (4.58 ns vs 69.4 ns on Linux), but the trick depends on //go:cgo_import_static and //go:binary-only-package, and the author's own 2024 notes say both are gone, so it no longer builds on current Go. Meanwhile cgo calls have dropped to about 40 ns (Go 1.21, on other hardware) and Go 1.26 cut cgo's baseline overhead by another ~30%; the author now points readers to cgo, purego or wazero. Even in 2017 the gain on real work was small: 5.88% on a curve25519 scalar multiplication.

**Why tier C:** First-party blog post with Go benchmark output, the CPU (2.9GHz Core i5, macOS) and the Rust flags (-g -O), and a public demo repository; the call-overhead benchmark itself is not in the repository and the Linux machine is not described.

## Use it when

- Never for new code: the pragmas it relies on are gone. Read it to understand what a cgo call costs.

## Skip it when

- You need to call Rust from Go today: use cgo (cheaper since Go 1.21 and again in 1.26), or purego/wazero to avoid cgo.
- The Rust function may block, allocate a large stack, or call back into Go: the trampoline gives the scheduler no warning and no stack growth.

## How it is fast

cgo switches to a system stack, records the call for the scheduler and prepares for panics in callbacks on every call. rustgo imported the Rust symbol with //go:cgo_import_static, linked it with the system linker, and jumped to it from a small Go assembly trampoline that switched to a large manually allocated stack and called the C-ABI function directly, skipping all of cgo's bookkeeping.

## What it costs

- Rust code runs on a stack the Go runtime does not know about, with no preemption, so a long call stalls its P.
- Needs external linking and per-platform prebuilt archives.

## Problems with the evidence

- The 15x figure is for an empty function; on a 22 µs cryptographic operation the gain was 5.88%.
- The author notes that //go:cgo_import_static is not usable anymore and //go:binary-only-package is gone.
- cgo's per-call cost in 2017 (about 70 ns on the author's Core i5) is not today's: about 40 ns in a 2023 Go 1.21 measurement on other hardware, and Go 1.26 reduced the baseline overhead by ~30%.

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-09</summary>

> Rust was compiled with -g -O, and the benchmarks were run on macOS on a 2.9GHz Intel Core i5.
>
> — [blog.filippo.io/rustgo/](https://blog.filippo.io/rustgo/)

> CallOverhead/Inline  1.72ns ± 3% CallOverhead/Go      4.60ns ± 2% CallOverhead/rustgo  5.11ns ± 4% CallOverhead/cgo     73.6ns ± 0%
>
> — [blog.filippo.io/rustgo/](https://blog.filippo.io/rustgo/)

> rustgo is 11% slower than a Go function call, and almost 15 times faster than cgo!
>
> — [blog.filippo.io/rustgo/](https://blog.filippo.io/rustgo/)

> CallOverhead/Inline  1.67ns ± 2% CallOverhead/Go      4.49ns ± 3% CallOverhead/rustgo  4.58ns ± 3% CallOverhead/cgo     69.4ns ± 0%
>
> — [blog.filippo.io/rustgo/](https://blog.filippo.io/rustgo/)

> RustScalarBaseMult  23.7µs ± 1%  22.3µs ± 4%  -5.88%  (p=0.003 n=5+7)
>
> — [blog.filippo.io/rustgo/](https://blog.filippo.io/rustgo/)

> GoScalarBaseMult  66.1µs ± 2%
>
> — [blog.filippo.io/rustgo/](https://blog.filippo.io/rustgo/)

> 2024 note: cgo_import_static is not usable anymore
>
> — [blog.filippo.io/rustgo/](https://blog.filippo.io/rustgo/)

> 2024 note: binary-only-package is also gone
>
> — [blog.filippo.io/rustgo/](https://blog.filippo.io/rustgo/)

> If you’re looking for serious ways to call Rust from Go, know that cgo these days is faster and still getting faster.
>
> — [blog.filippo.io/rustgo/](https://blog.filippo.io/rustgo/)

> //go:binary-only-package
>
> — [github.com/FiloSottile/ed25519-dalek-rustgo/blob/0a41908e3af01e0576…](https://github.com/FiloSottile/ed25519-dalek-rustgo/blob/0a41908e3af01e057634a2c2d25c261f3f9c440b/edwards25519/rustgo.go)

> //go:cgo_import_static scalar_base_mult
>
> — [github.com/FiloSottile/ed25519-dalek-rustgo/blob/0a41908e3af01e0576…](https://github.com/FiloSottile/ed25519-dalek-rustgo/blob/0a41908e3af01e057634a2c2d25c261f3f9c440b/edwards25519/rustgo.go)

> Cgo calls take about 40ns, about the same time encoding/json takes to parse a single digit integer.
>
> — [shane.ai/posts/cgo-performance-in-go1.21/](https://shane.ai/posts/cgo-performance-in-go1.21/)

> The baseline runtime overhead of cgo calls has been reduced by ~30%.
>
> — [go.dev/doc/go1.26](https://go.dev/doc/go1.26)

</details>
