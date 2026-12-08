# beef (compact Cow)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Small vectors and strings](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🔴 abandoned

> Cow replacement whose 2-word lean::Cow halves the size of 2020's std Cow<str> and creates borrowed values 1.8x faster; the 3-word Cow now matches std's size.

| | |
|---|---|
| **Beats** | std::borrow::Cow<str> as it was in 2020 (4 words, before Rust 1.71) |
| **Claimed result** | Per iteration over the words of one paragraph: as_ref 57 ns (beef::Cow) and 50 ns (lean::Cow) vs 70 ns for std::borrow::Cow; creating borrowed values 135 ns and 77 ns vs 142 ns; creating a mix of owned and borrowed values 659 ns and 594 ns vs 663 ns. Ratios derived from page data: about 1.2x to 1.4x for as_ref, 1.8x for lean::Cow creation, none for beef::Cow with owned values. |
| **Workload** | Splitting one English paragraph into words and collecting them into a Vec of Cow<str> (all borrowed, or every word whose length is a multiple of 4 owned), and iterating that Vec calling as_ref. |
| **Metric** | time (ns per iteration) |
| **Toolchain** | nightly rustc (2020, version not stated), cargo bench with opt-level 3, fat LTO and codegen-units = 1 |
| **Measured** | 2020-03 |
| **Last commit** | 2023-04-13 |
| **Platforms** | All Rust targets, no_std with alloc; lean::Cow is 2 words only on 64-bit targets and falls back to the 3-word Cow elsewhere |
| **Install** | cargo add beef |
| **Links** | [repository](https://github.com/maciejhirsz/beef) · [documentation](https://docs.rs/beef) · [benchmark](https://github.com/maciejhirsz/beef/blob/1cc0a4a944b9ed01b190560cd02fd6bdc5a0f9e6/README.md) |

## Verdict

The 2020 nightly numbers show beef::Cow reading a &str in 57 ns against 70 ns for std's Cow and the 2-word lean::Cow creating borrowed values in 77 ns against 142 ns, but building a mixed set was 659 ns against 663 ns. The size argument behind the 3-word Cow has since lapsed: from Rust 1.71 (July 2023) std's Cow<str> is the size of a String, so only lean::Cow is still smaller.

**Why tier C:** First-party libtest benchmarks in the repository with the bench profile stated, but no hardware or nightly version, run once in 2020.

## Use it when

- Large collections of mostly borrowed strings or slices on 64-bit targets, where lean::Cow's 16 bytes against 24 for std's Cow<str> cuts memory and copying
- Hot loops that only read through Cow values, if a current benchmark confirms the as_ref gap

## Skip it when

- You chose it for size and use the 3-word beef::Cow: std's Cow<str> has been the same 3 words since Rust 1.71
- Owned strings longer than 4 GiB may reach lean::Cow, which panics when capacity does not fit in 32 bits
- You need a maintained crate: no commit since April 2023

## How it is fast

beef::Cow is a pointer, a length and a capacity, with capacity 0 meaning borrowed, so there is no enum tag; lean::Cow packs 32-bit length and capacity into one word. Reading the value needs no branch on a tag, and the smaller value means less to write when building collections of them.

## What it costs

- Uses unsafe code to rebuild slices and owned values from raw parts
- Not a drop-in for std's Cow: values are built with Cow::borrowed and Cow::owned, and only str and slices are supported
- lean::Cow limits length and capacity to u32::MAX

## Problems with the evidence

- Measured in March 2020 on an unnamed nightly toolchain and machine; the README itself calls these microbenchmarks flaky
- Rust 1.71 changed enum niche placement, and rustc's own test suite now asserts that Cow<'static, str> is the size of String, so the README's 4-word std Cow (and the doctest in lib.rs that asserts it) is out of date
- std's Cow<str> still decides between borrowed and owned on every read, so the as_ref gap may survive, but no one has re-measured it against a current std
- The README text says the 3-word Cow is slower than std at creating owned variants; the only mixed benchmark put them level

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-08</summary>

> Faster, more compact implementation of `Cow`.
>
> — [github.com/maciejhirsz/beef/blob/1cc0a4a944b9ed01b190560cd02fd6bdc5…](https://github.com/maciejhirsz/beef/blob/1cc0a4a944b9ed01b190560cd02fd6bdc5a0f9e6/README.md)

> Microbenchmarking obtaining a `&str` reference is rather flaky and you can have widely different results.
>
> — [github.com/maciejhirsz/beef/blob/1cc0a4a944b9ed01b190560cd02fd6bdc5…](https://github.com/maciejhirsz/beef/blob/1cc0a4a944b9ed01b190560cd02fd6bdc5a0f9e6/README.md)

> The 3-word `beef::Cow` is faster at creating borrowed variants, but slower at creating owned variants than `std::borrow::Cow`.
>
> — [github.com/maciejhirsz/beef/blob/1cc0a4a944b9ed01b190560cd02fd6bdc5…](https://github.com/maciejhirsz/beef/blob/1cc0a4a944b9ed01b190560cd02fd6bdc5a0f9e6/README.md)

> test beef_as_ref            ... bench:          57 ns/iter (+/- 15) test beef_create            ... bench:         135 ns/iter (+/- 5) test beef_create_mixed      ... bench:         659 ns/iter (+/- 52) test lean_beef_as_ref       ... bench:          50 ns/iter (+/- 2) test lean_beef_create       ... bench:          77 ns/iter (+/- 3) test lean_beef_create_mixed ... bench:         594 ns/iter (+/-…
>
> — [github.com/maciejhirsz/beef/blob/1cc0a4a944b9ed01b190560cd02fd6bdc5…](https://github.com/maciejhirsz/beef/blob/1cc0a4a944b9ed01b190560cd02fd6bdc5a0f9e6/README.md)

> assert_eq!(size_of::<std::borrow::Cow<str>>(), 4 * WORD);
>
> — [github.com/maciejhirsz/beef/blob/1cc0a4a944b9ed01b190560cd02fd6bdc5…](https://github.com/maciejhirsz/beef/blob/1cc0a4a944b9ed01b190560cd02fd6bdc5a0f9e6/README.md)

> lto = 'fat'
>
> — [github.com/maciejhirsz/beef/blob/1cc0a4a944b9ed01b190560cd02fd6bdc5…](https://github.com/maciejhirsz/beef/blob/1cc0a4a944b9ed01b190560cd02fd6bdc5a0f9e6/Cargo.toml)

> codegen-units = 1
>
> — [github.com/maciejhirsz/beef/blob/1cc0a4a944b9ed01b190560cd02fd6bdc5…](https://github.com/maciejhirsz/beef/blob/1cc0a4a944b9ed01b190560cd02fd6bdc5a0f9e6/Cargo.toml)

> //! assert_eq!(size_of::<std::borrow::Cow<str>>(), 4 * WORD);
>
> — [github.com/maciejhirsz/beef/blob/1cc0a4a944b9ed01b190560cd02fd6bdc5…](https://github.com/maciejhirsz/beef/blob/1cc0a4a944b9ed01b190560cd02fd6bdc5a0f9e6/src/lib.rs)

> will panic if capacity is larger than `u32::max_size()`
>
> — [github.com/maciejhirsz/beef/blob/1cc0a4a944b9ed01b190560cd02fd6bdc5…](https://github.com/maciejhirsz/beef/blob/1cc0a4a944b9ed01b190560cd02fd6bdc5a0f9e6/src/lean.rs)

> assert_eq!(size_of::<Cow<'static, str>>(), size_of::<String>());
>
> — [github.com/rust-lang/rust/blob/8ede3aae28fe6e4d52b38157d7bfe0d3bcee…](https://github.com/rust-lang/rust/blob/8ede3aae28fe6e4d52b38157d7bfe0d3bceef225/tests/ui/structs-enums/type-sizes.rs)

> Version 1.71.0 (2023-07-13)
>
> — [github.com/rust-lang/rust/blob/8ede3aae28fe6e4d52b38157d7bfe0d3bcee…](https://github.com/rust-lang/rust/blob/8ede3aae28fe6e4d52b38157d7bfe0d3bceef225/RELEASES.md)

> Improve niche placement by trying two strategies and picking the better result.
>
> — [github.com/rust-lang/rust/blob/8ede3aae28fe6e4d52b38157d7bfe0d3bcee…](https://github.com/rust-lang/rust/blob/8ede3aae28fe6e4d52b38157d7bfe0d3bceef225/RELEASES.md)

</details>
