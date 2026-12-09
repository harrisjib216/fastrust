# Rust Binder (Android Binder IPC driver in Linux)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Operating-system kernels and drivers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust, with binderfs and tracepoint glue still in C` · `GPL-2.0` · 🟢 active

> Rust rewrite of Android's Binder IPC driver, now the only Binder in mainline Linux. It is not faster: published microbenchmarks have it level with C Binder.

| | |
|---|---|
| **Beats** | The C Binder driver (drivers/android/binder.c) that Android has used for 15+ years; the Rust driver was merged beside it in Linux 6.18, and the C driver was deleted from mainline in September 2026 (Linux 7.4) |
| **Claimed result** | Commit deleting the C driver: Rust Binder can "match and often beat the performance of the C counterpart" (no numbers). RFC, binderThroughputTest: average round-trip latency between -1.96% and +1.38% of C, e.g. 17.517 vs 17.278 µs with 1 client/server pair; binderRpcBenchmark: pingTransaction 21.595 vs 22.167 µs (-2.58%), but throughput/65535 442.983 vs 421.935 µs (+4.99%, Rust slower). Node-heavy binderThroughputTest variant after the bitmap patch: 76.24 vs 96.37 µs (20,000-30,000 transactions) at best, 100.44 vs 94.57 µs (40,000-50,000) at worst; unpatched Rust 677.49 µs in the 20,000-30,000 range. Rust is lower in 8 of the 10 ranges (derived from page data) |
| **Workload** | AOSP Binder microbenchmarks. binderThroughputTest measures round-trip transaction latency with 1-32 client/server pairs, with empty and 4 KiB payloads, 10 million iterations per row. binderRpcBenchmark measures wall and CPU time per call for ping, repeated binder and payloads from 64 B to 64 KiB. The 2025 run uses a binderThroughputTest that sends a new node with every transaction, up to 100,000 nodes. |
| **Metric** | round-trip latency in µs (mean and 99th percentile); wall and CPU time per call in µs |
| **Hardware** | Not stated per table; the RFC says the driver was run on a Pixel 6 Pro and on the x86 Cuttlefish emulator, with similar benchmark results on Cuttlefish |
| **OS** | Android, on the RFC's Linux branch (based on mainline after 6.6-rc); not stated for the 2025 run |
| **Toolchain** | Kernel built with cross-language LTO so C helpers inline into Rust; compiler versions not stated |
| **Measured** | 2023-11-01 |
| **Last commit** | 2026-11-04 |
| **Platforms** | Linux with CONFIG_RUST on Android devices; the driver is in mainline from 6.18 |
| **Install** | Build the kernel with CONFIG_ANDROID_BINDER_IPC_RUST=y (Linux 6.18 or later). From 7.4 it is the only Binder driver in mainline. |
| **Links** | [repository](https://github.com/torvalds/linux) · [documentation](https://rust-for-linux.com/android-binder-driver) · [benchmark](https://lore.kernel.org/rust-for-linux/20231101-rust-binder-v1-0-08ba9197f637@google.com/) |

## Verdict

The commit that deleted the C driver says the Rust driver can "match and often beat" C Binder's performance, but gives no numbers. The published numbers support matching, not beating. In the 2023 RFC, average round-trip latency on binderThroughputTest was within -1.96% to +1.38% of C. binderRpcBenchmark was within about 2.6% either way, except that transactions of 64 KiB and more were 3-5% slower in Rust. The one later comparison (November 2025) is a synthetic benchmark that builds up 100,000 Binder nodes. After a bitmap fix, Rust averaged 76-100 µs per round trip against C's 91-102 µs, and was faster in 8 of the 10 ranges. Before that fix, Rust was 1.8x to 23x slower on the same benchmark. Everything published is a microbenchmark. No whole-system or real-workload comparison has been posted.

**Why tier C:** First-party (Google's Binder maintainers). The RFC names its benchmarks (AOSP's binderThroughputTest and binderRpcBenchmark), gives full tables, the sample size and the LTO setting, and links the driver branch. It does not say which device or compiler produced which table. The 2025 numbers come from a modified benchmark that was not published.

## Use it when

- You build Android kernels on Linux 6.18 or later and want Binder's transaction parsing, refcounting and locking in safe Rust
- You track mainline after 7.4, where the C driver no longer exists

## Skip it when

- You expect lower IPC latency: the published numbers are level with C, and transactions of 64 KiB and more were slower in the only published comparison
- Your kernel cannot enable CONFIG_RUST (toolchain or architecture), on a kernel that still has the C driver

## How it is fast

It isn't faster by design. The rewrite keeps the C driver's algorithms and locking design (the RFC kept the kernel red-black tree so the comparison would be fair). Most of the remaining speed comes from cross-language LTO, which lets C kernel helpers inline into Rust code. Gaps found later were fixed algorithmically: handle allocation now uses the same bitmap as C Binder instead of walking a red-black tree.

## What it costs

- Needs a kernel built with Rust support and a matching rustc
- Large transactions (64 KiB and more) were 3-5% slower than C in the RFC benchmarks

## Problems with the evidence

- The main comparison tables are from the November 2023 RFC; the upstreamed driver (2025) and the commit deleting the C driver (2026) give no new head-to-head numbers
- The RFC does not say which machine produced the tables; it says Cuttlefish gave similar results
- The 2025 node-heavy benchmark is a modified binderThroughputTest that was not published, and it was run to justify a fix for a 1.8x to 23x slowdown in Rust
- All numbers are microbenchmarks; the RFC itself says real-workload and whole-system effects still had to be measured

## Evidence

<details>
<summary>17 quotes from the sources, checked 2026-12-08</summary>

> not only achieving full feature parity but also proving that it can match and often beat the performance of the C counterpart.
>
> — [lore.kernel.org/all/rm-c-binder@google.com/](https://lore.kernel.org/all/rm-c-binder@google.com/)

> We are dropping the legacy C implementation of the Binder IPC driver in favor of its Rust version.
>
> — [lore.kernel.org/all/rm-c-binder@google.com/](https://lore.kernel.org/all/rm-c-binder@google.com/)

> We've found that Rust binder has similar performance to C binder on the binderThroughputTest benchmark. The average latencies fluctuate between -1.96% and +1.38%.
>
> — [lore.kernel.org/rust-for-linux/20231101-rust-binder-v1-0-08ba9197f6…](https://lore.kernel.org/rust-for-linux/20231101-rust-binder-v1-0-08ba9197f637@google.com/)

> |         1 |   17.517 |  17.278 |   31.169 |  34.464 |   +1.38% |   -9.56% |
>
> — [lore.kernel.org/rust-for-linux/20231101-rust-binder-v1-0-08ba9197f6…](https://lore.kernel.org/rust-for-linux/20231101-rust-binder-v1-0-08ba9197f637@google.com/)

> These tables depict roundtrip latencies of transactions as measured by binderThroughputTest. Each measurement is given in microseconds. Each row has a sample size of 10 million iterations. Negative percentages are better for Rust.
>
> — [lore.kernel.org/rust-for-linux/20231101-rust-binder-v1-0-08ba9197f6…](https://lore.kernel.org/rust-for-linux/20231101-rust-binder-v1-0-08ba9197f637@google.com/)

> | pingTransaction     |    21.595 |  22.167 |    9.625 |   9.692 |    -2.58% |   -0.69% |
>
> — [lore.kernel.org/rust-for-linux/20231101-rust-binder-v1-0-08ba9197f6…](https://lore.kernel.org/rust-for-linux/20231101-rust-binder-v1-0-08ba9197f637@google.com/)

> | throughput/65535    |   442.983 | 421.935 |  222.642 | 212.494 |    +4.99% |   +4.78% |
>
> — [lore.kernel.org/rust-for-linux/20231101-rust-binder-v1-0-08ba9197f6…](https://lore.kernel.org/rust-for-linux/20231101-rust-binder-v1-0-08ba9197f637@google.com/)

> From the above, we find that Rust binder is competitive for all test cases except for those with very large transaction sizes.
>
> — [lore.kernel.org/rust-for-linux/20231101-rust-binder-v1-0-08ba9197f6…](https://lore.kernel.org/rust-for-linux/20231101-rust-binder-v1-0-08ba9197f637@google.com/)

> We ran all of the benchmarks with cross-language LTO enabled, so that C code can be inlined into Rust code. We get similar results on the Cuttlefish Android emulator (which has an x86 architecture).
>
> — [lore.kernel.org/rust-for-linux/20231101-rust-binder-v1-0-08ba9197f6…](https://lore.kernel.org/rust-for-linux/20231101-rust-binder-v1-0-08ba9197f637@google.com/)

> We have performed this both on the Cuttlefish Android emulator device, and on a Pixel 6 Pro.
>
> — [lore.kernel.org/rust-for-linux/20231101-rust-binder-v1-0-08ba9197f6…](https://lore.kernel.org/rust-for-linux/20231101-rust-binder-v1-0-08ba9197f637@google.com/)

> these are only microbenchmarks with very simple workloads, and there is still a lot of work to be done before we can truly understand how the drivers compare in the real world.
>
> — [lore.kernel.org/rust-for-linux/20231101-rust-binder-v1-0-08ba9197f6…](https://lore.kernel.org/rust-for-linux/20231101-rust-binder-v1-0-08ba9197f637@google.com/)

> Transaction Range │ Baseline (Rust) │ Bitmap (Rust) │ Comparison (C)
>
> — [lore.kernel.org/all/20251125-binder-bitmap-v6-6-dedaf1d05a98@google…](https://lore.kernel.org/all/20251125-binder-bitmap-v6-6-dedaf1d05a98@google.com/)

> 20,000 - 30,000   │          677.49 │         76.24 │          96.37
>
> — [lore.kernel.org/all/20251125-binder-bitmap-v6-6-dedaf1d05a98@google…](https://lore.kernel.org/all/20251125-binder-bitmap-v6-6-dedaf1d05a98@google.com/)

> 40,000 - 50,000   │         1126.62 │        100.44 │          94.57
>
> — [lore.kernel.org/all/20251125-binder-bitmap-v6-6-dedaf1d05a98@google…](https://lore.kernel.org/all/20251125-binder-bitmap-v6-6-dedaf1d05a98@google.com/)

> modifying binderThroughputTest to send a node with each transaction and stashing it in the server.
>
> — [lore.kernel.org/all/20251125-binder-bitmap-v6-6-dedaf1d05a98@google…](https://lore.kernel.org/all/20251125-binder-bitmap-v6-6-dedaf1d05a98@google.com/)

> The driver was merged into Linux kernel version v6.18-rc1.
>
> — [rust-for-linux.com/android-binder-driver](https://rust-for-linux.com/android-binder-driver)

> config ANDROID_BINDER_IPC_RUST 	bool "Android Binder IPC Driver"
>
> — [github.com/torvalds/linux/blob/b83b037f934ea2bca81cc159e11e6814bb43…](https://github.com/torvalds/linux/blob/b83b037f934ea2bca81cc159e11e6814bb435ac7/drivers/android/Kconfig)

</details>
