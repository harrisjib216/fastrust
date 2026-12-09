# mtp-rs (pure-Rust MTP/PTP)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [USB and device protocols](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Async pure-Rust MTP library: up to 1.8x faster than libmtp on 1 GB transfers, about even on small files, after an early 4x claim.

| | |
|---|---|
| **Beats** | libmtp 1.1.23 (C) through the libmtp-rs bindings |
| **Claimed result** | November 2026, Pixel 9 Pro XL on an M1 Max, medians of 10: download 1 MB 24.0ms vs 25.3ms (1.05x), 1 GB 5.967s vs 7.977s (1.34x); upload 1 MB 82.9ms vs 71.6ms (0.86x), 1 GB 4.203s vs 7.531s (1.79x); list_files 1.42x. March 2026 announcement: download 100 MB 2,447 ms vs 9,897 ms (4.04 x) |
| **Workload** | mtp-bench: downloading and uploading 1 MB to 1 GB files and listing a folder on a Google Pixel 9 Pro XL over USB 3.2 Gen 1, 5 warm-up and 10 measured runs per row, release builds. |
| **Metric** | time (median) |
| **Hardware** | Apple M1 Max host, Google Pixel 9 Pro XL (Android 17), USB 3.2 Gen 1 |
| **OS** | macOS 27.0.1 |
| **Toolchain** | mtp-rs 0.38.1 release build |
| **Measured** | 2026-11-12 |
| **Last commit** | 2026-12-09 |
| **Platforms** | macOS, Linux, Windows (WPD) |
| **Install** | cargo add mtp-rs |
| **Links** | [repository](https://github.com/vdavid/mtp-rs) · [documentation](https://docs.rs/mtp-rs) · [benchmark](https://github.com/vdavid/mtp-rs/blob/fee8331fd328c4e4be074fa26501d3bbb370ad2d/crates/mtp-rs/README.md) |

## Verdict

The March 2026 announcement's "up to 4x faster" came from one 100 MB download where libmtp's time varied from 3.7 s to 18.2 s. The project's November rerun on a quieter host has mtp-rs at 1.05x to 1.34x on downloads and 0.86x to 1.79x on uploads, faster only on files of 100 MB and up. Its README now says 1.3x and 1.8x on 1 GB transfers.

**Why tier A:** First-party, but the benchmark crate, exact commands, raw JSON results, host, device, USB link speed and library versions are all published.

## Use it when

- You copy large files to or from Android phones and want no C dependencies
- You need async MTP access or Windows support through WPD

## Skip it when

- You need libmtp's long list of device quirks for older devices
- Transfers are mostly small files, where the two are about even

## How it is fast

Async Rust USB I/O through nusb instead of libmtp's blocking libusb calls, with large uploads and downloads sent in windows of about two seconds; the project doesn't break down where the gain on large files comes from.

## What it costs

- Young library; device coverage grows by reports
- Paced downloads trade a few percent of throughput for responsiveness

## Problems with the evidence

- The announcement's 4.04x rested on libmtp's 46.6% run-to-run deviation at 100 MB
- One phone and one host per result set
- Uploads of 1 MB were slower than libmtp

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-08</summary>

> Android 17, USB 3.2 Gen 1 (5 Gbit/s), macOS 27.0.1, mtp-rs 0.38.1 at `8df56d4`, against libmtp 1.1.23, 2026-11-12.
>
> — [github.com/vdavid/mtp-rs/blob/fee8331fd328c4e4be074fa26501d3bbb370a…](https://github.com/vdavid/mtp-rs/blob/fee8331fd328c4e4be074fa26501d3bbb370ad2d/crates/mtp-rs/README.md)

> | download   | 1 MB   | 24.0ms  | 25.3ms  | 1.05x     | | download   | 10 MB  | 84.3ms  | 89.7ms  | 1.06x     | | download   | 100 MB | 679.0ms | 836.9ms | **1.23x** | | download   | 1 GB   | 5.967s  | 7.977s  | **1.34x** | | upload     | 1 MB   | 82.9ms  | 71.6ms  | 0.86x     |
>
> — [github.com/vdavid/mtp-rs/blob/fee8331fd328c4e4be074fa26501d3bbb370a…](https://github.com/vdavid/mtp-rs/blob/fee8331fd328c4e4be074fa26501d3bbb370ad2d/crates/mtp-rs/README.md)

> | upload     | 1 GB   | 4.203s  | 7.531s  | **1.79x** | | list_files | -      | 23.8ms  | 33.9ms  | **1.42x** |
>
> — [github.com/vdavid/mtp-rs/blob/fee8331fd328c4e4be074fa26501d3bbb370a…](https://github.com/vdavid/mtp-rs/blob/fee8331fd328c4e4be074fa26501d3bbb370ad2d/crates/mtp-rs/README.md)

> Medians from release builds, 5 warmup + 10 measured runs per row.
>
> — [github.com/vdavid/mtp-rs/blob/fee8331fd328c4e4be074fa26501d3bbb370a…](https://github.com/vdavid/mtp-rs/blob/fee8331fd328c4e4be074fa26501d3bbb370ad2d/crates/mtp-rs/README.md)

> ### Google Pixel 9 Pro XL, Apple M1 Max
>
> — [github.com/vdavid/mtp-rs/blob/fee8331fd328c4e4be074fa26501d3bbb370a…](https://github.com/vdavid/mtp-rs/blob/fee8331fd328c4e4be074fa26501d3bbb370ad2d/crates/mtp-rs/README.md)

> Download 100 MB 2,447 ms 9,897 ms 4.04 x
>
> — [veszelovszki.com/a/mtp-rs/](https://www.veszelovszki.com/a/mtp-rs/)

> libmtp ’s 100 MB downloads ranged from 3.7s to 18.2s.
>
> — [veszelovszki.com/a/mtp-rs/](https://www.veszelovszki.com/a/mtp-rs/)

> libmtp std dev: 4,612 ms (4.5 thousand , 1000x more than mtp-rs , 46.6% of median!)
>
> — [veszelovszki.com/a/mtp-rs/](https://www.veszelovszki.com/a/mtp-rs/)

</details>
