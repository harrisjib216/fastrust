# @jvitormelo/anyzip (in-memory zip/7z/rar extraction in Rust for Node and Bun, against fflate, libarchive-wasm and bsdtar)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Archives (zip, tar)](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `(MIT OR Apache-2.0) AND LicenseRef-UnRAR` · 🟢 active

> Hardened in-memory zip, 7z and rar extraction in Rust for Node and Bun: about 3x fflate on zips under Node, 4x libarchive-wasm on 7z, without spawning bsdtar.

| | |
|---|---|
| **Beats** | fflate 0.8.3 (the common pure-JavaScript zip library) for zip, libarchive-wasm 1.2.0 for 7z and rar, and spawning bsdtar 3.8.11 |
| **Claimed result** | AMD Ryzen 7 5800X, Node 26.13.0, p50: m8_windows.zip (5.92 MB) 14.8 ms against fflate 42.0 ms, bsdtar 28.7 ms, libarchive-wasm 19.1 ms; l4_windows.zip (13.68 MB) 34.2 ms against fflate 102.9 ms; copied_a0.7z 30.8 ms against libarchive-wasm 133.5 ms and bsdtar 78.2 ms (0.39×); Bun 1.4.4: l4_windows.zip 33.5 ms against fflate 469.1 ms |
| **Workload** | Extracting real zip, 7z and rar archives of PDFs (0.21 to 13.68 MB) from bytes in memory to bytes in memory, sequentially and in bursts of 50 |
| **Metric** | p50 and p99 extraction time; MB/s; peak RSS |
| **Hardware** | AMD Ryzen 7 5800X (8 cores / 16 threads), 32 GB |
| **OS** | Linux 7.3 (CachyOS) |
| **Toolchain** | Node 26.13.0, Bun 1.4.4; fflate 0.8.3, libarchive-wasm 1.2.0, bsdtar 3.8.11 |
| **Measured** | 2026-11-11 |
| **Last commit** | 2026-11-11 |
| **Platforms** | Node.js and Bun via N-API, and a Rust crate |
| **Install** | npm install @jvitormelo/anyzip |
| **Links** | [repository](https://github.com/jvitormelo/anyzip) · [documentation](https://www.npmjs.com/package/@jvitormelo/anyzip) · [benchmark](https://github.com/jvitormelo/anyzip/blob/4a85c155c96bfdc2ec37d2390054779bd85779bc/bench/BASELINE.md) |

## Verdict

The committed baseline backs the direction but not the '3–7× faster than fflate' range under Node: p50 extraction of real PDF zips is 14.8 ms against 42.0 ms and 34.2 ms against 102.9 ms (about 2.8x and 3.0x) and 2.4x on a 0.21 MB zip, derived from page data. The 7x-plus figures come from Bun, where fflate itself is much slower (469.1 ms against 33.5 ms). The 7z and bsdtar claims hold (copied_a0.7z 30.8 ms against libarchive-wasm's 133.5 ms and bsdtar's 78.2 ms).

**Why tier A:** Bench script and corpus builder are in the repository, and the baseline states the date, CPU, memory, OS, Node.js, Bun and every competitor's version. First-party.

## Use it when

- You extract user-uploaded zip, 7z or rar archives in serverless functions on Node or Bun
- You need hostile-archive limits and correct legacy filename encodings

## Skip it when

- You need to run in the browser: fflate works there, this does not
- You cannot accept the UnRAR licence that comes with rar support

## How it is fast

Decompression runs natively on the libuv thread pool (on Bun, across all available cores) instead of fflate's inflate in JavaScript or libarchive compiled to WebAssembly on the main thread, and extracted entries are handed back as Buffers without copying.

## What it costs

- rar support links the UnRAR library and its licence
- Higher peak RSS than bsdtar in bursts

## Problems with the evidence

- Under Node the zip speedup over fflate is about 2.4x to 3.0x, below the README's 3–7× (derived from page data)
- Solid 7z archives are close to bsdtar (l4_solid.7z 213.8 ms against 244.3 ms)
- Single machine, first-party

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-09</summary>

> Extracts zip, 7z and rar from bytes in memory, for Node and Bun (N-API) and Rust.
>
> — [github.com/jvitormelo/anyzip/blob/4a85c155c96bfdc2ec37d2390054779bd…](https://github.com/jvitormelo/anyzip/blob/4a85c155c96bfdc2ec37d2390054779bd85779bc/README.md)

> - zip: about 1.5× faster than bsdtar and 3–7× faster than fflate. - 7z: about 2× faster than libarchive-wasm.
>
> — [github.com/jvitormelo/anyzip/blob/4a85c155c96bfdc2ec37d2390054779bd…](https://github.com/jvitormelo/anyzip/blob/4a85c155c96bfdc2ec37d2390054779bd85779bc/README.md)

> 2026-11-11, AMD Ryzen 7 5800X (8 cores / 16 threads), 32 GB, Linux 7.3 (CachyOS). Node 26.13.0, Bun 1.4.4, bsdtar 3.8.11 (libarchive, liblzma 5.8.3), libarchive-wasm 1.2.0, fflate 0.8.3.
>
> — [github.com/jvitormelo/anyzip/blob/4a85c155c96bfdc2ec37d2390054779bd…](https://github.com/jvitormelo/anyzip/blob/4a85c155c96bfdc2ec37d2390054779bd85779bc/bench/BASELINE.md)

> | s2_windows.zip | 0.21 | anyzip | 2 | 0.22 | 0.7 | 1.1 | 343 | 7 | 116 | 124 |
>
> — [github.com/jvitormelo/anyzip/blob/4a85c155c96bfdc2ec37d2390054779bd…](https://github.com/jvitormelo/anyzip/blob/4a85c155c96bfdc2ec37d2390054779bd85779bc/bench/BASELINE.md)

> | s2_windows.zip | 0.21 | fflate | 2 | 0.22 | 1.7 | 7.3 | 131 | 80 | 116 | 119 |
>
> — [github.com/jvitormelo/anyzip/blob/4a85c155c96bfdc2ec37d2390054779bd…](https://github.com/jvitormelo/anyzip/blob/4a85c155c96bfdc2ec37d2390054779bd85779bc/bench/BASELINE.md)

> | m8_windows.zip | 5.92 | anyzip | 8 | 6.81 | 14.8 | 17.2 | 460 | 199 | 172 | 193 |
>
> — [github.com/jvitormelo/anyzip/blob/4a85c155c96bfdc2ec37d2390054779bd…](https://github.com/jvitormelo/anyzip/blob/4a85c155c96bfdc2ec37d2390054779bd85779bc/bench/BASELINE.md)

> | m8_windows.zip | 5.92 | bsdtar | 8 | 6.81 | 28.7 | 35.2 | 237 | 469 | 151 | 217 | | m8_windows.zip | 5.92 | libarchive-wasm | 8 | 6.81 | 19.1 | 22.3 | 357 | 954 | 193 | 191 | | m8_windows.zip | 5.92 | fflate | 8 | 6.81 | 42.0 | 50.9 | 162 | 2086 | 153 | 154 | | l4_windows.zip | 13.68 | anyzip | 4 | 15.50 | 34.2 | 36.3 | 454 | 456 | 201 | 299 |
>
> — [github.com/jvitormelo/anyzip/blob/4a85c155c96bfdc2ec37d2390054779bd…](https://github.com/jvitormelo/anyzip/blob/4a85c155c96bfdc2ec37d2390054779bd85779bc/bench/BASELINE.md)

> | l4_windows.zip | 13.68 | fflate | 4 | 15.50 | 102.9 | 148.7 | 151 | 5113 | 180 | 180 |
>
> — [github.com/jvitormelo/anyzip/blob/4a85c155c96bfdc2ec37d2390054779bd…](https://github.com/jvitormelo/anyzip/blob/4a85c155c96bfdc2ec37d2390054779bd85779bc/bench/BASELINE.md)

> | copied_a0.7z | 3.32 | anyzip | 2 | 3.95 | 30.8 | 35.7 | 128 | 568 | 181 | 251 |
>
> — [github.com/jvitormelo/anyzip/blob/4a85c155c96bfdc2ec37d2390054779bd…](https://github.com/jvitormelo/anyzip/blob/4a85c155c96bfdc2ec37d2390054779bd85779bc/bench/BASELINE.md)

> | copied_a0.7z | 3.32 | libarchive-wasm | 2 | 3.95 | 133.5 | 137.7 | 30 | 6677 | 140 | 170 |
>
> — [github.com/jvitormelo/anyzip/blob/4a85c155c96bfdc2ec37d2390054779bd…](https://github.com/jvitormelo/anyzip/blob/4a85c155c96bfdc2ec37d2390054779bd85779bc/bench/BASELINE.md)

> copied_a0.7z: 30.8 ms vs 78.2 ms = 0.39× (Node)
>
> — [github.com/jvitormelo/anyzip/blob/4a85c155c96bfdc2ec37d2390054779bd…](https://github.com/jvitormelo/anyzip/blob/4a85c155c96bfdc2ec37d2390054779bd85779bc/bench/BASELINE.md)

> | l4_windows.zip | 13.68 | anyzip | 4 | 15.50 | 33.5 | 36.3 | 463 | 176 | 144 | 441 |
>
> — [github.com/jvitormelo/anyzip/blob/4a85c155c96bfdc2ec37d2390054779bd…](https://github.com/jvitormelo/anyzip/blob/4a85c155c96bfdc2ec37d2390054779bd85779bc/bench/BASELINE.md)

> | l4_windows.zip | 13.68 | fflate | 4 | 15.50 | 469.1 | 544.6 | 33 | 14232 | 107 | 183 |
>
> — [github.com/jvitormelo/anyzip/blob/4a85c155c96bfdc2ec37d2390054779bd…](https://github.com/jvitormelo/anyzip/blob/4a85c155c96bfdc2ec37d2390054779bd85779bc/bench/BASELINE.md)

> | l4_solid.7z | 11.00 | anyzip | 4 | 15.50 | 213.8 | 227.9 | 73 | 2827 | 215 | 315 | | l4_solid.7z | 11.00 | anyzip-each | 4 | 15.50 | 223.2 | 236.4 | 69 | 3009 | 168 | 253 | | l4_solid.7z | 11.00 | bsdtar | 4 | 15.50 | 244.3 | 272.3 | 63 | 1243 | 146 | 177 |
>
> — [github.com/jvitormelo/anyzip/blob/4a85c155c96bfdc2ec37d2390054779bd…](https://github.com/jvitormelo/anyzip/blob/4a85c155c96bfdc2ec37d2390054779bd85779bc/bench/BASELINE.md)

> "license": "(MIT OR Apache-2.0) AND LicenseRef-UnRAR",
>
> — [github.com/jvitormelo/anyzip/blob/4a85c155c96bfdc2ec37d2390054779bd…](https://github.com/jvitormelo/anyzip/blob/4a85c155c96bfdc2ec37d2390054779bd85779bc/npm/package.json)

</details>
