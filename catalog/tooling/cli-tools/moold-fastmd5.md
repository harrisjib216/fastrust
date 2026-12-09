# fastMD5

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> A checksum CLI marketed as a faster md5sum; only its slowest level is MD5 (about 1.2x faster), the faster levels hash with BLAKE3 or sample blocks.

| | |
|---|---|
| **Beats** | GNU coreutils md5sum |
| **Claimed result** | Level 0 ~20% faster than md5sum (1.594 vs 1.945 s on 1 GB, 1.22×; 141.837 vs 179.552 s on 90 GB, 1.27×); level 1 "> 4× faster" (0.454 s, 4.29×); level 2 up to 1020.27× on 90 GB (0.176 s) |
| **Workload** | Checksumming one file of 1, 10, 40 or 90 GB |
| **Metric** | Wall clock (hyperfine, three warm-ups, single core) |
| **Last commit** | 2026-05-19 |
| **Platforms** | Linux (Bioconda) |
| **Install** | conda install -c bioconda fastmd5, or cargo build --release |
| **Links** | [repository](https://github.com/moold/fastMD5) · [benchmark](https://github.com/moold/fastMD5/blob/eb700b4882167ddefbac0791819cf0d6f4fea110/README.md) |

## Verdict

Only speed level 0 computes MD5, and it is 1.22-1.27x faster than md5sum in the README table, through vendored OpenSSL rather than Rust code. Level 1, sold as "> 4× faster than GNU md5sum", hashes the file with BLAKE3, and levels 2-9 (including the default 5) hash sampled blocks with BLAKE3, so the 11x-1020x rows are not MD5 checksums of the whole file.

**Why tier C:** First-party hyperfine table with file sizes, no hardware or versions; source read to see what each level computes.

## Use it when

- You want md5sum-compatible output a little faster (level 0)
- You want a quick approximate change check on huge files and accept a non-MD5, sampled digest (levels 2-9)

## Skip it when

- You need real MD5 sums at levels other than 0
- You need to detect any change in a file: sampled levels skip most bytes

## How it is fast

Level 0 reads the file on one thread and feeds OpenSSL's MD5 on another; level 1 switches to BLAKE3; levels 2-9 hash a fixed number of sampled blocks with BLAKE3 in parallel.

## What it costs

- Sampled digests miss changes outside the sampled blocks

## Problems with the evidence

- Level 1 and above are not MD5, despite the tool name and the md5sum comparison
- The default speed level (5) produces sampled digests
- No hardware or md5sum version given

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> * **0** – Full sequential computation, \~20% faster than GNU `md5sum`, fully compatible with it.
>
> — [github.com/moold/fastMD5/blob/eb700b4882167ddefbac0791819cf0d6f4fea…](https://github.com/moold/fastMD5/blob/eb700b4882167ddefbac0791819cf0d6f4fea110/README.md)

> * **1** – Full-file computation with optimized performance, up to **> 4× faster** than GNU `md5sum`.
>
> — [github.com/moold/fastMD5/blob/eb700b4882167ddefbac0791819cf0d6f4fea…](https://github.com/moold/fastMD5/blob/eb700b4882167ddefbac0791819cf0d6f4fea110/README.md)

> | **GNU `md5sum`**| 1          | –                | 1.945          | 1.0×        | | `fastMD5`   | 1              | 0                | 1.594          | 1.22×       | | `fastMD5`   | 1              | 1                | 0.454          | 4.29×       |
>
> — [github.com/moold/fastMD5/blob/eb700b4882167ddefbac0791819cf0d6f4fea…](https://github.com/moold/fastMD5/blob/eb700b4882167ddefbac0791819cf0d6f4fea110/README.md)

> | **GNU `md5sum`**| **90**     | –                | **179.552**    | **1.0×**    | | `fastMD5`   | 90             | 0                | 141.837        | 1.27×       | | `fastMD5`   | 90             | 1                | 43.649         | 4.11×       | | `fastMD5`   | 90             | 2                | 0.176          | 1020.27×    |
>
> — [github.com/moold/fastMD5/blob/eb700b4882167ddefbac0791819cf0d6f4fea…](https://github.com/moold/fastMD5/blob/eb700b4882167ddefbac0791819cf0d6f4fea110/README.md)

> Wall-clock times were measured using `hyperfine` with three warm-up runs on a single CPU core.
>
> — [github.com/moold/fastMD5/blob/eb700b4882167ddefbac0791819cf0d6f4fea…](https://github.com/moold/fastMD5/blob/eb700b4882167ddefbac0791819cf0d6f4fea110/README.md)

> 0 => hash_full_openssl_md5(path),         1 => hash_full_blake3(path),         _ => hash_sampled_blake3_pread(path, speed, thread.max(1)),
>
> — [github.com/moold/fastMD5/blob/eb700b4882167ddefbac0791819cf0d6f4fea…](https://github.com/moold/fastMD5/blob/eb700b4882167ddefbac0791819cf0d6f4fea110/src/main.rs)

</details>
