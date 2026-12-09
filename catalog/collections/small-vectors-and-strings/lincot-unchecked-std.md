# unchecked-std (capacity-check-free String/Vec pushes, against std push_str and format!)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Small vectors and strings](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `0BSD` · 🟡 stale

> Unsafe unchecked push/extend for String, Vec and heapless types: 9.98 ns vs 14.57 ns for push_str in its one micro-benchmark.

| | |
|---|---|
| **Beats** | std String::push_str/push into a String created with enough capacity, and format! |
| **Claimed result** | "Hello, Rust!": unchecked 9.98 ns vs push_str 14.57 ns vs format! 30.56 ns |
| **Workload** | Building a short greeting String from a 4-byte name, including the allocation |
| **Metric** | ns per call (libtest #[bench]) |
| **Toolchain** | nightly (libtest bench) |
| **Last commit** | 2026-02-20 |
| **Platforms** | Any Rust target; no_std + alloc |
| **Install** | cargo add unchecked-std |
| **Links** | [repository](https://github.com/lincot/unchecked-std) · [documentation](https://docs.rs/unchecked-std) · [benchmark](https://github.com/lincot/unchecked-std/blob/efe9c0222412467619b93513a7e759201d24eec8/README.md) |

## Verdict

In the README's one example, building "Hello, Rust!" took 9.98 ns with the unchecked pushes against 14.57 ns with std's push_str/push into a pre-sized String (about 1.46x) and 30.56 ns with format! (about 3.1x) (ratios derived from page data). Each iteration includes the heap allocation, so the 4.6 ns saved per string is the removed capacity checks and growth paths. This is a single 12-byte micro-benchmark with no hardware or compiler stated; in larger code LLVM can sometimes prove capacity itself, and the methods are unsafe (checked only by debug assertions).

**Why tier C:** First-party; the libtest bench is public and short, but hardware and toolchain are not stated and only one tiny workload is shown.

## Use it when

- Hot string or buffer building where capacity is computed up front and profiling shows the checks matter

## Skip it when

- Ordinary code: a wrong capacity is undefined behaviour in release builds
- When LLVM already elides the checks (check the assembly first)

## How it is fast

Writes into spare capacity and bumps the length without the capacity check and reallocation branch; extend_from_slice_unchecked tells LLVM the branch is unreachable, confirmed by a codegen test.

## What it costs

- Safety moves to the caller

## Problems with the evidence

- One 12-byte micro-benchmark
- No hardware or toolchain stated
- Unsafe API; only debug builds assert

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> Common Rust standard library methods with capacity and bounds checks removed to improve performance.
>
> — [github.com/lincot/unchecked-std/blob/efe9c0222412467619b93513a7e759…](https://github.com/lincot/unchecked-std/blob/efe9c0222412467619b93513a7e759201d24eec8/README.md)

> test bench_hello_format    ... bench:          30.56 ns/iter (+/- 0.30) test bench_hello_checked   ... bench:          14.57 ns/iter (+/- 0.44) test bench_hello_unchecked ... bench:           9.98 ns/iter (+/- 0.22)
>
> — [github.com/lincot/unchecked-std/blob/efe9c0222412467619b93513a7e759…](https://github.com/lincot/unchecked-std/blob/efe9c0222412467619b93513a7e759201d24eec8/README.md)

> let mut s = String::with_capacity("Hello, !".len() + name.len());     s.push_str("Hello, ");     s.push_str(name);     s.push('!');
>
> — [github.com/lincot/unchecked-std/blob/efe9c0222412467619b93513a7e759…](https://github.com/lincot/unchecked-std/blob/efe9c0222412467619b93513a7e759201d24eec8/README.md)

> bencher.iter(|| hello_unchecked(black_box("Rust")));
>
> — [github.com/lincot/unchecked-std/blob/efe9c0222412467619b93513a7e759…](https://github.com/lincot/unchecked-std/blob/efe9c0222412467619b93513a7e759201d24eec8/benches/bench.rs)

> For safety, assertions are enabled in debug builds.
>
> — [github.com/lincot/unchecked-std/blob/efe9c0222412467619b93513a7e759…](https://github.com/lincot/unchecked-std/blob/efe9c0222412467619b93513a7e759201d24eec8/README.md)

</details>
