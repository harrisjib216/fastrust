# The next-generation trait solver (-Znext-solver, default on nightly since August 2026)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Compile times](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Ships with Rust · `Rust` · 🟢 active

> Rewrite of rustc's trait solver, default on nightly: most crates compile in about the same time as with the old solver, a few trait-heavy ones much faster, and some still slower.

| | |
|---|---|
| **Beats** | rustc's existing trait solver, which stable Rust still uses for type checking (the new one handles only coherence since Rust 1.84 and orphan checking since 1.100) |
| **Claimed result** | Claim: the datafusion crate compiles more than 8x faster now; nearly all crates in the top 20k had effectively the same performance with both implementations. Measured: enabling -Znext-solver by default on nightly, +0.6% mean instructions over 124 primary rustc-perf benchmarks (range 0.2% to 1.5%, 0 improved), secondary benchmarks -2.5% on 27; a later fix cut memory use 75% when compiling bevy_render. Per-crate ratios to the old solver (from a sample of 1 000 of the 20 000 most downloaded crates): more than 900 of the 1 000 between 0.8 and 1.2x; 24 (down from 42) between 1.5x and 4x slower; typenum-1.20.1 2.1x slower; nacl-0.5.3 4.5x slower down to 1.7x; nom-8.0.0 6.2x down to 1.6x; astrology-3.0.3 from 4.1x slower to 20% faster; datafusion-0.5.3 almost 4x faster. |
| **Workload** | rustc-perf's compile-time suite (real-world crates in check, debug, opt and doc builds) at the merge that made -Znext-solver the nightly default, against its parent; and Rémy Rakic's crater-like run compiling the 20,000 most downloaded crates with both solvers, followed from the end of May to mid-August 2026 on a 1,000-crate sample. |
| **Metric** | instructions:u per compilation; compile-time ratio new/old solver per crate |
| **OS** | Linux (x86_64) |
| **Toolchain** | rustc nightly, May-August 2026 (the crate sample's latest points from nightly-2026-08-16), with and without -Znext-solver; the triage notes the PGO profile was trained with the next solver disabled |
| **Measured** | 2026-08 |
| **Platforms** | All rustc targets; nightly only for type checking |
| **Install** | Default on nightly since PR #160619 (August 2026); -Znext-solver=no to opt out, or -Znext-solver on older nightlies. On stable it covers coherence (1.84) and orphan checking (1.100) only. |
| **Links** | [repository](https://github.com/rust-lang/trait-system-refactor-initiative) · [documentation](https://blog.rust-lang.org/2026/08/21/enabling-next-solver-on-nightly/) · [benchmark](https://donsz.nl/blog/new-solver-performance) |

## Verdict

The announcement says the datafusion crate compiles more than 8x faster and expects nearly all crates to benefit in the long term, but today it is a correctness rewrite that is roughly as fast as the old solver, not a speedup. Turning it on by default on nightly cost 0.6% more instructions on average and improved none of 124 primary rustc-perf benchmarks. In a 1,000-crate sample from the top 20,000 crates, more than 900 were between 0.8x and 1.2x the old solver's time and 24 were still 1.5x to 4x slower; a few outliers got faster, and the companion post puts datafusion at almost 4x faster rather than 8x, naming version 0.5.3, which crates.io does not list (the 0.5 line dates from December 2018 to January 2019).

**Why tier C:** All numbers come from the Rust project measuring its own change: the rustc-perf triage table (instruction counts, public suite, hardware not stated) and a crates.io-wide comparison whose results are published as plots plus a few per-crate figures in text.

## Use it when

- A trait-heavy crate (type-level computation, deep generic stacks) is pathologically slow under the old solver: test it on nightly, where the new solver is already the default
- You want to surface new-solver regressions in your code before stabilization

## Skip it when

- You are on stable: there is no switch, and it only runs for coherence and orphan checking
- Your build time matters on nightly and your crates are in the slower tail (typenum and nom were still 1.6x to 2.1x slower in August 2026); opt out with -Znext-solver=no

## How it is fast

The new solver answers trait and normalization goals through canonicalized queries with a global cache, so repeated goals in trait-heavy code are solved once; jana's post describes stripping opaque types from queries to raise cache hit rates, and algorithmic fixes for cases that used to be exponential. Those changes make some type-level-heavy crates far faster, but for typical code the extra canonicalization work roughly cancels the cache gains, and the project's stated goal is correctness and unblocking features, not speed.

## What it costs

- New solver behavior can accept or reject code differently from the old one while it is nightly-only

## Problems with the evidence

- The 8x datafusion figure appears in the announcement without a version; the companion post says almost 4x and names datafusion 0.5.3, a version crates.io does not have (0.5.0 to 0.5.2 were released December 2018 to January 2019), so which build was measured is unclear
- The crate-sample results are mainly in log-scale plots; the text gives only counts and a handful of named crates, and the sample was biased toward outliers
- The nightly-default comparison used a PGO profile trained with the old solver, so it may understate the new one
- Work on its performance was ongoing at the time of every measurement; the numbers are snapshots

## Evidence

<details>
<summary>22 quotes from the sources, checked 2026-12-08</summary>

> We are enabling it by default on nightly to surface any remaining issues and plan to stabilize it in the next months.
>
> — [blog.rust-lang.org/2026/08/21/enabling-next-solver-on-nightly/](https://blog.rust-lang.org/2026/08/21/enabling-next-solver-on-nightly/)

> There have been many cases where it performed quadratically or even exponentially slower than the old solver.
>
> — [blog.rust-lang.org/2026/08/21/enabling-next-solver-on-nightly/](https://blog.rust-lang.org/2026/08/21/enabling-next-solver-on-nightly/)

> Nearly all crates we tested in the top 20k had effectively the same performance with both implementations.
>
> — [blog.rust-lang.org/2026/08/21/enabling-next-solver-on-nightly/](https://blog.rust-lang.org/2026/08/21/enabling-next-solver-on-nightly/)

> While many of the crates that previously took more than twice as long to compile with the new solver are still slightly slower, our work has made a few of them actually compile faster than with the old solver.
>
> — [blog.rust-lang.org/2026/08/21/enabling-next-solver-on-nightly/](https://blog.rust-lang.org/2026/08/21/enabling-next-solver-on-nightly/)

> My expectation is that, in the long term, nearly all crates will benefit from the next-generation trait solver.
>
> — [blog.rust-lang.org/2026/08/21/enabling-next-solver-on-nightly/](https://blog.rust-lang.org/2026/08/21/enabling-next-solver-on-nightly/)

> the datafusion crate compiles more than 8x faster now.
>
> — [blog.rust-lang.org/2026/08/21/enabling-next-solver-on-nightly/](https://blog.rust-lang.org/2026/08/21/enabling-next-solver-on-nightly/)

> published: 2026-08-07
>
> — [donsz.nl/blog/new-solver-performance](https://donsz.nl/blog/new-solver-performance)

> rémy downloaded the 20 000 most downloaded crates from crates.io, and measured how much slower the new solver compiled it compared to the old solver.
>
> — [donsz.nl/blog/new-solver-performance](https://donsz.nl/blog/new-solver-performance)

> The density of crates between 1.5x and 4x slower has gone down significantly (from 42 to 24 of the 1 000 in this plot).
>
> — [donsz.nl/blog/new-solver-performance](https://donsz.nl/blog/new-solver-performance)

> of crates (more than 900 of the 1 000 in this plot) hover between 0.8 and 1.2x slower, and are roughly stable there.
>
> — [donsz.nl/blog/new-solver-performance](https://donsz.nl/blog/new-solver-performance)

> typenum-1.20.1 (consistently around 2.1x slower than the old solver).
>
> — [donsz.nl/blog/new-solver-performance](https://donsz.nl/blog/new-solver-performance)

> nacl-0.5.3 (which we brought from 4.5x slower to only 1.7x slower than the old solver).
>
> — [donsz.nl/blog/new-solver-performance](https://donsz.nl/blog/new-solver-performance)

> nom-8.0.0 which went from 6.2x slower to only 1.6x slower.
>
> — [donsz.nl/blog/new-solver-performance](https://donsz.nl/blog/new-solver-performance)

> datafusion-0.5.3 which is one of the crates that is almost 4x faster under the new solver
>
> — [donsz.nl/blog/new-solver-performance](https://donsz.nl/blog/new-solver-performance)

> astrology-3.0.3 is a crate that started at 4.1x slower, and over the past months went down to being 20% faster than the old solver.
>
> — [donsz.nl/blog/new-solver-performance](https://donsz.nl/blog/new-solver-performance)

> Enable `-Znext-solver` on nightly by default [#160619]
>
> — [github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc9…](https://github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc90bbc153499/triage/2026/2026-08-23.md)

> | Regressions ❌ <br /> (primary)    | 0.6%  | [0.2%, 1.5%]   | 124   | | Regressions ❌ <br /> (secondary)  | 0.5%  | [0.0%, 1.6%]   | 151   | | Improvements ✅ <br /> (primary)   | -     | -              | 0     | | Improvements ✅ <br /> (secondary) | -2.5% | [-8.1%, -0.3%] | 27    | | All ❌✅ (primary)                 | 0.6%  | [0.2%, 1.5%]   | 124   |
>
> — [github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc9…](https://github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc90bbc153499/triage/2026/2026-08-23.md)

> These results also don't include accurately trained PGO (we are profiling with the next solver *disabled* right now
>
> — [github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc9…](https://github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc90bbc153499/triage/2026/2026-08-23.md)

> including a 75% reduction in memory usage while compiling `bevy_render` with the next trait solver.
>
> — [github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc9…](https://github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc90bbc153499/triage/2026/2026-09-07.md)

> This week we changed our benchmarks to default to the next trait solver, which recently started its final road to stabilization.
>
> — [github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc9…](https://github.com/rust-lang/rustc-perf/blob/290a443c023ed2b601f79d67a3ffc90bbc153499/triage/2026/2026-12-07.md)

> - [The next-generation trait solver is now enabled for coherence, fixing multiple soundness issues](https://github.com/rust-lang/rust/pull/130654)
>
> — [github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2…](https://github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2e0e4/RELEASES.md)

> - [Enable next solver by default in orphanck](https://github.com/rust-lang/rust/pull/160668)
>
> — [github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2…](https://github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2e0e4/RELEASES.md)

</details>
