# Feldera (splitting generated Rust into ~1,100 crates for parallel compilation)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Compile times](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (generated) from a Java SQL-to-Rust compiler` · `MIT` · 🟢 active

> Feldera split its generated Rust into 1,106 crates so cargo can build them in parallel; release build of one program fell from 1617.77 s to 150.24 s on 64 cores.

| | |
|---|---|
| **Beats** | Compiling the same ~100k lines of generated Rust as one crate with a release-style cargo build (codegen-units at the default 16, thin local LTO), rustc 1.83 |
| **Claimed result** | One generated program (~100k lines): Rust compilation took 1617.77s as one crate ("around 25 minutes"; about 45 minutes on a customer's machine) and 150.24s after splitting into 1,106 crates (also reported as 2m10s and as 170s), on a 64-core, 128-thread machine. That is 10.8x from the logged times (derived from page data). Headline: 30 to 2 minutes; conclusion: "30–45 minutes now compiles in under 3 minutes". |
| **Workload** | Release build of the Rust code Feldera's SQL compiler generates for one large customer SQL program (about 100k lines), with external crate dependencies already cached |
| **Metric** | build time (wall clock of the Rust compilation step) |
| **Hardware** | 64-core / 128-thread machine (CPU model not stated); mold as linker |
| **OS** | Linux |
| **Toolchain** | rustc 1.83, release-style build with codegen-units 16 and thin local LTO |
| **Measured** | 2025-04 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Any platform cargo runs on; gains scale with core count |
| **Install** | A code-generation technique: emit one crate per independent unit (named by a hash of its code) plus a top-level crate that depends on them |
| **Links** | [repository](https://github.com/feldera/feldera) · [documentation](https://docs.feldera.com) · [benchmark](https://www.feldera.com/blog/cutting-down-rust-compile-times-from-30-to-2-minutes-with-one-thousand-crates) |

## Verdict

The roughly 10x cut is real on the authors' 64-core machine (manager logs show 1617.77 s before and 150.24 s after), but the headline's "30 to 2 minutes" rounds both ends in its favour: the same post gives 25 minutes before and 2m10s, 150.24 s and 170 s after. The technique only applies where code can be partitioned into independent crates, as Feldera's generated SQL operators can.

**Why tier C:** First-party blog post with rustc version, core count and build logs, but one pipeline, no CPU model and no public reproduction of the measured program.

## Use it when

- You generate large amounts of Rust (from SQL, schemas or DSLs) and can partition it into units with a clear dependency graph
- Release builds of one huge crate leave most cores idle on a many-core build machine

## Skip it when

- Hand-written code where splitting into hundreds of crates would hurt maintainability and cross-crate inlining
- Build machines with few cores, where there is less idle parallelism for separate crates to use

## How it is fast

rustc parallelizes poorly within one crate: the monolithic build kept one core busy for most of 25 minutes, and raising codegen-units to 256 did not help. Separate crates are separate rustc processes that cargo schedules across all cores, and naming each crate by a hash of its code lets unchanged operators reuse cached artifacts after small SQL edits.

## What it costs

- Many small crates repeat per-crate work (metadata, dependency resolution) that one crate amortizes
- Generic or inlined code across crate boundaries needs #[inline] or LTO to optimize as well as in one crate

## Problems with the evidence

- The after-time is given three ways in the same post (2m10s, 150.24 s in the log, 170 s), and the before-time as 25 minutes and 1617.77 s; the title's 30 and 2 minutes are rounded
- Measured on one SQL program and one 64-core machine; the authors note the 1,106-crate build is still about 7x slower than ideal parallel scaling
- Cross-crate boundaries can block inlining without LTO, so runtime performance of the split build was not compared in the post

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-09</summary>

> And yet… this one program was taking around 25 minutes to compile on my machine. Worse, on our customer’s setup it took about 45 minutes.
>
> — [feldera.com/blog/cutting-down-rust-compile-times-from-30-to-2-minut…](https://www.feldera.com/blog/cutting-down-rust-compile-times-from-30-to-2-minutes-with-one-thousand-crates)

> ( took 1617.77s ; source checksum: cbffcb959174 ; integrity checksum: 709a17251475 )
>
> — [feldera.com/blog/cutting-down-rust-compile-times-from-30-to-2-minut…](https://www.feldera.com/blog/cutting-down-rust-compile-times-from-30-to-2-minutes-with-one-thousand-crates)

> ( took 150.24s ; source checksum: 0336f3eb9dc1 ; integrity checksum: 6051bcde6674 )
>
> — [feldera.com/blog/cutting-down-rust-compile-times-from-30-to-2-minut…](https://www.feldera.com/blog/cutting-down-rust-compile-times-from-30-to-2-minutes-with-one-thousand-crates)

> The time to compile the rust program is down to 2m10s !
>
> — [feldera.com/blog/cutting-down-rust-compile-times-from-30-to-2-minut…](https://www.feldera.com/blog/cutting-down-rust-compile-times-from-30-to-2-minutes-with-one-thousand-crates)

> Yet it takes 170s to compile everything.
>
> — [feldera.com/blog/cutting-down-rust-compile-times-from-30-to-2-minut…](https://www.feldera.com/blog/cutting-down-rust-compile-times-from-30-to-2-minutes-with-one-thousand-crates)

> We’re using rustc v1.83, and despite having a 64-core machine with 128 threads, Rust barely puts any of them to work.
>
> — [feldera.com/blog/cutting-down-rust-compile-times-from-30-to-2-minut…](https://www.feldera.com/blog/cutting-down-rust-compile-times-from-30-to-2-minutes-with-one-thousand-crates)

> It was set to the default of 16 for reported times, but we also tried values like 256 with the default LTO configuration (thin local LTO).
>
> — [feldera.com/blog/cutting-down-rust-compile-times-from-30-to-2-minut…](https://www.feldera.com/blog/cutting-down-rust-compile-times-from-30-to-2-minutes-with-one-thousand-crates)

> That’s right — 1,106 crates!
>
> — [feldera.com/blog/cutting-down-rust-compile-times-from-30-to-2-minut…](https://www.feldera.com/blog/cutting-down-rust-compile-times-from-30-to-2-minutes-with-one-thousand-crates)

> We’re talking about ~100k lines of generated Rust.
>
> — [feldera.com/blog/cutting-down-rust-compile-times-from-30-to-2-minut…](https://www.feldera.com/blog/cutting-down-rust-compile-times-from-30-to-2-minutes-with-one-thousand-crates)

> What used to take 30–45 minutes now compiles in under 3 minutes, even for complex enterprise-scale SQL.
>
> — [feldera.com/blog/cutting-down-rust-compile-times-from-30-to-2-minut…](https://www.feldera.com/blog/cutting-down-rust-compile-times-from-30-to-2-minutes-with-one-thousand-crates)

> Instead of emitting one giant crate containing everything, we tweaked our SQL-to-Rust compiler to split the output into many smaller crates.
>
> — [feldera.com/blog/cutting-down-rust-compile-times-from-30-to-2-minut…](https://www.feldera.com/blog/cutting-down-rust-compile-times-from-30-to-2-minutes-with-one-thousand-crates)

> A simple but powerful method is to hash the rust code they contain and use that as the name of the crate.
>
> — [feldera.com/blog/cutting-down-rust-compile-times-from-30-to-2-minut…](https://www.feldera.com/blog/cutting-down-rust-compile-times-from-30-to-2-minutes-with-one-thousand-crates)

> April 15, 2025
>
> — [feldera.com/blog/cutting-down-rust-compile-times-from-30-to-2-minut…](https://www.feldera.com/blog/cutting-down-rust-compile-times-from-30-to-2-minutes-with-one-thousand-crates)

</details>
