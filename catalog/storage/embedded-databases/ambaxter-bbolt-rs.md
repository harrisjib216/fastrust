# bbolt-rs (Rust port of Go's bbolt)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Embedded databases](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT (crates.io lists a non-standard license file; it is MIT with credit to bbolt)` · 🟡 stale

> A Rust port of etcd's bbolt that beat the Go original on every benchmark pattern in 2024, by up to 2.4x on random-access reads.

| | |
|---|---|
| **Beats** | etcd-io/bbolt v1.3.8, the Go B+tree key-value store it ports, built with go 1.22.2 at its best-performing batch size |
| **Claimed result** | Operations per second, Bolt Rust vs Bolt Go, 1,000,000 entries: writes seq-nest 767,554.5 vs 534,464.9 (44%), seq 651,574.2 vs 454,243.4 (43%), rnd-nest 95,847.7 vs 91,458.8 (5%), rnd 116,768.2 vs 89,782.6 (30%); random-access reads seq/rnd 1,248,927.6 vs 677,277.0 (84%), rnd/rnd 1,319,270.6 vs 706,786.0 (87%). 100,000 entries: seq writes 562,519.0 vs 295,973.3 (90%); random-access reads rnd/rnd 2,245,630.8 vs 921,206.0 (144%); sequential-cursor reads 6% to 21% faster |
| **Workload** | bbolt's own bench command ported to Rust: writing 100,000 or 1,000,000 integer keys sequentially or randomly, flat or in nested buckets, in batches (Go's best batch size used for both), then reading them back with sequential cursors or random lookups; each benchmark run 5 times and averaged. |
| **Metric** | throughput (operations per second) |
| **Hardware** | MacBook Pro (MacBookPro15,1), 6-core Intel Core i7 2.6 GHz, 16 GB RAM |
| **OS** | macOS 14.4.1 |
| **Toolchain** | rustc 1.77.2, cargo build --release with thin LTO; go1.22.2 darwin/amd64 with go build |
| **Measured** | 2024-05 |
| **Last commit** | 2024-10-03 |
| **Platforms** | Rust library; file format compatible with bbolt v1.3.8 |
| **Install** | cargo add bbolt-rs |
| **Links** | [repository](https://github.com/ambaxter/bbolt-rs) · [documentation](https://docs.rs/bbolt-rs) · [benchmark](https://github.com/ambaxter/bbolt-rs/blob/980b96b81768c4c8c78034a99aa7004dc4672674/docs/announcement.md) |

## Verdict

In the author's May 2024 runs the Rust port was ahead on every write and read pattern at both 100,000 and 1,000,000 entries: sequential writes by 40-90%, random writes by 5-30%, sequential-cursor reads by 2-22%, and random-access reads by 83-144%. The comparison is fair in construction (same algorithm, Go at its best batch size), but it is two years old, from one Intel MacBook Pro, and bbolt-rs has had no commits since October 2024.

**Why tier A:** First-party, but the benchmark scripts are in the repository, the results notebook is public, and the write-up states the go and rustc versions, the build flags and the exact MacBook model.

## Use it when

- You need to read or write existing bbolt (BoltDB) files from Rust
- Read-heavy embedded key-value workloads with random lookups, where it measured roughly 2x Go bbolt

## Skip it when

- You want an actively maintained embedded store: no commits since October 2024; redb or fjall are the maintained pure-Rust options
- Write-heavy random workloads, where the gain over Go was only 5-30%

## How it is fast

The same copy-on-write B+tree and page layout as bbolt, compiled ahead of time by LLVM without Go's garbage collector, with transaction memory managed without Rc (per-transaction bumpalo arenas and borrow-checked lifetimes); the largest gains are on random-access reads, which the author did not expect from a direct port.

## What it costs

- A straight port of a single-writer B+tree: writes serialize, as in bbolt
- Tied to bbolt v1.3.8 semantics and file format

## Problems with the evidence

- Author-run on a single 2018-19 Intel MacBook Pro in May 2024; neither side has been re-measured since
- The Go build carried small additions to support random-access benchmarking (etcd-io/bbolt PR 711)
- Some Rust results also come from a build with RefCell checks disabled (the allgasnobrakes feature); the summary tables don't say which build each row is

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-08</summary>

> I benchmarked both codebases for read and write performance with 100,000 and a 1,000,000 entries. Each comparison uses the Go library's best performing batch size.
>
> — [github.com/ambaxter/bbolt-rs/blob/980b96b81768c4c8c78034a99aa7004dc…](https://github.com/ambaxter/bbolt-rs/blob/980b96b81768c4c8c78034a99aa7004dc4672674/docs/announcement.md)

> | Bolt Rust       | 427,775.7 | 562,519.0 | 92,443.5 | 112,511.3 | | Bolt Go         | 305,376.4 | 295,973.3 | 87,892.8 | 107,071.9 | | Improvement     |       40% |       90% |       5% |        5% |
>
> — [github.com/ambaxter/bbolt-rs/blob/980b96b81768c4c8c78034a99aa7004dc…](https://github.com/ambaxter/bbolt-rs/blob/980b96b81768c4c8c78034a99aa7004dc4672674/docs/announcement.md)

> | Bolt Rust       | 767,554.5 | 651,574.2 | 95,847.7 | 116,768.2 | | Bolt Go         | 534,464.9 | 454,243.4 | 91,458.8 |  89,782.6 | | Improvement     |       44% |       43% |       5% |       30% |
>
> — [github.com/ambaxter/bbolt-rs/blob/980b96b81768c4c8c78034a99aa7004dc…](https://github.com/ambaxter/bbolt-rs/blob/980b96b81768c4c8c78034a99aa7004dc4672674/docs/announcement.md)

> | Bolt Rust      | 2,082,484.4 |  1,725,344.6 | 2,245,630.8 |  1,718,915.8 | | Bolt Go        |   914,588.0 |    859,266.2 |   921,206.0 |    854,408.6 | | Improvement    |        128% |         101% |        144% |         101% |
>
> — [github.com/ambaxter/bbolt-rs/blob/980b96b81768c4c8c78034a99aa7004dc…](https://github.com/ambaxter/bbolt-rs/blob/980b96b81768c4c8c78034a99aa7004dc4672674/docs/announcement.md)

> | Bolt Rust      | 1,248,927.6 |  1,097,127.0 | 1,319,270.6 |  1,102,783.6 | | Bolt Go        |   677,277.0 |    597,967.2 |   706,786.0 |    598,243.4 | | Improvement    |         84% |          83% |         87% |          84% |
>
> — [github.com/ambaxter/bbolt-rs/blob/980b96b81768c4c8c78034a99aa7004dc…](https://github.com/ambaxter/bbolt-rs/blob/980b96b81768c4c8c78034a99aa7004dc4672674/docs/announcement.md)

> | Bolt Rust      | 55,555,555.0 | 61,111,110.2 | 58,823,529.0 | 61,764,705.0 | | Bolt Go        | 52,631,578.0 | 52,105,262.4 | 55,555,555.0 | 51,052,631.2 | | Improvement    |           6% |          17% |           6% |          21% |
>
> — [github.com/ambaxter/bbolt-rs/blob/980b96b81768c4c8c78034a99aa7004dc…](https://github.com/ambaxter/bbolt-rs/blob/980b96b81768c4c8c78034a99aa7004dc4672674/docs/announcement.md)

> | Bolt Rust      | 52,631,578.0 | 55,555,555.0 | 53,801,168.8 | 55,555,555.0 | | Bolt Go        | 47,619,047.0 | 46,753,246.2 | 52,631,578.0 | 45,454,545.0 | | Improvement    |          11% |          19% |           2% |          22% |
>
> — [github.com/ambaxter/bbolt-rs/blob/980b96b81768c4c8c78034a99aa7004dc…](https://github.com/ambaxter/bbolt-rs/blob/980b96b81768c4c8c78034a99aa7004dc4672674/docs/announcement.md)

> go version go1.22.2 darwin/amd64
>
> — [github.com/ambaxter/bbolt-rs/blob/980b96b81768c4c8c78034a99aa7004dc…](https://github.com/ambaxter/bbolt-rs/blob/980b96b81768c4c8c78034a99aa7004dc4672674/docs/announcement.md)

> rustc 1.77.2 (25ef9e3d8 2024-04-09)
>
> — [github.com/ambaxter/bbolt-rs/blob/980b96b81768c4c8c78034a99aa7004dc…](https://github.com/ambaxter/bbolt-rs/blob/980b96b81768c4c8c78034a99aa7004dc4672674/docs/announcement.md)

> * `cargo build --release`: Release build with thin link time optimizations enabled
>
> — [github.com/ambaxter/bbolt-rs/blob/980b96b81768c4c8c78034a99aa7004dc…](https://github.com/ambaxter/bbolt-rs/blob/980b96b81768c4c8c78034a99aa7004dc4672674/docs/announcement.md)

> Model Identifier: MacBookPro15,1       Processor Name: 6-Core Intel Core i7       Processor Speed: 2.6 GHz
>
> — [github.com/ambaxter/bbolt-rs/blob/980b96b81768c4c8c78034a99aa7004dc…](https://github.com/ambaxter/bbolt-rs/blob/980b96b81768c4c8c78034a99aa7004dc4672674/docs/announcement.md)

> The benchmark scripts run each benchmark 5 times.
>
> — [github.com/ambaxter/bbolt-rs/blob/980b96b81768c4c8c78034a99aa7004dc…](https://github.com/ambaxter/bbolt-rs/blob/980b96b81768c4c8c78034a99aa7004dc4672674/docs/announcement.md)

> It is surprising to see over double the performance in the Rust version for random access reads (everything ending in "/rnd") especially since sequential reads are so close.
>
> — [github.com/ambaxter/bbolt-rs/blob/980b96b81768c4c8c78034a99aa7004dc…](https://github.com/ambaxter/bbolt-rs/blob/980b96b81768c4c8c78034a99aa7004dc4672674/docs/announcement.md)

> * Manage transaction memory without [Rc](https://doc.rust-lang.org/std/rc/struct.Rc.html)
>
> — [github.com/ambaxter/bbolt-rs/blob/980b96b81768c4c8c78034a99aa7004dc…](https://github.com/ambaxter/bbolt-rs/blob/980b96b81768c4c8c78034a99aa7004dc4672674/docs/announcement.md)

</details>
