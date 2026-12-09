# cyclic-poly-23 (cyclic polynomial rolling hash, against the adler32 crate)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Checksums and fast hashes](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Cohen's cyclic-polynomial (buzhash-style) rolling hash: 7x faster than adler32's rolling mode, slower than Adler32 on whole blocks.

| | |
|---|---|
| **Beats** | The adler32 crate's RollingAdler32 (remove + update per byte for rolling; from_buffer for whole blocks) |
| **Claimed result** | Rolling 1000-byte window over 1 MB: Cyclic Poly 32bit 1254 MB/sec, 64bit 1048 vs Adler32 170 (7.4x, derived from page data). Single block: 2127 vs Adler32 2562 MB/sec (Adler32 faster). README headline: around 5 times faster |
| **Workload** | Roll a 1000-byte window over 1,000,000 random bytes; and hash a single 1 MB block |
| **Metric** | MB/sec reported by easybench |
| **Hardware** | A laptop (model not stated) |
| **Last commit** | 2025-09-20 |
| **Platforms** | Any (no_std-friendly pure Rust) |
| **Install** | cargo add cyclic-poly-23 |
| **Links** | [repository](https://code.alienscience.org/alienscience/cyclic-poly-23) · [documentation](https://docs.rs/cyclic-poly-23) · [benchmark](https://code.alienscience.org/alienscience/cyclic-poly-23/raw/commit/8c41b3a3adfbc148788c9e1668967198b8a15acc/README.md) |

## Verdict

For a sliding window the cyclic polynomial is 7.4x faster than RollingAdler32 in the author's table (1254 vs 170 MB/sec, derived from page data), more than the README's 'around 5 times'; for hashing a whole block Adler32 is faster (2562 vs 2127 MB/sec), as the README says. The adler32 crate's rolling update does modular arithmetic per byte, so the comparison is fair but against a slow rolling baseline; gear hashes used by FastCDC are the usual fast choice for chunking.

**Why tier C:** First-party; the easybench harness is in the repo and runs both hashes on the same random buffer, but the machine is only 'a laptop' and no toolchain is given.

## Use it when

- You need a rolling and decomposable hash over a sliding window (n-gram hashing, block matching)

## Skip it when

- Hashing whole blocks: Adler32 (or crc32fast) was faster
- Content-defined chunking where the fastcdc crate's gear hash already fits

## How it is fast

Each slide is a rotate, two table lookups and two XORs; Adler32's rolling remove/update needs modular reductions per byte.

## What it costs

- Cyclic polynomial hashes have weaker distribution guarantees than cryptographic or 64-bit mixing hashes; the repo ships a collision test

## Problems with the evidence

- Baseline is the adler32 crate's RollingAdler32, not a gear or Rabin-Karp hash
- Hardware and toolchain unstated

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> | Cyclic Poly 32bit | 1254   | | Cyclic Poly 64bit | 1048   | | Adler32           | 170    |
>
> — [code.alienscience.org/alienscience/cyclic-poly-23/raw/commit/8c41b3…](https://code.alienscience.org/alienscience/cyclic-poly-23/raw/commit/8c41b3a3adfbc148788c9e1668967198b8a15acc/README.md)

> | Cyclic Poly 32bit | 2127   | | Cyclic Poly 64bit | 2126   | | Adler32           | 2562   |
>
> — [code.alienscience.org/alienscience/cyclic-poly-23/raw/commit/8c41b3…](https://code.alienscience.org/alienscience/cyclic-poly-23/raw/commit/8c41b3a3adfbc148788c9e1668967198b8a15acc/README.md)

> The rolling hash calculation is around 5 times faster than Adler32.
>
> — [code.alienscience.org/alienscience/cyclic-poly-23/raw/commit/8c41b3…](https://code.alienscience.org/alienscience/cyclic-poly-23/raw/commit/8c41b3a3adfbc148788c9e1668967198b8a15acc/README.md)

> Performance comparisons were done on a laptop and are relative to the [adler32 crate](https://docs.rs/adler32/latest/adler32/).
>
> — [code.alienscience.org/alienscience/cyclic-poly-23/raw/commit/8c41b3…](https://code.alienscience.org/alienscience/cyclic-poly-23/raw/commit/8c41b3a3adfbc148788c9e1668967198b8a15acc/README.md)

> adler32.remove(blocksize, v[i - blocksize]);         adler32.update(v[i]);
>
> — [code.alienscience.org/alienscience/cyclic-poly-23/raw/commit/8c41b3…](https://code.alienscience.org/alienscience/cyclic-poly-23/raw/commit/8c41b3a3adfbc148788c9e1668967198b8a15acc/benches/bench.rs)

</details>
