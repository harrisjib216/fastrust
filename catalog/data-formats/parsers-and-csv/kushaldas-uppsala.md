# Uppsala

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Parsers and CSV](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `BSD-2-Clause` · 🟢 active

> Zero-dependency pure-Rust XML parser with DOM, XPath 1.0 and XSD 1.1 validation that parses 8x to 16x faster than libxml2 in its own harness.

| | |
|---|---|
| **Beats** | libxml2 2.16.0 (C) parsing to a DOM through xmlReadMemory, built -O3 -march=native |
| **Claimed result** | Namespace-aware DOM parse vs libxml2 xmlReadMemory, median, EPYC 7551 VM: 7.77x to 15.60x faster on nine test inputs, e.g. SAML metadata aggregate 840.1 us vs 8.901 ms (10.60x) and Atom feed archive 773.1 us vs 12.064 ms (15.60x); real SAML files 8.36x to 10.90x, with the 90.06 MB eduGAIN aggregate at 108.5 ms vs 906.6 ms (8.36x). Core Ultra 7 155H laptop: 8.52x to 13.35x on the nine inputs; 90.46 MB eduGAIN 166.8 ms vs 1,201.4 ms (7.21x) |
| **Workload** | In-memory parse of SAML assertions and metadata, an Atom feed, a SOAP batch and libxml2's own test files (3.4 KB to 90 MB) into a DOM; file I/O and process start excluded |
| **Metric** | median parse time (ratio is libxml2 time over Uppsala time; above 1 is faster) |
| **Hardware** | AMD EPYC 7551 (4 vCPU VM, pinned to one CPU); Intel Core Ultra 7 155H laptop |
| **OS** | Debian 13 (server) |
| **Toolchain** | rustc 1.97.0, cargo build --release with RUSTFLAGS='-C target-cpu=native'; libxml2 built -O3 -DNDEBUG -fno-semantic-interposition -march=native |
| **Measured** | 2026-12-07 |
| **Last commit** | 2026-12-07 |
| **Platforms** | portable; AVX2/BMI1/BMI2 and SSE2 scanners chosen at runtime on x86_64, scalar fallback elsewhere |
| **Install** | cargo add uppsala |
| **Links** | [repository](https://github.com/kushaldas/uppsala) · [documentation](https://docs.rs/uppsala) · [benchmark](https://github.com/kushaldas/uppsala/blob/fd4d6b385c886a5379e8f3a4bddd8c68b1cba8c9/docs/performance.md) |

## Verdict

Across nine synthetic and five real SAML inputs, the namespace-aware DOM parse was 7.8x to 15.6x faster than libxml2 on the server and 8.5x to 13.4x on a laptop, and the large inputs (where shared-VM noise matters least) still show 8x to 16x. The harness, compiler flags and rustc version are published.

**Why tier A:** In-repo performance harness with the exact build commands, rustc 1.97.0, libxml2 commit and C flags, CPU pinning and sample counts; first-party, partly on a shared VM.

## Use it when

- You parse SAML or other namespace-heavy XML in Rust and want a DOM, XPath and XSD validation without linking libxml2
- You process large XML aggregates (federation metadata, feeds) on x86_64 servers

## Skip it when

- You need complete XSLT 1.0: the README calls its XSLT support minimal
- Your target is not x86_64: other architectures use the scalar fallback and no numbers are published for it

## How it is fast

It parses straight into a flat compact-arena DOM, finding structural characters 64 bytes at a time with a runtime-dispatched AVX2/BMI1/BMI2 bitmask scanner (SSE2 scanners otherwise), so long text runs and ASCII-heavy markup are skipped in bulk instead of byte by byte.

## What it costs

- Turning off namespace resolution is faster still, but SAML users are told to keep it on
- The compact-arena DOM is Uppsala's own API, not a libxml2-compatible one

## Problems with the evidence

- First-party numbers; the server is a shared VM where inputs under 30 KB vary by up to 2x between runs, so the large rows are the reliable ones
- Built with target-cpu=native on both sides; a portable build was not measured
- The performance doc records an earlier 2x regression that went unnoticed for three months because the table was not re-measured

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-08</summary>

> The tables below compare release builds (`RUSTFLAGS='-C target-cpu=native'`) of Uppsala 0.12.2 (`5c7e1c15`) against a local static release build of libxml2 2.16.0 (`c8eaf223`, `-O3 -DNDEBUG -fno-semantic-interposition -march=native`), called directly through `xmlReadMemory` on an AMD EPYC 7551 server (4 vCPU VM, Debian 13, pinned with `taskset -c 0`).
>
> — [github.com/kushaldas/uppsala/blob/fd4d6b385c886a5379e8f3a4bddd8c68b…](https://github.com/kushaldas/uppsala/blob/fd4d6b385c886a5379e8f3a4bddd8c68b1cba8c9/README.md)

> | SAML medium | 8.9 KB | 23.8 us | 19.2 us | 184.6 us | 7.77x | 9.62x |
>
> — [github.com/kushaldas/uppsala/blob/fd4d6b385c886a5379e8f3a4bddd8c68b…](https://github.com/kushaldas/uppsala/blob/fd4d6b385c886a5379e8f3a4bddd8c68b1cba8c9/README.md)

> | SAML metadata aggregate | 666.3 KB | 840.1 us | 613.7 us | 8.901 ms | 10.60x | 14.50x | | Atom feed archive | 848.2 KB | 773.1 us | 734.4 us | 12.064 ms | 15.60x | 16.43x |
>
> — [github.com/kushaldas/uppsala/blob/fd4d6b385c886a5379e8f3a4bddd8c68b…](https://github.com/kushaldas/uppsala/blob/fd4d6b385c886a5379e8f3a4bddd8c68b1cba8c9/README.md)

> | `swamid-2.0-test.xml` | 6.78 MB | 7.040 ms | 5.006 ms | 76.695 ms | 10.90x | 15.32x | | `edugain-v2.xml` (eduGAIN aggregate) | 90.06 MB | 108.5 ms | 74.4 ms | 906.6 ms | 8.36x | 12.19x |
>
> — [github.com/kushaldas/uppsala/blob/fd4d6b385c886a5379e8f3a4bddd8c68b…](https://github.com/kushaldas/uppsala/blob/fd4d6b385c886a5379e8f3a4bddd8c68b1cba8c9/README.md)

> Measured 2026-12-07 on `main` (commit `5c7e1c15`, Uppsala `0.12.2`)
>
> — [github.com/kushaldas/uppsala/blob/fd4d6b385c886a5379e8f3a4bddd8c68b…](https://github.com/kushaldas/uppsala/blob/fd4d6b385c886a5379e8f3a4bddd8c68b1cba8c9/docs/performance.md)

> - Uppsala: `RUSTFLAGS='-C target-cpu=native' cargo build --release` (`rustc 1.97.0`   on the server)
>
> — [github.com/kushaldas/uppsala/blob/fd4d6b385c886a5379e8f3a4bddd8c68b…](https://github.com/kushaldas/uppsala/blob/fd4d6b385c886a5379e8f3a4bddd8c68b1cba8c9/docs/performance.md)

> This VM is shared; timings for inputs under 30 KB vary by up to 2x between runs
>
> — [github.com/kushaldas/uppsala/blob/fd4d6b385c886a5379e8f3a4bddd8c68b…](https://github.com/kushaldas/uppsala/blob/fd4d6b385c886a5379e8f3a4bddd8c68b1cba8c9/docs/performance.md)

> ### Laptop: Intel Core Ultra 7 155H, 101 samples
>
> — [github.com/kushaldas/uppsala/blob/fd4d6b385c886a5379e8f3a4bddd8c68b…](https://github.com/kushaldas/uppsala/blob/fd4d6b385c886a5379e8f3a4bddd8c68b1cba8c9/docs/performance.md)

> | Atom feed archive | 848.2 KB | 897.8 us | 865.5 us | 5.069 ms | 7.841 ms | 11.987 ms | 13.35x | 13.85x |
>
> — [github.com/kushaldas/uppsala/blob/fd4d6b385c886a5379e8f3a4bddd8c68b…](https://github.com/kushaldas/uppsala/blob/fd4d6b385c886a5379e8f3a4bddd8c68b1cba8c9/docs/performance.md)

> | libxml2 `comps_0.xml` | 607.9 KB | 1.277 ms | 1.180 ms | 4.684 ms | 7.369 ms | 10.883 ms | 8.52x | 9.22x |
>
> — [github.com/kushaldas/uppsala/blob/fd4d6b385c886a5379e8f3a4bddd8c68b…](https://github.com/kushaldas/uppsala/blob/fd4d6b385c886a5379e8f3a4bddd8c68b1cba8c9/docs/performance.md)

> On the same laptop, a 90.46 MB eduGAIN aggregate (`edugain-v2.xml`, 5 samples) parsed in **166.8 ms** (no-ns **141.7 ms**) vs **1,201.4 ms** for libxml2 (**7.21x** ns / **8.48x** no-ns).
>
> — [github.com/kushaldas/uppsala/blob/fd4d6b385c886a5379e8f3a4bddd8c68b…](https://github.com/kushaldas/uppsala/blob/fd4d6b385c886a5379e8f3a4bddd8c68b1cba8c9/docs/performance.md)

> ADR 0019 records a 2x regression that went unnoticed for three months
>
> — [github.com/kushaldas/uppsala/blob/fd4d6b385c886a5379e8f3a4bddd8c68b…](https://github.com/kushaldas/uppsala/blob/fd4d6b385c886a5379e8f3a4bddd8c68b1cba8c9/docs/performance.md)

> **XSLT 1.0 support** We have minimal support for XSLT 1.0
>
> — [github.com/kushaldas/uppsala/blob/fd4d6b385c886a5379e8f3a4bddd8c68b…](https://github.com/kushaldas/uppsala/blob/fd4d6b385c886a5379e8f3a4bddd8c68b1cba8c9/README.md)

</details>
