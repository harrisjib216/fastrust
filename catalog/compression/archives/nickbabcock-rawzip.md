# rawzip (zip archive reader and writer)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Archives (zip, tar)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Zero-dependency zip archive reader and writer; 9x faster than the zip crate at reading 100,000 tiny entries and 5.3x at writing, in its author's benchmark.

| | |
|---|---|
| **Beats** | The zip crate 9.x (zip-rs/zip2) opening, reading and writing an archive in memory; rc-zip 5.4, async_zip 0.0.18 and eazip 0.2.8 in the same run (November 2026) |
| **Claimed result** | rawzip README: 'Untouchable performance' and 'nothing will be faster', results shown as PNG charts. Medians of 100 criterion samples from the committed CSV, in-memory archive of 100,000 one-byte stored entries, reading every entry rawzip reader 2.96 ms and rawzip slice 0.44 ms vs zip 26.6 ms, eazip 22.3 ms, async_zip 42.3 ms and rc_zip 696 ms, reading only the first entry rawzip reader 1.0 µs vs zip 17.6 ms, summing compressed and uncompressed sizes from the central directory rawzip reader 0.43 ms vs zip 26.2 ms, writing 5,000 one-byte entries rawzip 0.54 ms vs zip 2.87 ms and async_zip 0.63 ms, so rawzip is 9.0x (reader) and 60x (slice) faster than zip at extracting all entries, 60x at the central-directory scan and 5.3x at writing (derived from page data) |
| **Workload** | criterion benchmarks in rawzip's compare crate: an archive of 100,000 entries, each the single byte 'x' stored without compression, held in memory; read every entry (with CRC verification for the streaming readers), read only the first, or sum entry sizes from the central directory; and write a 5,000-entry archive with and without timestamp extra fields. |
| **Metric** | time |
| **Toolchain** | cargo bench (criterion 0.8); rustc not stated; zip 9.0+, rc-zip 5.4.1, rc-zip-sync 4.4.2, async_zip 0.0.18, eazip 0.2.8 resolved without a lockfile |
| **Measured** | 2026-11-21 |
| **Last commit** | 2026-12-01 |
| **Platforms** | Any target; the in-memory reader is no_std; MSRV 1.85 |
| **Install** | cargo add rawzip (plus a decompressor such as flate2 or zstd) |
| **Links** | [repository](https://github.com/nickbabcock/rawzip) · [documentation](https://docs.rs/rawzip) · [benchmark](https://github.com/nickbabcock/rawzip/blob/80bd5cec05fe2421e9196b5b74aabc674e302e2e/assets/rawzip-benchmark-data.csv) |

## Verdict

In its author's committed benchmark data rawzip is the fastest of the five libraries on every test: 9x faster than zip at reading all entries through its streaming reader, 60x at scanning the central directory, 5.3x at writing. Every test uses 100,000 (or 5,000 when writing) one-byte stored entries, so it measures archive bookkeeping, where zip builds a full index on open; with real compressed data the decompressor, which rawzip leaves to the caller, does most of the work.

**Why tier C:** First-party, with public criterion benchmark code and the raw per-sample results committed as CSV; no CPU, OS or rustc version is stated, there is no lockfile for the comparison crates, and the README shows the results only as PNG charts. The medians here are computed from the CSV.

## Use it when

- Archives with many entries (tens of thousands or more), where opening and walking the central directory dominates
- You need one or a few entries from a large archive, or want to list sizes without building an index
- You want to choose the deflate or zstd implementation yourself, or need no_std, zero-copy reads from memory

## Skip it when

- Typical archives of a few large compressed files: decompression time is set by the codec you plug in, not by the archive layer
- You want a batteries-included API with built-in compression, extraction to disk and path sanitization: zip does more of that for you
- You need async I/O on top: rawzip is synchronous (async_zip or rc-zip-tokio cover that)

## How it is fast

rawzip does not build an index when it opens an archive: it finds the end-of-central-directory record and then walks central-directory entries lazily through one reused buffer, or zero-copy over a byte slice, without allocating a name or struct per entry. The zip crate parses the whole central directory into an IndexMap of owned entries on open, which on its own took 17.6 ms of the 26.6 ms read-everything run. rawzip also leaves compression to the caller, so it carries no codec layer.

## What it costs

- No built-in compression: you wire in flate2, zstd or another codec yourself
- Zip-bomb limits, symlink safety and duplicate-name checks are the caller's job, as its README lists
- A lower-level API than zip's ZipArchive and ZipWriter

## Problems with the evidence

- First-party benchmark by rawzip's author, whose README says nothing will be faster
- Synthetic archive: every entry is one stored byte, so the tests measure metadata handling, not compression or decompression
- No CPU, OS or rustc version given, and the README notes that 'benchmarks will vary by machine'
- The fastest extraction figure (slice, 60x) skips CRC verification; the streaming reader, which verifies like zip does, is the fair 9x comparison
- Medians computed here from the raw CSV samples; the README shows means in PNG charts

## Evidence

<details>
<summary>17 quotes from the sources, checked 2026-12-08</summary>

> - Pure Rust. Zero dependencies. Zero unsafe. [Untouchable performance](https://github.com/nickbabcock/rawzip#benchmarks).
>
> — [github.com/nickbabcock/rawzip/blob/80bd5cec05fe2421e9196b5b74aabc67…](https://github.com/nickbabcock/rawzip/blob/80bd5cec05fe2421e9196b5b74aabc674e302e2e/README.md)

> If you want to rip through zips as fast as possible, rawzip is for you. Doesn't matter if the zips are 100 GB+ with 200k entries, nothing will be faster.
>
> — [github.com/nickbabcock/rawzip/blob/80bd5cec05fe2421e9196b5b74aabc67…](https://github.com/nickbabcock/rawzip/blob/80bd5cec05fe2421e9196b5b74aabc674e302e2e/README.md)

> !Chart depicting rawzip performance of extracting files from a 100,000-entry archive compared to other Rust zip implementations
>
> — [github.com/nickbabcock/rawzip/blob/80bd5cec05fe2421e9196b5b74aabc67…](https://github.com/nickbabcock/rawzip/blob/80bd5cec05fe2421e9196b5b74aabc674e302e2e/README.md)

> Keep in mind, benchmarks will vary by machine.
>
> — [github.com/nickbabcock/rawzip/blob/80bd5cec05fe2421e9196b5b74aabc67…](https://github.com/nickbabcock/rawzip/blob/80bd5cec05fe2421e9196b5b74aabc674e302e2e/README.md)

> - Zip bombs by implementing maximum compression ratios, maximum file sizes, and checks for overlapping file data
>
> — [github.com/nickbabcock/rawzip/blob/80bd5cec05fe2421e9196b5b74aabc67…](https://github.com/nickbabcock/rawzip/blob/80bd5cec05fe2421e9196b5b74aabc674e302e2e/README.md)

> group,function,value,throughput_num,throughput_type,sample_measured_value,unit,iteration_count
>
> — [github.com/nickbabcock/rawzip/blob/80bd5cec05fe2421e9196b5b74aabc67…](https://github.com/nickbabcock/rawzip/blob/80bd5cec05fe2421e9196b5b74aabc674e302e2e/assets/rawzip-benchmark-data.csv)

> extract,zip,all,1,elements,50751168.0,ns,2
>
> — [github.com/nickbabcock/rawzip/blob/80bd5cec05fe2421e9196b5b74aabc67…](https://github.com/nickbabcock/rawzip/blob/80bd5cec05fe2421e9196b5b74aabc674e302e2e/assets/rawzip-benchmark-data.csv)

> extract,rawzip_reader,all,1,elements,50393366.0,ns,17
>
> — [github.com/nickbabcock/rawzip/blob/80bd5cec05fe2421e9196b5b74aabc67…](https://github.com/nickbabcock/rawzip/blob/80bd5cec05fe2421e9196b5b74aabc674e302e2e/assets/rawzip-benchmark-data.csv)

> write,minimal/zip,,582800,bytes,51304774.0,ns,18
>
> — [github.com/nickbabcock/rawzip/blob/80bd5cec05fe2421e9196b5b74aabc67…](https://github.com/nickbabcock/rawzip/blob/80bd5cec05fe2421e9196b5b74aabc674e302e2e/assets/rawzip-benchmark-data.csv)

> write,minimal/rawzip,,582800,bytes,1083838.0,ns,2
>
> — [github.com/nickbabcock/rawzip/blob/80bd5cec05fe2421e9196b5b74aabc67…](https://github.com/nickbabcock/rawzip/blob/80bd5cec05fe2421e9196b5b74aabc674e302e2e/assets/rawzip-benchmark-data.csv)

> const READ_ENTRIES: usize = 100_000;
>
> — [github.com/nickbabcock/rawzip/blob/80bd5cec05fe2421e9196b5b74aabc67…](https://github.com/nickbabcock/rawzip/blob/80bd5cec05fe2421e9196b5b74aabc674e302e2e/compare/benches/bench.rs)

> const WRITE_ENTRIES: usize = 5_000;
>
> — [github.com/nickbabcock/rawzip/blob/80bd5cec05fe2421e9196b5b74aabc67…](https://github.com/nickbabcock/rawzip/blob/80bd5cec05fe2421e9196b5b74aabc674e302e2e/compare/benches/bench.rs)

> .compression_method(rawzip::CompressionMethod::STORE);
>
> — [github.com/nickbabcock/rawzip/blob/80bd5cec05fe2421e9196b5b74aabc67…](https://github.com/nickbabcock/rawzip/blob/80bd5cec05fe2421e9196b5b74aabc674e302e2e/compare/benches/bench.rs)

> // zip: eager open builds the whole index, then each entry is extracted         // by position.
>
> — [github.com/nickbabcock/rawzip/blob/80bd5cec05fe2421e9196b5b74aabc67…](https://github.com/nickbabcock/rawzip/blob/80bd5cec05fe2421e9196b5b74aabc674e302e2e/compare/benches/bench.rs)

> let mut verifier = zip_entry.verifying_reader(reader);
>
> — [github.com/nickbabcock/rawzip/blob/80bd5cec05fe2421e9196b5b74aabc67…](https://github.com/nickbabcock/rawzip/blob/80bd5cec05fe2421e9196b5b74aabc674e302e2e/compare/benches/bench.rs)

> bytes += zip_entry.data().len() as u64;
>
> — [github.com/nickbabcock/rawzip/blob/80bd5cec05fe2421e9196b5b74aabc67…](https://github.com/nickbabcock/rawzip/blob/80bd5cec05fe2421e9196b5b74aabc674e302e2e/compare/benches/bench.rs)

> zip = { version = "9.0" }
>
> — [github.com/nickbabcock/rawzip/blob/80bd5cec05fe2421e9196b5b74aabc67…](https://github.com/nickbabcock/rawzip/blob/80bd5cec05fe2421e9196b5b74aabc674e302e2e/compare/Cargo.toml)

</details>
