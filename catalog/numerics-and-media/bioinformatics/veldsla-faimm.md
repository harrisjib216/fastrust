# faimm (mmap indexed FASTA)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟡 stale

> Random access to .fai-indexed FASTA through a memory-mapped file, about 1.9x faster than rust-bio and slightly faster than bedtools nuc for exome GC counting.

| | |
|---|---|
| **Beats** | bedtools nuc and rust-bio's IndexedReader |
| **Claimed result** | GC content of 231_410 exome regions on GRCh38: about 0.7 seconds vs bedtools nuc 0.9s and rust-bio 1.3s |
| **Workload** | Computing GC content of the target regions of an exome (231,410 regions) on the human reference GRCh38, warm page cache |
| **Metric** | wall time |
| **Last commit** | 2025-10-21 |
| **Platforms** | Any platform with mmap (memmap2); Rust >= 1.64 |
| **Install** | cargo add faimm |
| **Links** | [repository](https://github.com/veldsla/faimm) · [documentation](https://docs.rs/faimm/) · [benchmark](https://github.com/veldsla/faimm/blob/70f01cb7d4ce759aad337a8092d79437d5831730/README.md) |

## Verdict

For GC content over 231,410 exome target regions on GRCh38, the author reports about 0.7 s against 0.9 s for bedtools nuc and 1.3 s for rust-bio running the same counting code. A modest, plausible gain from reading a memory-mapped file instead of a buffered reader; the timing code is not published.

**Why tier C:** First-party, approximate single figures with warm cache; no harness, hardware or versions.

## Use it when

- You do many random region lookups on a genome-sized indexed FASTA

## Skip it when

- You need IUPAC validation: bytes outside 64..128 are silently skipped
- You need record-based access without a .fai index

## How it is fast

Maps the whole FASTA and computes byte offsets from the .fai index, so a region view reads straight from the page cache with no internal buffer or copy; the reader is immutable and can be shared across threads.

## What it costs

- Relies on a valid .fai index and does not validate the FASTA

## Problems with the evidence

- Approximate figures with no published harness or machine
- bedtools nuc computes more than GC; the author calls it probably a more sound implementation

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> Calculating the GC content of target regions of an exome (231_410 regions) on the Human reference (GRCh38) takes about 0.7 seconds (warm cache), slightly faster than bedtools nuc (0.9s probably a more sound implementation) and rust-bio (1.3s same implementation as example)
>
> — [github.com/veldsla/faimm/blob/70f01cb7d4ce759aad337a8092d79437d5831…](https://github.com/veldsla/faimm/blob/70f01cb7d4ce759aad337a8092d79437d5831730/README.md)

> The parser uses a simple ASCII mask for allowable characters (64..128), does not apply any IUPAC conversion or validation.
>
> — [github.com/veldsla/faimm/blob/70f01cb7d4ce759aad337a8092d79437d5831…](https://github.com/veldsla/faimm/blob/70f01cb7d4ce759aad337a8092d79437d5831730/README.md)

> Requires Rust >=1.64
>
> — [github.com/veldsla/faimm/blob/70f01cb7d4ce759aad337a8092d79437d5831…](https://github.com/veldsla/faimm/blob/70f01cb7d4ce759aad337a8092d79437d5831730/README.md)

</details>
