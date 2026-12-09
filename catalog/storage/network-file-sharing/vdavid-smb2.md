# smb2 (pure-Rust SMB2/3 client)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Network file sharing clients (SMB, NFS)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Pipelined pure-Rust SMB2/3 client; on one QNAP NAS it beat the native macOS SMB client by 1.3x to 5.1x in most operations and the smb crate by 3x to 8x.

| | |
|---|---|
| **Beats** | The native macOS SMB client (reads with F_NOCACHE), and the smb crate |
| **Claimed result** | vs native macOS SMB, small files (100 × 100 KB): upload 3.69s vs 1.91s, list 47ms vs 21ms, download 3.10s vs 617ms, delete 3.08s vs 1.03s (1.9x, 2.2x, 5.0x, 3.0x faster). Medium (10 × 10 MB): 1.3x, 1.4x, 1.4x, 2.4x faster. Large (3 × 50 MB): upload 1.69s vs 1.56s (~parity), download 5.62s vs 1.11s (5.1x faster). vs the smb crate (earlier, pre-sliding-window run): "3-4x faster" on 500 small files and "6-8x faster" on medium uploads and downloads |
| **Workload** | Upload, list, download and delete of 100 × 100 KB, 10 × 10 MB and 3 × 50 MB files on a QNAP NAS (HDD, Gigabit Ethernet) over SMB 3.1.1 with AES-128-GMAC signing; median of 3 iterations, randomized order, warmup first |
| **Metric** | time (median of 3) |
| **Hardware** | MacBook client on Wi-Fi; QNAP NAS with HDD on Gigabit Ethernet |
| **OS** | macOS |
| **Toolchain** | cargo run -p smb-benchmark --release; rustc version not stated |
| **Measured** | 2026-06 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Cross-platform async (tokio or smol); MSRV 1.90 |
| **Install** | cargo add smb2 |
| **Links** | [repository](https://github.com/vdavid/smb2) · [documentation](https://docs.rs/smb2) · [benchmark](https://github.com/vdavid/smb2/blob/c67e4bbd3aa30c8537847c1d162e33437f5ca6af/crates/smb2/README.md) |

## Verdict

Against the macOS kernel client on a QNAP NAS, smb2 was faster in 11 of 12 operation and size cells (1.3x to 5.1x) and at parity on large uploads; against the smb crate it was 3x to 8x faster on uploads and downloads in an earlier run. The numbers hold as published, but they come from one NAS, one Mac on Wi-Fi and three iterations per suite.

**Why tier C:** First-party; the benchmark tool (benchmarks/smb) and a findings document with raw numbers and the setup are in the repository, but the client is described only as "MacBook on Wi-Fi", each suite ran 3 iterations, and no rustc version is given.

## Use it when

- A Rust app copies many small or medium files to or from a NAS over SMB and latency per file dominates
- You need an SMB client without kernel mounts or C dependencies

## Skip it when

- You can mount the share and use plain file I/O, and the workload is large sequential uploads, where it measured at parity with the macOS client
- You need SMB features it does not cover yet; check the README's protocol coverage first

## How it is fast

Pipelines reads and writes with a sliding window and adaptive chunk sizes, asks the server for 256 credits so many requests are in flight, and sends compound requests (CREATE+READ+CLOSE in one round trip), so small files cost one round trip instead of three; the smb crate sends one read at a time.

## What it costs

- Young library compared with Samba's libsmbclient or the OS client
- Wide pipelines use more server credits and memory per connection

## Problems with the evidence

- One NAS (QNAP, HDD), one Mac client on Wi-Fi, three iterations per suite
- Native macOS reads were forced uncached with F_NOCACHE; the findings note that cached native reads look about 20x faster because they skip the network
- The smb-crate comparison is from an earlier run, before smb2's sliding-window change, and is not in the README tables
- First-party benchmark by the library's author

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-08</summary>

> Benchmarked against native macOS SMB (with F_NOCACHE to disable kernel page cache) and the `smb` crate on a QNAP NAS over Gigabit LAN, SMB 3.1.1:
>
> — [github.com/vdavid/smb2/blob/c67e4bbd3aa30c8537847c1d162e33437f5ca6a…](https://github.com/vdavid/smb2/blob/c67e4bbd3aa30c8537847c1d162e33437f5ca6af/crates/smb2/README.md)

> ### Small files (100 × 100 KB)
>
> — [github.com/vdavid/smb2/blob/c67e4bbd3aa30c8537847c1d162e33437f5ca6a…](https://github.com/vdavid/smb2/blob/c67e4bbd3aa30c8537847c1d162e33437f5ca6af/crates/smb2/README.md)

> ### Medium files (10 × 10 MB)
>
> — [github.com/vdavid/smb2/blob/c67e4bbd3aa30c8537847c1d162e33437f5ca6a…](https://github.com/vdavid/smb2/blob/c67e4bbd3aa30c8537847c1d162e33437f5ca6af/crates/smb2/README.md)

> ### Large files (3 × 50 MB)
>
> — [github.com/vdavid/smb2/blob/c67e4bbd3aa30c8537847c1d162e33437f5ca6a…](https://github.com/vdavid/smb2/blob/c67e4bbd3aa30c8537847c1d162e33437f5ca6af/crates/smb2/README.md)

> | Upload    | 3.69s  | 1.91s | **1.9x faster** | | List      | 47ms   | 21ms  | **2.2x faster** | | Download  | 3.10s  | 617ms | **5.0x faster** | | Delete    | 3.08s  | 1.03s | **3.0x faster** |
>
> — [github.com/vdavid/smb2/blob/c67e4bbd3aa30c8537847c1d162e33437f5ca6a…](https://github.com/vdavid/smb2/blob/c67e4bbd3aa30c8537847c1d162e33437f5ca6af/crates/smb2/README.md)

> | Upload    | 1.66s  | 1.23s | **1.3x faster** | | List      | 27ms   | 19ms  | **1.4x faster** | | Download  | 4.00s  | 2.93s | **1.4x faster** | | Delete    | 301ms  | 128ms | **2.4x faster** |
>
> — [github.com/vdavid/smb2/blob/c67e4bbd3aa30c8537847c1d162e33437f5ca6a…](https://github.com/vdavid/smb2/blob/c67e4bbd3aa30c8537847c1d162e33437f5ca6af/crates/smb2/README.md)

> | Upload    | 1.69s  | 1.56s | ~parity         | | List      | 27ms   | 18ms  | **1.5x faster** | | Download  | 5.62s  | 1.11s | **5.1x faster** |
>
> — [github.com/vdavid/smb2/blob/c67e4bbd3aa30c8537847c1d162e33437f5ca6a…](https://github.com/vdavid/smb2/blob/c67e4bbd3aa30c8537847c1d162e33437f5ca6af/crates/smb2/README.md)

> - **Client:** MacBook on Wi-Fi, close to the server - **Server:** QNAP NAS at 192.168.1.111, Gigabit Ethernet, HDD
>
> — [github.com/vdavid/smb2/blob/c67e4bbd3aa30c8537847c1d162e33437f5ca6a…](https://github.com/vdavid/smb2/blob/c67e4bbd3aa30c8537847c1d162e33437f5ca6af/docs/benchmark-findings.md)

> - **Benchmark:** 3 iterations per suite, median times, randomized order between methods, warmup run before measurement
>
> — [github.com/vdavid/smb2/blob/c67e4bbd3aa30c8537847c1d162e33437f5ca6a…](https://github.com/vdavid/smb2/blob/c67e4bbd3aa30c8537847c1d162e33437f5ca6af/docs/benchmark-findings.md)

> smb2 is 3-4x faster than the smb crate across the board.
>
> — [github.com/vdavid/smb2/blob/c67e4bbd3aa30c8537847c1d162e33437f5ca6a…](https://github.com/vdavid/smb2/blob/c67e4bbd3aa30c8537847c1d162e33437f5ca6af/docs/benchmark-findings.md)

> smb2 is 6-8x faster than the smb crate on uploads and downloads.
>
> — [github.com/vdavid/smb2/blob/c67e4bbd3aa30c8537847c1d162e33437f5ca6a…](https://github.com/vdavid/smb2/blob/c67e4bbd3aa30c8537847c1d162e33437f5ca6af/docs/benchmark-findings.md)

> This makes native appear 20x faster than it actually is.
>
> — [github.com/vdavid/smb2/blob/c67e4bbd3aa30c8537847c1d162e33437f5ca6a…](https://github.com/vdavid/smb2/blob/c67e4bbd3aa30c8537847c1d162e33437f5ca6af/docs/benchmark-findings.md)

> ### Small files: 500 × 100 KB (48.8 MB total)
>
> — [github.com/vdavid/smb2/blob/c67e4bbd3aa30c8537847c1d162e33437f5ca6a…](https://github.com/vdavid/smb2/blob/c67e4bbd3aa30c8537847c1d162e33437f5ca6af/docs/benchmark-findings.md)

</details>
