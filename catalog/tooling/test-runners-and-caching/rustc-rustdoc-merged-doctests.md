# Merged doctests in the Rust 2024 edition (Rust 1.85)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Test runners and build caching](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Ships with Rust · `Rust` · 🟢 active

> Since Rust 1.85, rustdoc builds a 2024-edition crate's doctests into one executable instead of one per example, cutting doctest time 3x to 39x in its author's runs.

| | |
|---|---|
| **Beats** | cargo test's doctest pass (rustdoc --test) before the 2024 edition, which compiled every documentation example as its own executable |
| **Claimed result** | Doctest time before vs with merged doctests: sysinfo 4.6s vs 1.11s, geos 3.95s vs 0.45s, core 54.08s vs 13.5s (12.6s of it doctests that still run standalone), std 12s vs 3.56s, jiff 4min39 vs 7.2s; about 3.4x to 39x (ratios derived from page data). Before merging, core's doctests spent 775.204s compiling and 15.487s running |
| **Workload** | The doctest pass of cargo test on five crates (sysinfo, geos, jiff, and Rust's own core and std), before and after rustdoc merged compatible doctests into one executable; the post does not say whether the times are wall time or how many runs were taken |
| **Metric** | time |
| **Toolchain** | nightly rustdoc with the merged-doctests implementation (August 2024), crates on the 2024 edition |
| **Measured** | 2024-08 |
| **Platforms** | All targets; only crates whose edition is 2024 or later |
| **Install** | Automatic for crates with edition = "2024" since Rust 1.85.0; mark examples that must stay separate with ```standalone_crate |
| **Links** | [documentation](https://doc.rust-lang.org/edition-guide/rust-2024/rustdoc-doctests.html) · [benchmark](https://blog.guillaume-gomez.fr/articles/2024-08-17+Doctests+-+How+were+they+improved%3F) |

## Verdict

The rustdoc developer who implemented it measured doctest time falling from 4.6 s to 1.11 s on sysinfo, 54.08 s to 13.5 s on core, 12 s to 3.56 s on std and 4 min 39 s to 7.2 s on jiff, because compiling one executable per example had been 98% of core's doctest time. It became the default for 2024-edition crates in Rust 1.85.0 (2025-02-20), so any crate on that edition already has it.

**Why tier B:** A rustdoc developer measuring his own change on five named crates, including Rust's core and std; one run each, with no hardware, core count or cache state stated.

## Use it when

- Crates with many doctests: it is automatic once the crate is on edition 2024
- CI jobs where the doctest pass dominates cargo test time

## Skip it when

- Crates on editions 2015 to 2021: rustdoc merges only when the whole crate is on 2024, and an edition2024 tag on single examples doesn't count
- Examples that depend on being their own crate, such as checks of std::panic::Location line numbers: mark them standalone_crate

## How it is fast

Before the 2024 edition, rustdoc wrapped each code block in its own main and invoked the compiler once per example, so compilation dominated: core's doctests spent 775 s compiling and 15 s running. Now compatible examples become functions in one generated crate that is compiled once, and the resulting binary re-runs itself once per test so each example still gets its own process. Examples that cannot be merged (compile_fail, crate-level attributes, $crate macros, standalone_crate) are compiled one by one as before.

## What it costs

- If any merged doctest fails to compile, rustdoc falls back to compiling every doctest on its own, so a broken example costs the old time
- Unmergeable doctests run in a separate pass after the merged ones, which changes the test output
- The rare example that relies on being alone in its crate needs a standalone_crate tag

## Problems with the evidence

- One run per crate in a blog post by the developer who implemented it; hardware, core count and cache state are not stated
- The rustdoc book lists core's doctests at 102 s of wall time before merging, against 54.08 s in the post's table, so the before times come from different runs or machines
- Measured on the August 2024 nightly; Rust 1.85.1 shipped a fix to the doctest-merging feature a month after it became stable
- Doctests that cannot be merged still cost a compile each: 12.6 s of core's remaining 13.5 s is standalone doctests

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-05</summary>

> sysinfo 4.6s 1.11s
>
> — [blog.guillaume-gomez.fr/articles/2024-08-17+Doctests+-+How+were+the…](https://blog.guillaume-gomez.fr/articles/2024-08-17+Doctests+-+How+were+they+improved%3F)

> geos 3.95s 0.45s
>
> — [blog.guillaume-gomez.fr/articles/2024-08-17+Doctests+-+How+were+the…](https://blog.guillaume-gomez.fr/articles/2024-08-17+Doctests+-+How+were+they+improved%3F)

> core 54.08s 13.5s (merged: 0.9s, standalone: 12.6s)
>
> — [blog.guillaume-gomez.fr/articles/2024-08-17+Doctests+-+How+were+the…](https://blog.guillaume-gomez.fr/articles/2024-08-17+Doctests+-+How+were+they+improved%3F)

> std 12s 3.56s (merged: 2.1s, standalone: 1.46s)
>
> — [blog.guillaume-gomez.fr/articles/2024-08-17+Doctests+-+How+were+the…](https://blog.guillaume-gomez.fr/articles/2024-08-17+Doctests+-+How+were+they+improved%3F)

> jiff 4min39 7.2s
>
> — [blog.guillaume-gomez.fr/articles/2024-08-17+Doctests+-+How+were+the…](https://blog.guillaume-gomez.fr/articles/2024-08-17+Doctests+-+How+were+they+improved%3F)

> total compile time: 775.204s total runtime: 15.487s
>
> — [blog.guillaume-gomez.fr/articles/2024-08-17+Doctests+-+How+were+the…](https://blog.guillaume-gomez.fr/articles/2024-08-17+Doctests+-+How+were+they+improved%3F)

> So out of a total of 790 seconds, only 15 seconds are actually used for runtime (less than 2%!). 98% of the time is lost in compilation.
>
> — [blog.guillaume-gomez.fr/articles/2024-08-17+Doctests+-+How+were+the…](https://blog.guillaume-gomez.fr/articles/2024-08-17+Doctests+-+How+were+they+improved%3F)

> We cannot guess which doctest failed compilation, so in this case we revert to the previous behaviour and compile each doctest on its own
>
> — [blog.guillaume-gomez.fr/articles/2024-08-17+Doctests+-+How+were+the…](https://blog.guillaume-gomez.fr/articles/2024-08-17+Doctests+-+How+were+they+improved%3F)

> It's because there are now different doctests passes where doctests which cannot be merged with others are run at the end.
>
> — [blog.guillaume-gomez.fr/articles/2024-08-17+Doctests+-+How+were+the…](https://blog.guillaume-gomez.fr/articles/2024-08-17+Doctests+-+How+were+they+improved%3F)

> Rust core library: wall-time duration: 102s total compile time: 775.204s
>
> — [doc.rust-lang.org/rustdoc/write-documentation/documentation-tests.html](https://doc.rust-lang.org/rustdoc/write-documentation/documentation-tests.html)

> Starting with the 2024 Edition, rustdoc will attempt to combine documentation tests into a single binary, significantly reducing the overhead for compiling doctests.
>
> — [doc.rust-lang.org/edition-guide/rust-2024/rustdoc-doctests.html](https://doc.rust-lang.org/edition-guide/rust-2024/rustdoc-doctests.html)

> Note that rustdoc will only combine tests if the entire crate is Edition 2024 or greater. Using the edition2024 tag in older editions will not result in those tests being combined.
>
> — [doc.rust-lang.org/edition-guide/rust-2024/rustdoc-doctests.html](https://doc.rust-lang.org/edition-guide/rust-2024/rustdoc-doctests.html)

> you can add the standalone_crate language tag to indicate that the example should be built as a separate executable.
>
> — [doc.rust-lang.org/edition-guide/rust-2024/rustdoc-doctests.html](https://doc.rust-lang.org/edition-guide/rust-2024/rustdoc-doctests.html)

> Rustdoc combined tests — Doctests are now combined into a single executable, significantly improving performance.
>
> — [blog.rust-lang.org/2025/02/20/Rust-1.85.0/](https://blog.rust-lang.org/2025/02/20/Rust-1.85.0/)

> [Fix the doctest-merging feature of the 2024 Edition.](https://github.com/rust-lang/rust/pull/137899/)
>
> — [github.com/rust-lang/rust/blob/30119d71a057502ea1764176bd2c104679e8…](https://github.com/rust-lang/rust/blob/30119d71a057502ea1764176bd2c104679e80f2f/RELEASES.md)

</details>
