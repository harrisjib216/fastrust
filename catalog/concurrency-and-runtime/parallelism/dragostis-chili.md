# chili (heartbeat-scheduled fork-join)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Data parallelism](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟡 stale

> Rust port of Spice's heartbeat fork-join; several times faster than rayon::join on very fine-grained recursion, the case rayon handles worst.

| | |
|---|---|
| **Beats** | rayon::join (rayon 1.10.0) with no sequential cutoff, and a sequential version of the same recursion; the catalog default (std::thread with hand-split work) was not measured |
| **Claimed result** | Binary-tree sum, AMD Ryzen 7 4800HS (8 cores): rayon 51.1 µs vs chili 3.4 µs at 1023 nodes, 58.1 vs 13.6 ms at 16777215 nodes, 497.2 vs 101.8 ms at 134217727 nodes (about 15x, 4.3x and 4.9x); Apple M1 (8 cores): 29.2 µs vs 3.5 µs, 40.5 vs 11.2 ms, 167.1 vs 44.3 ms at 67108863 nodes (about 8.3x, 3.6x and 3.8x) (ratios derived from page data). Against sequential code chili reaches x7.83 at 134217727 nodes but x0.53 at 1023 nodes. |
| **Workload** | Recursively summing a balanced binary tree of boxed u64 nodes, joining the two subtrees at every node; 1023 to 134217727 nodes. |
| **Metric** | time |
| **Hardware** | AMD Ryzen 7 4800HS (8 cores); Apple M1 (8 cores) |
| **Measured** | 2024-09 |
| **Last commit** | 2025-05-01 |
| **Platforms** | All std targets with threads |
| **Install** | cargo add chili |
| **Links** | [repository](https://github.com/dragostis/chili) · [documentation](https://docs.rs/chili) · [benchmark](https://github.com/dragostis/chili/blob/6c49338d25f1656ba1cdd0b9b21479cd4207652f/README.md) |

## Verdict

On the author's binary-tree sum, chili is 3.6x to 15x faster than rayon::join, but this is the case the README calls ideal: a join per node with almost no work, where rayon barely beats sequential code. Rayon code with a sequential cutoff was not compared, and at 1023 nodes chili is still about half the speed of plain sequential code.

**Why tier C:** First-party README tables with the CPUs named; the repository's divan benchmark covers only two of the tree sizes, and no rustc version, OS or date is stated.

## Use it when

- Recursive divide-and-conquer with very cheap leaves where you cannot cheaply pick a sequential cutoff, such as tree traversals
- rayon::join overhead dominates and adding a granularity threshold is impractical

## Skip it when

- You can split work into coarse chunks or add a sequential cutoff, which removes most of rayon's per-join cost and was not measured here
- You need parallel iterators, scoped spawns or the wider rayon ecosystem: chili offers only join
- Tiny inputs: at 1023 nodes chili ran at x0.53 of sequential speed

## How it is fast

A join pushes the first closure onto a thread-local queue and runs the second; if no other thread took it, it is popped back and run inline, with no atomics or wake-ups. A background thread sets each worker's heartbeat flag every 100 µs by default, and only then does that worker offer its oldest pending job to idle threads, so the cost of sharing work is paid at a fixed rate instead of at every join. The default join checks the flag only once every 64 calls.

## What it costs

- A dedicated heartbeat thread wakes every heartbeat interval while scopes are active.
- Work is shared at most once per heartbeat per worker, so coarse, uneven tasks can be slower to balance than with rayon's eager stealing.
- Small API: join on a Scope that must be threaded through the recursion.

## Problems with the evidence

- First-party numbers on the author's chosen best case; rayon is used without any sequential cutoff, which the README's own tables show makes it barely faster than sequential code.
- The README tables were added in September 2024, before the global thread pool landed, against rayon 1.10.0; no rustc version or OS is given.
- The divan benchmark in the repository covers 1023 and 16777215 nodes only; the 67M and 134M node rows cannot be rerun from it as is.
- No release since 0.2.1 (March 2025) and no commit since May 2025.
- Independent: a July 2026 comparison by an unaffiliated user (newDINO/rust-thread-pool-compare, Apple M4 MacBook Air, chili 0.2.1) timed one two-task join at 0.0053 µs for chili against 11.5 µs for rayon in release builds, and a large u8 add-assign at 27 ms for chili against 65 ms for rayon, but single-threaded code took 26 ms; a forum reply pointed out that the inputs were not passed through black_box, so the optimizer may have removed work.

## Evidence

<details>
<summary>19 quotes from the sources, checked 2026-12-10</summary>

> ### AMD Ryzen 7 4800HS (8 cores)
>
> — [github.com/dragostis/chili/blob/6c49338d25f1656ba1cdd0b9b21479cd420…](https://github.com/dragostis/chili/blob/6c49338d25f1656ba1cdd0b9b21479cd4207652f/README.md)

> |            1023 |   1.8 µs |  51.1 µs |   3.4 µs |     **x0.53**    |
>
> — [github.com/dragostis/chili/blob/6c49338d25f1656ba1cdd0b9b21479cd420…](https://github.com/dragostis/chili/blob/6c49338d25f1656ba1cdd0b9b21479cd4207652f/README.md)

> |        16777215 |  94.4 ms |  58.1 ms |  13.6 ms |     **x6.94**    |
>
> — [github.com/dragostis/chili/blob/6c49338d25f1656ba1cdd0b9b21479cd420…](https://github.com/dragostis/chili/blob/6c49338d25f1656ba1cdd0b9b21479cd4207652f/README.md)

> |       134217727 | 797.5 ms | 497.2 ms | 101.8 ms |     **x7.83**    |
>
> — [github.com/dragostis/chili/blob/6c49338d25f1656ba1cdd0b9b21479cd420…](https://github.com/dragostis/chili/blob/6c49338d25f1656ba1cdd0b9b21479cd4207652f/README.md)

> ### Apple M1 (8 cores)
>
> — [github.com/dragostis/chili/blob/6c49338d25f1656ba1cdd0b9b21479cd420…](https://github.com/dragostis/chili/blob/6c49338d25f1656ba1cdd0b9b21479cd4207652f/README.md)

> |            1023 |   1.6 µs |  29.2 µs |   3.5 µs |     **x0.46**    |
>
> — [github.com/dragostis/chili/blob/6c49338d25f1656ba1cdd0b9b21479cd420…](https://github.com/dragostis/chili/blob/6c49338d25f1656ba1cdd0b9b21479cd4207652f/README.md)

> |        16777215 |  39.4 ms |  40.5 ms |  11.2 ms |     **x3.51**    |
>
> — [github.com/dragostis/chili/blob/6c49338d25f1656ba1cdd0b9b21479cd420…](https://github.com/dragostis/chili/blob/6c49338d25f1656ba1cdd0b9b21479cd4207652f/README.md)

> |        67108863 | 156.5 ms | 167.1 ms |  44.3 ms |     **x3.53**    |
>
> — [github.com/dragostis/chili/blob/6c49338d25f1656ba1cdd0b9b21479cd420…](https://github.com/dragostis/chili/blob/6c49338d25f1656ba1cdd0b9b21479cd4207652f/README.md)

> This is the ideal example since per-node computation is very cheap and the nodes don't keep track of how many descendants are left.
>
> — [github.com/dragostis/chili/blob/6c49338d25f1656ba1cdd0b9b21479cd420…](https://github.com/dragostis/chili/blob/6c49338d25f1656ba1cdd0b9b21479cd4207652f/README.md)

> const LAYERS: &[usize] = &[10, 24];
>
> — [github.com/dragostis/chili/blob/6c49338d25f1656ba1cdd0b9b21479cd420…](https://github.com/dragostis/chili/blob/6c49338d25f1656ba1cdd0b9b21479cd4207652f/benches/overhead.rs)

> rayon = "1.10.0"
>
> — [github.com/dragostis/chili/blob/6c49338d25f1656ba1cdd0b9b21479cd420…](https://github.com/dragostis/chili/blob/6c49338d25f1656ba1cdd0b9b21479cd4207652f/Cargo.toml)

> Machine: MacBookAir, M4 chip with 10 cores.
>
> — [github.com/newDINO/rust-thread-pool-compare/blob/d339127205dbc9c6aa…](https://github.com/newDINO/rust-thread-pool-compare/blob/d339127205dbc9c6aa2225bdc76c3a8babdadffe/README.md)

> | item | tokio | rayon | micropool | chili | chili via par-core | single thread (inline(never) + black_box) |
>
> — [github.com/newDINO/rust-thread-pool-compare/blob/d339127205dbc9c6aa…](https://github.com/newDINO/rust-thread-pool-compare/blob/d339127205dbc9c6aa2225bdc76c3a8babdadffe/README.md)

> | time (release) | 0.44us | 11.5us | 1.05us | 0.0053us | 0.11us | 0.00045us |
>
> — [github.com/newDINO/rust-thread-pool-compare/blob/d339127205dbc9c6aa…](https://github.com/newDINO/rust-thread-pool-compare/blob/d339127205dbc9c6aa2225bdc76c3a8babdadffe/README.md)

> | item | rayon | micropool | chili | chili (via par-iter & par-core) | single-thread |
>
> — [github.com/newDINO/rust-thread-pool-compare/blob/d339127205dbc9c6aa…](https://github.com/newDINO/rust-thread-pool-compare/blob/d339127205dbc9c6aa2225bdc76c3a8babdadffe/README.md)

> | time (release) | 65ms | 110ms | 27ms | 27ms | 26ms |
>
> — [github.com/newDINO/rust-thread-pool-compare/blob/d339127205dbc9c6aa…](https://github.com/newDINO/rust-thread-pool-compare/blob/d339127205dbc9c6aa2225bdc76c3a8babdadffe/README.md)

> chili = "0.2.1"
>
> — [github.com/newDINO/rust-thread-pool-compare/blob/d339127205dbc9c6aa…](https://github.com/newDINO/rust-thread-pool-compare/blob/d339127205dbc9c6aa2225bdc76c3a8babdadffe/Cargo.toml)

> It turns out chili, used with par-core and par-iter may be the best solution for parallel computation.
>
> — [users.rust-lang.org/t/did-some-test-on-common-rust-thread-pool-libr…](https://users.rust-lang.org/t/did-some-test-on-common-rust-thread-pool-libraries/141331)

> you should use blackbox otherwise the optimizer will use the fact that the input is constant to avoid doing the work
>
> — [users.rust-lang.org/t/did-some-test-on-common-rust-thread-pool-libr…](https://users.rust-lang.org/t/did-some-test-on-common-rust-thread-pool-libraries/141331)

</details>
