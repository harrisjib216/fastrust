# enum_dispatch (trait objects to enums)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Dynamic dispatch](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟡 stale

> Proc macro that turns a trait object into an enum of its implementors; 12x faster than Box<dyn> in its README, but only on methods that return a constant.

| | |
|---|---|
| **Beats** | Box<dyn Trait> and &dyn Trait trait objects called through a vtable |
| **Claimed result** | Calling a method on each of 1024 trait objects of randomly chosen types, one million calls per iteration: Box<dyn> 5,900,191 ns/iter, &dyn 5,658,461 ns/iter, enum_dispatch 479,630 ns/iter. The README says up to 10x. Ratios: 12.3x over Box<dyn> and 11.8x over &dyn (derived from page data). |
| **Workload** | A Vec of 1024 objects, each randomly Zero or One, whose trait method returns the constant 0 or 1; the loop calls the method one million times and passes the result to black_box |
| **Metric** | time |
| **Toolchain** | Nightly rustc with #[bench] (2018; version not stated) |
| **Measured** | 2018-12 |
| **Last commit** | 2024-03-28 |
| **Platforms** | Any Rust target (proc macro) |
| **Install** | cargo add enum_dispatch |
| **Links** | [repository](https://gitlab.com/antonok/enum_dispatch) · [documentation](https://docs.rs/enum_dispatch) · [benchmark](https://gitlab.com/antonok/enum_dispatch/-/raw/c20b482de9bcfd320ff5d0ad6a69e8c379094d9f/README.md) |

## Verdict

The README's numbers do show more than 10x (5,900,191 vs 479,630 ns/iter, 12.3x over Box<dyn>), but the methods benchmarked just return a constant 0 or 1, so the enum version inlines to almost nothing while the vtable call cannot. That is the best case; methods that do real work will see far less, and the run is a 2018 nightly #[bench] with no hardware stated.

**Why tier C:** First-party; the bench code is in the repository, but the numbers are from 2018 with no hardware, OS or rustc version, and the workload is a trivial method.

## Use it when

- A closed set of implementors, known at compile time, called in a hot loop with small method bodies

## Skip it when

- The set of types is open (plugins, types from other crates added later): trait objects are the only option
- Method bodies are large, so call overhead is a small share of the time (not measured)
- Variants differ greatly in size: the enum is as large as its largest variant

## How it is fast

The macro generates an enum with one variant per implementor and implements the trait on it with a match that calls each variant's method directly. That replaces an indirect vtable call with a branch, lets the compiler inline the method bodies, and stores the values inline in the enum instead of behind a Box.

## What it costs

- Every implementor must be listed in the enum; adding a type means editing it
- The trait and the enum are linked by matching attribute names across separate macro invocations; a missing or mistyped linking attribute silently generates no impls, which the README says the macro cannot warn about

## Problems with the evidence

- The benchmarked methods return a constant, the case where inlining helps most
- 2018 numbers from nightly #[bench] with no hardware or rustc version
- The README's text says up to 10x while its table shows 12.3x; neither is a typical figure
- Independently, Raphael Taylor-Davies (an arrow-rs maintainer, unaffiliated with enum_dispatch) benchmarked hand-written enum dispatch against dyn trait dispatch with Criterion in January 2024 on per-value columnar encoding and summing loops and found little difference: 1.2804 ms vs 1.3526 ms for mixed encoding (about 5%), and the enum version was slower on one test; that is the same technique enum_dispatch generates, not the crate itself, and no hardware is stated.

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-10</summary>

> `enum_dispatch` transforms your trait objects into concrete compound types, increasing their method call speed up to 10x.
>
> — [gitlab.com/antonok/enum_dispatch/-/raw/c20b482de9bcfd320ff5d0ad6a69…](https://gitlab.com/antonok/enum_dispatch/-/raw/c20b482de9bcfd320ff5d0ad6a69e8c379094d9f/README.md)

> They compare the speed of repeatedly accessing method calls on a `Vec` of 1024 trait objects of randomized concrete types using either `Box`ed trait objects, `&` referenced trait objects, or `enum_dispatch`ed enum types.
>
> — [gitlab.com/antonok/enum_dispatch/-/raw/c20b482de9bcfd320ff5d0ad6a69…](https://gitlab.com/antonok/enum_dispatch/-/raw/c20b482de9bcfd320ff5d0ad6a69e8c379094d9f/README.md)

> test benches::boxdyn_homogeneous_vec       ... bench:   5,900,191 ns/iter (+/- 95,169) test benches::refdyn_homogeneous_vec       ... bench:   5,658,461 ns/iter (+/- 137,128) test benches::enumdispatch_homogeneous_vec ... bench:     479,630 ns/iter (+/- 3,531)
>
> — [gitlab.com/antonok/enum_dispatch/-/raw/c20b482de9bcfd320ff5d0ad6a69…](https://gitlab.com/antonok/enum_dispatch/-/raw/c20b482de9bcfd320ff5d0ad6a69e8c379094d9f/README.md)

> test::black_box(dispatches[i % VEC_SIZE].return_value());
>
> — [gitlab.com/antonok/enum_dispatch/-/raw/c20b482de9bcfd320ff5d0ad6a69…](https://gitlab.com/antonok/enum_dispatch/-/raw/c20b482de9bcfd320ff5d0ad6a69e8c379094d9f/benches/homogeneous-vec.rs)

> const ITERATIONS: usize = 1000000;     const VEC_SIZE: usize = 1024;
>
> — [gitlab.com/antonok/enum_dispatch/-/raw/c20b482de9bcfd320ff5d0ad6a69…](https://gitlab.com/antonok/enum_dispatch/-/raw/c20b482de9bcfd320ff5d0ad6a69e8c379094d9f/benches/homogeneous-vec.rs)

> fn return_value(&self) -> usize {         0     }
>
> — [gitlab.com/antonok/enum_dispatch/-/raw/c20b482de9bcfd320ff5d0ad6a69…](https://gitlab.com/antonok/enum_dispatch/-/raw/c20b482de9bcfd320ff5d0ad6a69e8c379094d9f/benches/common_structs/zero.rs)

> In particular a common problem that arises is converting between columnar and row-oriented data representations
>
> — [github.com/tustvold/enum-trait/blob/978fe5b0ff40092ac19778858bb4805…](https://github.com/tustvold/enum-trait/blob/978fe5b0ff40092ac19778858bb4805147da22c9/README.md)

> The results would indicate even for extremely dispatch heavy workloads, there is relatively little performance difference between the two approaches
>
> — [github.com/tustvold/enum-trait/blob/978fe5b0ff40092ac19778858bb4805…](https://github.com/tustvold/enum-trait/blob/978fe5b0ff40092ac19778858bb4805147da22c9/README.md)

> encode_mixed_dyn        time:   [1.3516 ms 1.3526 ms 1.3538 ms]
>
> — [github.com/tustvold/enum-trait/blob/978fe5b0ff40092ac19778858bb4805…](https://github.com/tustvold/enum-trait/blob/978fe5b0ff40092ac19778858bb4805147da22c9/README.md)

> encode_mixed_enum       time:   [1.2799 ms 1.2804 ms 1.2809 ms]
>
> — [github.com/tustvold/enum-trait/blob/978fe5b0ff40092ac19778858bb4805…](https://github.com/tustvold/enum-trait/blob/978fe5b0ff40092ac19778858bb4805147da22c9/README.md)

</details>
