# rocket-file-cache (in-memory file cache for Rocket)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [In-memory caches](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> Size-bounded in-memory file cache for Rocket 0.4 that served a 1 MB file 11.3x faster than NamedFile, but only 2.2-3.4x faster for 5-10 MB files.

| | |
|---|---|
| **Beats** | Rocket's NamedFile, opening and reading the file from the filesystem on every request (no application cache) |
| **Claimed result** | AWS EC2 t2 micro (82 MB/s HDD): 1 MB file 79,397 ns from the cache vs 893,447 ns via NamedFile; 5 MB 724,262 vs 1,605,741 ns; 10 MB 1,444,068 vs 4,908,544 ns. A 1 MB miss costs 806,821 ns, and 1,379,925 ns in a 1000-entry cache. Hits are 11.3x, 2.2x and 3.4x faster (derived from page data). |
| **Workload** | Fetch a 1, 5 or 10 MB file and read it fully into a Vec, either from the cache (after one warm-up get) or by opening it with NamedFile each iteration |
| **Metric** | time per fetch (ns/iter) |
| **Hardware** | AWS EC2 t2.micro instance (82 MB/s HDD) |
| **Toolchain** | nightly cargo bench (version not stated) |
| **Measured** | 2017-11 |
| **Last commit** | 2019-01-11 |
| **Platforms** | Rocket 0.4 applications |
| **Install** | cargo add rocket-file-cache |
| **Links** | [repository](https://github.com/hgzimmerman/rocket-file-cache) · [documentation](https://docs.rs/rocket-file-cache) · [benchmark](https://github.com/hgzimmerman/rocket-file-cache/blob/8fdcbb7b8bf304536048d54108d5d582ea64e928/README.md) |

## Verdict

Cache hits were 11.3x faster than NamedFile for a 1 MB file but only 2.2x and 3.4x for 5 MB and 10 MB, and the benchmark rereads one freshly written file, so NamedFile was served from the OS page cache rather than the 82 MB/s disk the README cites: the gap is open/read syscalls plus copying, not disk speed. Misses cost up to 1.4 ms with 1000 entries, and the crate is tied to Rocket 0.4 and unmaintained.

**Why tier C:** First-party libtest benchmarks in the crate with the machine named (AWS EC2 t2.micro); no rustc version, and the numbers date from 2017.

## Use it when

- A Rocket 0.4 app serves a small set of small static files under heavy load

## Skip it when

- You are on current Rocket or another framework; use a reverse proxy or the OS page cache
- Files are large or rarely repeated, where misses cost more than reading directly

## How it is fast

Hot files are kept as byte buffers in a concurrent map with size limits and access-count based eviction, so a hit skips the open, metadata and read syscalls that NamedFile makes on every request.

## What it costs

- Memory held by the process in addition to the page cache
- A miss is slower than reading directly, and gets slower as the cache grows

## Problems with the evidence

- The test file is written just before the benchmark, so NamedFile reads hit the page cache; the HDD speed in the README does not apply
- Duplicates data the OS page cache already holds
- 2017 numbers; the crate was later ported to Rocket 0.4 and then left

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> Running the bench tests on an AWS EC2 t2 micro instance (82 MB/s HDD) returned these results:
>
> — [github.com/hgzimmerman/rocket-file-cache/blob/8fdcbb7b8bf304536048d…](https://github.com/hgzimmerman/rocket-file-cache/blob/8fdcbb7b8bf304536048d54108d5d582ea64e928/README.md)

> test cache::tests::cache_get_10mb                       ... bench:   1,444,068 ns/iter (+/- 251,467) test cache::tests::cache_get_1mb                        ... bench:      79,397 ns/iter (+/- 4,613)
>
> — [github.com/hgzimmerman/rocket-file-cache/blob/8fdcbb7b8bf304536048d…](https://github.com/hgzimmerman/rocket-file-cache/blob/8fdcbb7b8bf304536048d54108d5d582ea64e928/README.md)

> test cache::tests::cache_get_5mb                        ... bench:     724,262 ns/iter (+/- 7,751)
>
> — [github.com/hgzimmerman/rocket-file-cache/blob/8fdcbb7b8bf304536048d…](https://github.com/hgzimmerman/rocket-file-cache/blob/8fdcbb7b8bf304536048d54108d5d582ea64e928/README.md)

> test cache::tests::cache_miss_1mb                       ... bench:     806,821 ns/iter (+/- 19,731) test cache::tests::cache_miss_1mb_from_1000_entry_cache ... bench:   1,379,925 ns/iter (+/- 25,118)
>
> — [github.com/hgzimmerman/rocket-file-cache/blob/8fdcbb7b8bf304536048d…](https://github.com/hgzimmerman/rocket-file-cache/blob/8fdcbb7b8bf304536048d54108d5d582ea64e928/README.md)

> test cache::tests::named_file_read_10mb                 ... bench:   4,908,544 ns/iter (+/- 581,408) test cache::tests::named_file_read_1mb                  ... bench:     893,447 ns/iter (+/- 18,354) test cache::tests::named_file_read_5mb                  ... bench:   1,605,741 ns/iter (+/- 41,418)
>
> — [github.com/hgzimmerman/rocket-file-cache/blob/8fdcbb7b8bf304536048d…](https://github.com/hgzimmerman/rocket-file-cache/blob/8fdcbb7b8bf304536048d54108d5d582ea64e928/README.md)

> It can be seen that on a server with slow disk reads, small file access times are vastly improved versus the disk.
>
> — [github.com/hgzimmerman/rocket-file-cache/blob/8fdcbb7b8bf304536048d…](https://github.com/hgzimmerman/rocket-file-cache/blob/8fdcbb7b8bf304536048d54108d5d582ea64e928/README.md)

> let named_file = CachedFile::from(NamedFile::open(&path_1m).unwrap());
>
> — [github.com/hgzimmerman/rocket-file-cache/blob/8fdcbb7b8bf304536048d…](https://github.com/hgzimmerman/rocket-file-cache/blob/8fdcbb7b8bf304536048d54108d5d582ea64e928/src/cache.rs)

> let path_1m = create_test_file(&temp_dir, MEG1, FILE_MEG1);
>
> — [github.com/hgzimmerman/rocket-file-cache/blob/8fdcbb7b8bf304536048d…](https://github.com/hgzimmerman/rocket-file-cache/blob/8fdcbb7b8bf304536048d54108d5d582ea64e928/src/cache.rs)

</details>
