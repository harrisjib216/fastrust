# ziperu (rubyzip-compatible zip library for Ruby on the zip crate)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Ruby gems](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (zip crate; Ruby extension through magnus)` · `MIT` · 🟢 active

> A drop-in rubyzip replacement with a Rust core; 2.5-7.8x faster than rubyzip 3.7 on Linux for reading, inflating, deflating and appending, and up to 16.8x on Windows.

| | |
|---|---|
| **Beats** | rubyzip 3.7.0, the standard Ruby zip library (pure Ruby over Zlib) |
| **Claimed result** | ubuntu-latest (4 cores), Ruby 3.4.12, median of 5: read 1000 x 8 KB deflated entries 110 ms vs 18 ms (6.1x), inflate one 64 MB entry 112 ms vs 38 ms (3.0x), open and list 10000 entries 184 ms vs 75 ms (2.5x), deflate one 64 MB entry 323 ms vs 101 ms (3.2x), append one entry to a 10000-entry archive 1.16 s vs 148 ms (7.8x), Zip::File add 100 files and commit 14 ms vs 8 ms (1.6x). windows-latest: read 1000 entries 11.8x, append 16.8x |
| **Workload** | bench/bench.rb in the Bench workflow: both libraries loaded in one process, each scenario run five times per library alternately (open/list, read and inflate entries, OutputStream writes, extract_all, get_output_stream and commit, appending to a 10,000-entry archive, adding files from disk). |
| **Metric** | time |
| **Hardware** | GitHub-hosted runners: ubuntu-latest (4 cores), macos-latest (5 cores), windows-latest (4 cores) |
| **OS** | Linux, macOS and Windows |
| **Toolchain** | Ruby 3.4.12; ziperu 0.2.3 (zip crate via magnus) vs rubyzip 3.7.0 |
| **Measured** | 2026-11-11 |
| **Last commit** | 2026-12-07 |
| **Platforms** | CRuby 3.1 to 4.0; precompiled for Linux (glibc and musl), macOS and Windows |
| **Install** | gem 'ziperu' (require "zip" aliases Zip = Ziperu for existing rubyzip code) |
| **Links** | [repository](https://github.com/caplanmaor/ziperu) · [documentation](https://rubygems.org/gems/ziperu) · [benchmark](https://github.com/caplanmaor/ziperu/blob/794ec8daa6ee51c2754ba732781413fc01cdfcb6/docs/benchmarks.md) |

## Verdict

Across 15 scenarios on three CI platforms, ziperu 0.2.3 beats rubyzip 3.7.0 in every row: 1.4x to 1.6x when the time goes to files rather than the format, 1.6x to 6.1x for listing, reading and inflating on Linux, and up to 7.8x on Linux (16.8x on Windows) for appending to a large archive. The report itself warns that shared runners are noisy and that only gains over 2x should be read as real; most rows clear that bar.

**Why tier A:** First-party, but the bench script and CI workflow are in the repository, the run is linked, and versions, runner OS and core counts, Ruby version and the median-of-5 alternating method are stated.

## Use it when

- Apps that read, generate or append to zip files with rubyzip (exports, uploads, xlsx/docx tooling)
- Multi-threaded servers, where ziperu releases the GVL during compression and file I/O

## Skip it when

- Adding a few small files: both libraries take about the same time
- Archives are read from arbitrary seekable Ruby IO objects, where the GVL stays held

## How it is fast

Entries are inflated and deflated by the zip crate in Rust with the GVL released, the central directory is parsed once, unchanged entries are copied byte for byte on commit, and a commit that only adds entries appends them in place instead of rewriting the archive, which is where the 8x-17x append gains come from. rubyzip does its bookkeeping in Ruby and rewrites the archive on commit.

## What it costs

- Native dependency in place of a pure-Ruby gem
- API compatibility targets rubyzip 3.7, so code relying on rubyzip internals may differ

## Problems with the evidence

- First-party; shared CI runners are noisy and the report itself says to read 1.2x as 'about the same'
- Measured on ziperu 0.2.3; the current gem is 0.4.x

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> **A drop-in replacement for [rubyzip](https://github.com/rubyzip/rubyzip) with a Rust core.**
>
> — [github.com/caplanmaor/ziperu/blob/794ec8daa6ee51c2754ba732781413fc0…](https://github.com/caplanmaor/ziperu/blob/794ec8daa6ee51c2754ba732781413fc01cdfcb6/README.md)

> ziperu 0.2.3 against rubyzip 3.7.0, both loaded in one process, on GitHub's hosted runners with Ruby 3.4.12
>
> — [github.com/caplanmaor/ziperu/blob/794ec8daa6ee51c2754ba732781413fc0…](https://github.com/caplanmaor/ziperu/blob/794ec8daa6ee51c2754ba732781413fc01cdfcb6/docs/benchmarks.md)

> on 2026-11-11. Each scenario runs five times per library, alternating, and the median is shown. Shared CI machines are noisy: read a 1.2x as "about the same" and anything over 2x as real.
>
> — [github.com/caplanmaor/ziperu/blob/794ec8daa6ee51c2754ba732781413fc0…](https://github.com/caplanmaor/ziperu/blob/794ec8daa6ee51c2754ba732781413fc01cdfcb6/docs/benchmarks.md)

> ## ubuntu-latest (4 cores)
>
> — [github.com/caplanmaor/ziperu/blob/794ec8daa6ee51c2754ba732781413fc0…](https://github.com/caplanmaor/ziperu/blob/794ec8daa6ee51c2754ba732781413fc01cdfcb6/docs/benchmarks.md)

> | open and list 10000 entries | 184 ms | 75 ms | 2.5x | | read 1000 x 8 KB deflated entries | 110 ms | 18 ms | 6.1x |
>
> — [github.com/caplanmaor/ziperu/blob/794ec8daa6ee51c2754ba732781413fc0…](https://github.com/caplanmaor/ziperu/blob/794ec8daa6ee51c2754ba732781413fc01cdfcb6/docs/benchmarks.md)

> | inflate one 64 MB entry | 112 ms | 38 ms | 3.0x |
>
> — [github.com/caplanmaor/ziperu/blob/794ec8daa6ee51c2754ba732781413fc0…](https://github.com/caplanmaor/ziperu/blob/794ec8daa6ee51c2754ba732781413fc01cdfcb6/docs/benchmarks.md)

> | deflate one 64 MB entry (OutputStream) | 323 ms | 101 ms | 3.2x |
>
> — [github.com/caplanmaor/ziperu/blob/794ec8daa6ee51c2754ba732781413fc0…](https://github.com/caplanmaor/ziperu/blob/794ec8daa6ee51c2754ba732781413fc01cdfcb6/docs/benchmarks.md)

> | Zip::File add 100 files and commit | 14 ms | 8 ms | 1.6x |
>
> — [github.com/caplanmaor/ziperu/blob/794ec8daa6ee51c2754ba732781413fc0…](https://github.com/caplanmaor/ziperu/blob/794ec8daa6ee51c2754ba732781413fc01cdfcb6/docs/benchmarks.md)

> | append one entry to a 10000-entry archive | 1.16 s | 148 ms | 7.8x |
>
> — [github.com/caplanmaor/ziperu/blob/794ec8daa6ee51c2754ba732781413fc0…](https://github.com/caplanmaor/ziperu/blob/794ec8daa6ee51c2754ba732781413fc01cdfcb6/docs/benchmarks.md)

> | read 1000 x 8 KB deflated entries | 265 ms | 22 ms | 11.8x |
>
> — [github.com/caplanmaor/ziperu/blob/794ec8daa6ee51c2754ba732781413fc0…](https://github.com/caplanmaor/ziperu/blob/794ec8daa6ee51c2754ba732781413fc01cdfcb6/docs/benchmarks.md)

> | append one entry to a 10000-entry archive | 2.59 s | 154 ms | 16.8x |
>
> — [github.com/caplanmaor/ziperu/blob/794ec8daa6ee51c2754ba732781413fc0…](https://github.com/caplanmaor/ziperu/blob/794ec8daa6ee51c2754ba732781413fc01cdfcb6/docs/benchmarks.md)

> median of 5 runs; ruby 3.4.12 (2026-10-23 revision 366f5fdc00) +PRISM [x86_64-linux]
>
> — [github.com/caplanmaor/ziperu/blob/794ec8daa6ee51c2754ba732781413fc0…](https://github.com/caplanmaor/ziperu/blob/794ec8daa6ee51c2754ba732781413fc01cdfcb6/docs/benchmarks.md)

</details>
