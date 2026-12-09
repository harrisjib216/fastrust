# xgrep (momokun7; trigram-indexed code search, xg)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Trigram-indexed code search; 27x-46x faster than ripgrep on hand-picked queries over an indexed Linux kernel, but even with or slower than ripgrep for widely used symbols elsewhere.

| | |
|---|---|
| **Beats** | ripgrep for content search and fd for file-name search, both scanning the tree on every query |
| **Claimed result** | Linux kernel (92,947 files), xg vs ripgrep: struct file_operations 37ms vs 1,687ms (46x), printk 52ms vs 1,756ms (34x), EXPORT_SYMBOL 66ms vs 1,773ms (27x). File discovery on next.js (27,332 files), xg --find vs fd: *.ts 20.8ms vs 187.3ms (9x), config 12.7ms vs 188.1ms (15x). Index build on the kernel 6s. On third-party Linux, devm_kzalloc: xg slower than ripgrep. |
| **Workload** | Literal code searches over the Linux kernel source (2.0GB), the ripgrep and xgrep sources, and file-name lookups in next.js and tokio, with xgrep's trigram index already built |
| **Metric** | wall time per query (ms), warm filesystem cache |
| **Hardware** | Apple M4, 32GB RAM, NVMe SSD |
| **OS** | macOS 15 |
| **Toolchain** | hyperfine --warmup 5 --runs 20; xgrep v0.7 for the kernel, next.js and index-cost tables |
| **Last commit** | 2026-11-05 |
| **Platforms** | Linux, macOS, Windows (cargo, npm and PyPI packages); MSRV 1.85 |
| **Install** | cargo install xgrep-search (binary: xg) |
| **Links** | [repository](https://github.com/momokun7/xgrep) · [documentation](https://github.com/momokun7/xgrep/blob/c7f510d6f1147a5e06b5f10968a14d4efefc9fdf/docs/benchmarks.md) · [benchmark](https://github.com/momokun7/xgrep/blob/c7f510d6f1147a5e06b5f10968a14d4efefc9fdf/README.md) |

## Verdict

The headline '2-46x faster than ripgrep' comes from warm-cache Apple M4 runs on queries the README says were selected for xgrep's sweet spot (37 ms vs 1,687 ms for struct file_operations on the Linux kernel). The same README reports that on third-party shared Linux machines a widely used symbol (devm_kzalloc) was slower than ripgrep and another was even, and that the kernel tables predate the current index format. A real win for repeated focused searches over a pre-built index, not a general ripgrep replacement.

**Why tier C:** First-party; hyperfine with warmup and 20 runs on a stated machine (Apple M4, 32GB, macOS 15) and a public bench/fair-bench.sh script, but the queries were hand-picked and the large-repo numbers were measured with v0.7.

## Use it when

- You or an AI agent run many searches over the same large codebase, where the index build (6s on the kernel) pays off after about two searches
- Your queries are specific identifiers that occur in relatively few files

## Skip it when

- One-off searches, very small trees or single-character queries, where the README itself recommends ripgrep
- Queries for symbols used across most files, where third-party Linux runs showed xgrep even with or slower than ripgrep

## How it is fast

A pre-built inverted index of lowercased 3-byte trigrams (delta+varint postings with a 2-byte position/next-byte mask) lets a query intersect the rarest posting lists first and open only candidate files; file-name search reads paths from the mmapped index instead of walking the filesystem. ripgrep and fd re-read the whole tree on every query.

## What it costs

- An on-disk index (about 13% of source plus a build-only sidecar) that must be kept fresh; edited files are rescanned on each search
- Files over 10MB and binary files are not indexed by default

## Problems with the evidence

- The README says the kernel queries were selected for xgrep's sweet spot
- The kernel, next.js and index-cost numbers were measured with v0.7 and not re-run for the current index format v4
- Single warm-cache Apple M4 machine; the README reports a different picture on shared Linux machines with spinning disks and cold caches
- Index-based vs scan-based tools: the comparison excludes the index build

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> | `struct file_operations` | 37ms | 1,687ms | **46x faster** | focused | | `printk` | 52ms | 1,756ms | **34x faster** | focused | | `EXPORT_SYMBOL` | 66ms | 1,773ms | **27x faster** | focused |
>
> — [github.com/momokun7/xgrep/blob/c7f510d6f1147a5e06b5f10968a14d4efefc…](https://github.com/momokun7/xgrep/blob/c7f510d6f1147a5e06b5f10968a14d4efefc9fdf/README.md)

> > **Measurement environment (tables below):** Apple M4, 32GB RAM, NVMe SSD, macOS 15. > Warm filesystem cache, `hyperfine --warmup 5 --runs 20`.
>
> — [github.com/momokun7/xgrep/blob/c7f510d6f1147a5e06b5f10968a14d4efefc…](https://github.com/momokun7/xgrep/blob/c7f510d6f1147a5e06b5f10968a14d4efefc9fdf/README.md)

> The queries above were selected for xgrep's sweet spot (trigram index filters well).
>
> — [github.com/momokun7/xgrep/blob/c7f510d6f1147a5e06b5f10968a14d4efefc…](https://github.com/momokun7/xgrep/blob/c7f510d6f1147a5e06b5f10968a14d4efefc9fdf/README.md)

> ### Search: Linux kernel (92,947 files, 2.0GB)
>
> — [github.com/momokun7/xgrep/blob/c7f510d6f1147a5e06b5f10968a14d4efefc…](https://github.com/momokun7/xgrep/blob/c7f510d6f1147a5e06b5f10968a14d4efefc9fdf/README.md)

> ### File discovery: next.js (27,332 files)
>
> — [github.com/momokun7/xgrep/blob/c7f510d6f1147a5e06b5f10968a14d4efefc…](https://github.com/momokun7/xgrep/blob/c7f510d6f1147a5e06b5f10968a14d4efefc9fdf/README.md)

> | `*.ts` (4,838 files) | 20.8ms | 187.3ms | **9x faster** | | `config` (substring) | 12.7ms | 188.1ms | **15x faster** |
>
> — [github.com/momokun7/xgrep/blob/c7f510d6f1147a5e06b5f10968a14d4efefc…](https://github.com/momokun7/xgrep/blob/c7f510d6f1147a5e06b5f10968a14d4efefc9fdf/README.md)

> | Build time (Linux kernel) | 6s | 46s |
>
> — [github.com/momokun7/xgrep/blob/c7f510d6f1147a5e06b5f10968a14d4efefc…](https://github.com/momokun7/xgrep/blob/c7f510d6f1147a5e06b5f10968a14d4efefc9fdf/README.md)

> | `devm_kzalloc` | ~7.4k | xg wins | **xg slower than ripgrep** |
>
> — [github.com/momokun7/xgrep/blob/c7f510d6f1147a5e06b5f10968a14d4efefc…](https://github.com/momokun7/xgrep/blob/c7f510d6f1147a5e06b5f10968a14d4efefc9fdf/README.md)

> > The Linux kernel, next.js and index-cost tables below were measured with v0.7 (index format v3) > and have not been re-run for the current index format (v4).
>
> — [github.com/momokun7/xgrep/blob/c7f510d6f1147a5e06b5f10968a14d4efefc…](https://github.com/momokun7/xgrep/blob/c7f510d6f1147a5e06b5f10968a14d4efefc9fdf/README.md)

</details>
