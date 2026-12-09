# combo_vec (ComboVec stack array with heap overflow)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Small vectors and strings](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Inline-array vector with a Vec for overflow, usable in const contexts; one first-party push benchmark has it 2.1x faster than SmallVec.

| | |
|---|---|
| **Beats** | SmallVec 1.11 (with the union, const_new and const_generics features) with the same 2048-element inline capacity; ArrayVec alongside for the fixed-capacity ReArr |
| **Claimed result** | Pushing 2048 (pre-allocated) elements: ComboVec 4.54 µs vs SmallVec 9.33 µs, described as almost a 54% performance increase; ReArr 4.07 µs vs ArrayVec 4.00 µs. ComboVec is about 2.1x faster than SmallVec here (derived from page data). |
| **Workload** | criterion loop that copies an empty const container with inline capacity 2048 and pushes 2048 i32 values through black_box; no element spills to the heap |
| **Metric** | time |
| **Toolchain** | criterion; release profile with LTO, one codegen unit and panic=abort (rustc version not stated) |
| **Measured** | 2023-11 |
| **Last commit** | 2025-06-01 |
| **Platforms** | Any Rust target; no_std (the alloc feature adds the heap-overflow ComboVec) |
| **Install** | cargo add combo_vec |
| **Links** | [repository](https://github.com/VirxEC/combo_vec) · [documentation](https://docs.rs/combo_vec) · [benchmark](https://github.com/VirxEC/combo_vec/blob/89a49d9d9b9f14b1c0d92fd47e6bd477aeaa505a/README.md) |

## Verdict

The single published number is a criterion push loop: 2048 pushes into a ComboVec<i32, 2048> took 4.54 µs against 9.33 µs for SmallVec<[i32; 2048]>, about 2.1x faster (derived from page data; the README calls it almost a 54% performance increase). It is one microbenchmark from 2023 with no hardware or rustc version, both containers stay inline the whole time, and its fixed-capacity sibling ReArr only ties ArrayVec.

**Why tier C:** First-party; the criterion benchmark is in the repository, but the README gives no CPU, OS or rustc version, and git history dates the numbers to version 0.6.0 in November 2023.

## Use it when

- You need a vector that is almost always under a known size, built in const contexts, for element types without Default, Copy or Clone
- You want no unsafe code: the crate sets unsafe_code = "forbid" in its lints

## Skip it when

- Memory per slot matters: the inline storage is [Option<T>; N], so types without a niche, such as i32, take twice the space
- The workload spills past the inline capacity, which was not benchmarked
- You only need a fixed capacity: ReArr ties ArrayVec (4.07 vs 4.00 µs)

## How it is fast

ComboVec is a ReArr (an array of Option<T> plus a length) followed by a plain Vec for anything past N, so a push below capacity is a length check and a store into the inline array, with no inline-or-heap tag to branch on as in SmallVec. Empty containers can be built at compile time and copied, instead of being constructed at run time.

## What it costs

- Inline slots are Option<T>, which can double the footprint and adds a tag check on reads
- Elements past N live in a separate Vec, so the contents are not one contiguous slice

## Problems with the evidence

- One microbenchmark, one element type and one capacity; reads, iteration and spilled cases were not published
- No hardware or rustc version; the numbers date from late 2023 and SmallVec 1.x
- "Almost a 54% performance increase" does not match the figures, which show the time cut by about half (2.1x)

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-08</summary>

> In a test of pushing 2048 (pre-allocated) elements, almost a 54% performance increase is shown:  - `ComboVec`: 4.54 µs - `SmallVec`: 9.33 µs
>
> — [github.com/VirxEC/combo_vec/blob/89a49d9d9b9f14b1c0d92fd47e6bd477ae…](https://github.com/VirxEC/combo_vec/blob/89a49d9d9b9f14b1c0d92fd47e6bd477aeaa505a/README.md)

> In a test of pushing 2048 (pre-allocated) elements, it ties for performance with `ArrayVec`:  - `ReArr`: 4.07 µs - `ArrayVec`: 4.00 µs
>
> — [github.com/VirxEC/combo_vec/blob/89a49d9d9b9f14b1c0d92fd47e6bd477ae…](https://github.com/VirxEC/combo_vec/blob/89a49d9d9b9f14b1c0d92fd47e6bd477aeaa505a/README.md)

> This works by allocating an array of `T` on the stack, and then using a Vec on the heap for overflow.
>
> — [github.com/VirxEC/combo_vec/blob/89a49d9d9b9f14b1c0d92fd47e6bd477ae…](https://github.com/VirxEC/combo_vec/blob/89a49d9d9b9f14b1c0d92fd47e6bd477aeaa505a/README.md)

> const SMALL_VEC: SmallVec<[i32; 2048]> = SmallVec::new_const();             let mut my_arr = SMALL_VEC;             for i in 0..2048 {                 black_box(&mut my_arr).push(black_box(i));             }
>
> — [github.com/VirxEC/combo_vec/blob/89a49d9d9b9f14b1c0d92fd47e6bd477ae…](https://github.com/VirxEC/combo_vec/blob/89a49d9d9b9f14b1c0d92fd47e6bd477aeaa505a/benches/bench.rs)

> pub(crate) arr: [Option<T>; N],
>
> — [github.com/VirxEC/combo_vec/blob/89a49d9d9b9f14b1c0d92fd47e6bd477ae…](https://github.com/VirxEC/combo_vec/blob/89a49d9d9b9f14b1c0d92fd47e6bd477aeaa505a/src/re_arr.rs)

> smallvec = { version = "1.11.2", features = [     "const_new",     "const_generics",     "union", ] }
>
> — [github.com/VirxEC/combo_vec/blob/89a49d9d9b9f14b1c0d92fd47e6bd477ae…](https://github.com/VirxEC/combo_vec/blob/89a49d9d9b9f14b1c0d92fd47e6bd477aeaa505a/Cargo.toml)

</details>
