# JsonQ (Rust PHP extension for JSON document storage and queries, against plain PHP)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered PHP extensions](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust (ext-php-rs extension)` · `PHP-3.01` · 🟡 stale

> Rust PHP extension for querying JSON files; its 2-125x-faster-than-PHP table has no source, and its benchmark script times cache hits against re-parsing the file.

| | |
|---|---|
| **Beats** | PHP 8.3's json_decode/json_encode with array functions (array_filter, array_column) over the same file |
| **Claimed result** | README, PHP 8.3, 10K documents, Intel i7-12700K: parse JSON 0.8ms vs 5.2ms (6.5x); find without index 1.2ms vs 12.5ms (10.4x); indexed find 0.1ms vs 12.5ms (125x); aggregate 0.9ms vs 8.7ms (9.7x); write + fsync 1.5ms vs 3.2ms (2.1x) |
| **Workload** | Find, aggregate, JSONPath slice and append operations on a JSON file of 10,000 or 100,000 generated user records |
| **Metric** | milliseconds per operation |
| **Hardware** | Intel i7-12700K (as stated for the README table) |
| **Toolchain** | PHP 8.3 |
| **Last commit** | 2026-05-27 |
| **Platforms** | Linux PHP 8.1+ (PIE, Debian packages) |
| **Install** | pie install mameyugo/jsonq |
| **Links** | [repository](https://github.com/mameyugo/JsonQ) · [benchmark](https://github.com/mameyugo/JsonQ/blob/373a251fcf10ad233ece2d131fb57bccb216ccd4/README.md) |

## Verdict

The README's table (6.5x to 125x faster than 'Pure PHP') has no committed output, and its 'docs/BENCHMARKS.md' link points to a file that is not in the repository. Both benchmark scripts in the repository compare unequally: JsonQ's Store keeps the parsed document cached in memory and reuses it while the file's mtime and inode are unchanged (benchmark.php even labels its read test 'Read (cached)'), while every PHP arm re-reads the file and calls json_decode on each iteration, and the PHP write arm pretty-prints its JSON.

**Why tier D:** First-party table with no generating script or raw output; the committed script measures cache hits against re-parsing and runs five iterations per case.

## Skip it when

- You are choosing it for speed: no like-for-like comparison exists
- Plain PHP code that decodes a file once and keeps the array would avoid the re-parsing the benchmark charges to PHP

## How it is fast

The extension parses the JSON file once with serde_json, keeps the parsed tree in an in-process cache keyed on the file's mtime and inode, and answers queries from it (with optional indexes); the PHP arms in the comparison read and decode the whole file for every call.

## Problems with the evidence

- The linked docs/BENCHMARKS.md does not exist in the repository
- benchmark_v2.php runs 5 iterations at 10K records and 1 at 100K

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> | **Parse JSON** | 0.8ms | 5.2ms | **6.5x faster** | | **Find (no index)** | 1.2ms | 12.5ms | **10.4x faster** | | **Find (indexed)** | 0.1ms | 12.5ms | **125x faster** | | **Aggregate (sum)** | 0.9ms | 8.7ms | **9.7x faster** | | **Complex query** | 2.1ms | 18.3ms | **8.7x faster** | | **Write + fsync** | 1.5ms | 3.2ms | **2.1x faster** |
>
> — [github.com/mameyugo/JsonQ/blob/373a251fcf10ad233ece2d131fb57bccb216…](https://github.com/mameyugo/JsonQ/blob/373a251fcf10ad233ece2d131fb57bccb216ccd4/README.md)

> *Benchmark environment: PHP 8.3, 10K documents, Intel i7-12700K*
>
> — [github.com/mameyugo/JsonQ/blob/373a251fcf10ad233ece2d131fb57bccb216…](https://github.com/mameyugo/JsonQ/blob/373a251fcf10ad233ece2d131fb57bccb216ccd4/README.md)

> [![Performance](https://img.shields.io/badge/Performance-2--10x%20faster-brightgreen)](docs/BENCHMARKS.md)
>
> — [github.com/mameyugo/JsonQ/blob/373a251fcf10ad233ece2d131fb57bccb216…](https://github.com/mameyugo/JsonQ/blob/373a251fcf10ad233ece2d131fb57bccb216ccd4/README.md)

> $pa = bench("PHP array_sum + count", function() use ($phpPath) {         $data = json_decode(file_get_contents($phpPath), true);
>
> — [github.com/mameyugo/JsonQ/blob/373a251fcf10ad233ece2d131fb57bccb216…](https://github.com/mameyugo/JsonQ/blob/373a251fcf10ad233ece2d131fb57bccb216ccd4/examples/benchmark_v2.php)

> $iterations = 5; // Default low
>
> — [github.com/mameyugo/JsonQ/blob/373a251fcf10ad233ece2d131fb57bccb216…](https://github.com/mameyugo/JsonQ/blob/373a251fcf10ad233ece2d131fb57bccb216ccd4/examples/benchmark_v2.php)

> echo "Read (cached):\n";
>
> — [github.com/mameyugo/JsonQ/blob/373a251fcf10ad233ece2d131fb57bccb216…](https://github.com/mameyugo/JsonQ/blob/373a251fcf10ad233ece2d131fb57bccb216ccd4/examples/benchmark.php)

> $pf = bench("PHP array_filter", function() use ($phpPath) {         $data = json_decode(file_get_contents($phpPath), true);
>
> — [github.com/mameyugo/JsonQ/blob/373a251fcf10ad233ece2d131fb57bccb216…](https://github.com/mameyugo/JsonQ/blob/373a251fcf10ad233ece2d131fb57bccb216ccd4/examples/benchmark.php)

> if cached.is_valid(mt, ino) {                     self.metrics.record_cache_hit();
>
> — [github.com/mameyugo/JsonQ/blob/373a251fcf10ad233ece2d131fb57bccb216…](https://github.com/mameyugo/JsonQ/blob/373a251fcf10ad233ece2d131fb57bccb216ccd4/src/store/inner.rs)

</details>
