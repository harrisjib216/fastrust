# stackalloc (runtime-sized stack buffers via alloca)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Memory allocators](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Safe closure API for runtime-sized stack buffers through a C alloca trampoline; 3 vs 13 ns to get a 1 KiB uninitialised buffer compared with Vec.

| | |
|---|---|
| **Beats** | Allocating the same buffer as a Vec on the heap (std, system allocator) |
| **Claimed result** | 1024 bytes: stackalloc uninit 3 ns/iter vs Vec 13 ns/iter (55 ns with a runtime size); zeroed 22 ns (17 ns runtime size) vs 36 ns (37 ns) |
| **Workload** | Allocate and drop a 1024-byte buffer, uninitialised or zeroed, with a compile-time or runtime size |
| **Metric** | ns per iteration (libtest #[bench]) |
| **Toolchain** | nightly (libtest #[bench]); version not stated |
| **Last commit** | 2026-07-01 |
| **Platforms** | Targets with a C compiler for the alloca trampoline (built by build.rs) |
| **Install** | cargo add stackalloc |
| **Links** | [repository](https://github.com/notflan/stackalloc-rs) · [documentation](https://docs.rs/stackalloc) · [benchmark](https://github.com/notflan/stackalloc-rs/blob/d67e596e43052ff60bcf396c31a7891c77f9f7de/README.md) |

## Verdict

For a 1,024-byte buffer the README's #[bench] numbers show an uninitialised stack buffer in 3 ns against 13 ns for a Vec, and a zeroed one in 17-22 ns against 36-37 ns, in line with the claim of about 50% or more for small arrays. The benchmark only allocates and frees, so it measures malloc and free against a stack-pointer bump through a C trampoline; in real code the saving is a few nanoseconds per buffer and shrinks as the buffer grows, as the README says. No hardware or toolchain is given.

**Why tier C:** libtest benchmarks in the repository; no hardware, allocator or toolchain stated; first-party.

## Use it when

- Hot paths that need a short-lived buffer whose size is only known at runtime and is small
- no-alloc or allocation-sensitive code

## Skip it when

- Buffers of more than a few KiB (stack overflow risk, and the gain shrinks)
- Fixed sizes, where an array or SmallVec avoids the FFI call

## How it is fast

Calls a small C function that alloca()s the buffer in its own frame and passes a slice to your closure, so allocation is a stack-pointer adjustment instead of a malloc/free pair.

## What it costs

- Needs a C compiler at build time
- Large or unbounded sizes can overflow the stack
- The buffer only lives inside the closure

## Problems with the evidence

- Measures allocation only, not use of the buffer
- No hardware or allocator stated
- First-party

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> For small (1k or lower) element arrays `stackalloc` can outperform `Vec` by about 50% or more. This performance difference decreases are the amount of memory allocated grows.
>
> — [github.com/notflan/stackalloc-rs/blob/d67e596e43052ff60bcf396c31a78…](https://github.com/notflan/stackalloc-rs/blob/d67e596e43052ff60bcf396c31a7891c77f9f7de/README.md)

> test tests::bench::stackalloc_of_uninit_bytes_known   ... bench:           3 ns/iter (+/- 0) test tests::bench::stackalloc_of_uninit_bytes_unknown ... bench:           3 ns/iter (+/- 0) test tests::bench::stackalloc_of_zeroed_bytes_known   ... bench:          22 ns/iter (+/- 0) test tests::bench::stackalloc_of_zeroed_bytes_unknown ... bench:          17 ns/iter (+/- 0) test tests::bench::vec_of_un…
>
> — [github.com/notflan/stackalloc-rs/blob/d67e596e43052ff60bcf396c31a78…](https://github.com/notflan/stackalloc-rs/blob/d67e596e43052ff60bcf396c31a7891c77f9f7de/README.md)

> const SIZE: usize = 1024;
>
> — [github.com/notflan/stackalloc-rs/blob/d67e596e43052ff60bcf396c31a78…](https://github.com/notflan/stackalloc-rs/blob/d67e596e43052ff60bcf396c31a7891c77f9f7de/src/tests.rs)

</details>
