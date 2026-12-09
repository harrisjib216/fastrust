# logjar (searchable compressed log archives)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Zstandard, LZ4, Snappy and Brotli](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Template-based log archiver: 20-165x compression, smaller than xz -9 on all 12 LogHub sets, and grep without full decompression ~9-23x faster than gzip -dc | grep.

| | |
|---|---|
| **Beats** | General-purpose compressors on the raw log files (gzip -9, xz -9, zstd -19 through the same zstd library logjar uses), and for search `gzip -dc \| grep` (zgrep-style) |
| **Claimed result** | Compression ratio (original/compressed), gzip -9 / xz -9 / zstd -19 / logjar: HDFS 1.5 GiB 10.6x / 16.5x / 16.1x / 28.8x; BGL 708.8 MiB 12.9x / 22.9x / 21.7x / 25.6x; Zookeeper 25.9x / 29.6x / 39.0x / 165.3x; OpenStack 12.4x / 16.1x / 16.7x / 20.4x; Hadoop 20.5x / 38.1x / 42.8x / 93.5x. Search on HDFS: one block id 0.9 s vs 7.9 s for gzip -dc \| grep (0.2 s for grep on the cached raw file); 'Exception' 0.4 s vs 9.2 s (0.15 s raw). README: '20-165x smaller', 'typically about 2x smaller than xz -9', 'Against any compressed baseline, logjar is 10-20x faster' |
| **Workload** | scripts/bench.sh packs each LogHub dataset (Zenodo record 8196385) with logjar at its default level (zstd 9 inside its columnar segments) and compresses the same file with gzip -9, xz -9 -T1 and zstd -19, checking a byte-for-byte round trip; search counts matches for literal, glob and regex queries on the 1.5 GiB, 11.2M-line HDFS_v1 log against decompress-and-grep and against grep on the raw file. |
| **Metric** | compression ratio, pack time, query time |
| **Hardware** | Not stated beyond 8 threads |
| **OS** | Windows 11 |
| **Toolchain** | cargo build --release; rustc version not stated |
| **Measured** | 2026-11 |
| **Last commit** | 2026-11-08 |
| **Platforms** | Release binaries for Linux x86_64 and arm64, macOS arm64 and Windows x86_64; also a Rust library |
| **Install** | cargo install logjar |
| **Links** | [repository](https://github.com/zaydmulani09/logjar) · [documentation](https://docs.rs/logjar) · [benchmark](https://github.com/zaydmulani09/logjar/blob/8cc8faff667d95cd081ed4b5a4dbad26096e3111/README.md) |

## Verdict

On the 12 LogHub datasets logjar's ratio beats xz -9 and zstd -19 on every one, from 1.12x (BGL) to 5.6x (Zookeeper) smaller than xz output, and a selective grep over the 1.5 GiB HDFS archive took 0.9 s against 7.9 s for gzip -dc | grep. The README is candid that grepping the uncompressed file from page cache (0.2 s) is still faster.

**Why tier C:** First-party; scripts/bench.sh and the public LogHub datasets make the ratio table reproducible, but the machine is described only as Windows 11 with 8 threads, with no CPU model or rustc version.

## Use it when

- Archiving large volumes of machine-generated logs (printf-style lines) that you occasionally need to grep
- Selective searches (an id, an error string, a time window) over archives you would otherwise zgrep

## Skip it when

- Logs are hot and you grep them constantly: grep on the raw cached file was 0.2 s vs logjar's 0.9 s
- Lines are mostly unique values (UUIDs, request ids) or carry mid-line timestamps: OpenStack and BGL gained only 1.27x and 1.12x over xz -9
- Queries match most lines: the README says those cost about as much as decompressing the lines

## How it is fast

Following CLP and LogGrep, each line is split into a static template plus typed variables; templates are stored once and variables go into columnar zstd segments, which is why the ratio beats byte-level compressors. A query is compiled to a Glushkov automaton and run symbolically over each template, so segments and templates that cannot match are skipped without decoding any line.

## What it costs

- A new archive format readable only by logjar
- Packing costs time (12.2 s for the 1.5 GiB HDFS log at the default level, about twice that at -l 19)

## Problems with the evidence

- First-party, one Windows machine with no CPU model; search timings are single runs
- The search table compares against gzip -dc | grep, not zstd -dc | grep or a zstd-seekable archive, which would decompress several times faster than gzip
- Version 0.1.0 with its own file format; LogHub datasets are the standard set the template approach was designed around

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-08</summary>

> logjar packs log files 20-165x smaller (typically about 2x smaller than `xz -9`), keeps them byte-for-byte lossless, and greps them **without decompressing them**
>
> — [github.com/zaydmulani09/logjar/blob/8cc8faff667d95cd081ed4b5a4dbad2…](https://github.com/zaydmulani09/logjar/blob/8cc8faff667d95cd081ed4b5a4dbad26096e3111/README.md)

> Measured with `scripts/bench.sh` on [LogHub](https://github.com/logpai/loghub) (Zenodo record 8196385). Ratio is original size divided by compressed size; higher is better. zstd uses the same library logjar uses, at its strongest standard level. logjar runs at its default level (zstd 9 inside), and every row is checked to round-trip byte for byte.
>
> — [github.com/zaydmulani09/logjar/blob/8cc8faff667d95cd081ed4b5a4dbad2…](https://github.com/zaydmulani09/logjar/blob/8cc8faff667d95cd081ed4b5a4dbad26096e3111/README.md)

> | Zookeeper | 9.9 MiB | 25.9x | 29.6x | 39.0x | **165.3x** | 0.5s |
>
> — [github.com/zaydmulani09/logjar/blob/8cc8faff667d95cd081ed4b5a4dbad2…](https://github.com/zaydmulani09/logjar/blob/8cc8faff667d95cd081ed4b5a4dbad26096e3111/README.md)

> | OpenStack (normal2) | 38.6 MiB | 12.4x | 16.1x | 16.7x | **20.4x** | 1.6s | | Hadoop | 46.3 MiB | 20.5x | 38.1x | 42.8x | **93.5x** | 1.7s |
>
> — [github.com/zaydmulani09/logjar/blob/8cc8faff667d95cd081ed4b5a4dbad2…](https://github.com/zaydmulani09/logjar/blob/8cc8faff667d95cd081ed4b5a4dbad26096e3111/README.md)

> | BGL | 708.8 MiB | 12.9x | 22.9x | 21.7x | **25.6x** | 10.0s | | HDFS (v1) | 1.5 GiB | 10.6x | 16.5x | 16.1x | **28.8x** | 12.2s |  Windows 11, 8 threads (the default). Pack time includes reading the input.
>
> — [github.com/zaydmulani09/logjar/blob/8cc8faff667d95cd081ed4b5a4dbad2…](https://github.com/zaydmulani09/logjar/blob/8cc8faff667d95cd081ed4b5a4dbad26096e3111/README.md)

> | `blk_-1608999687919862906 ` (one block id, 268 lines) | 0.9s | 7.9s | 0.2s | | `Exception` (3,722 lines) | 0.4s | 9.2s | 0.15s |
>
> — [github.com/zaydmulani09/logjar/blob/8cc8faff667d95cd081ed4b5a4dbad2…](https://github.com/zaydmulani09/logjar/blob/8cc8faff667d95cd081ed4b5a4dbad26096e3111/README.md)

> The honest summary: grepping the raw file from a warm page cache is faster than logjar, and always will be for simple literals, since it's a memchr over bytes already in RAM. That file takes 28x the disk, though. Against any compressed baseline, logjar is 10-20x faster, and the more selective the query, the bigger the gap.
>
> — [github.com/zaydmulani09/logjar/blob/8cc8faff667d95cd081ed4b5a4dbad2…](https://github.com/zaydmulani09/logjar/blob/8cc8faff667d95cd081ed4b5a4dbad26096e3111/README.md)

> xzs=$(xz -9 -T1 -c "$f" | wc -c)
>
> — [github.com/zaydmulani09/logjar/blob/8cc8faff667d95cd081ed4b5a4dbad2…](https://github.com/zaydmulani09/logjar/blob/8cc8faff667d95cd081ed4b5a4dbad26096e3111/scripts/bench.sh)

</details>
