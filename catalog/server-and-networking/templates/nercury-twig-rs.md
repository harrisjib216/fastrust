# twig-rs (Twig templates in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [HTML templates](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (PCRE2 in C, from PHP's bundled sources)` · `BSD-3-Clause AND PHP-3.01 AND Zend-2.0 AND MIT` · 🟢 active

> Rust implementation of PHP's Twig that renders byte-identical output; compiles templates about 11x faster than PHP Twig and renders most templates 1.2-4.7x faster, filters and empty loops excepted.

| | |
|---|---|
| **Beats** | PHP Twig 3.31.1 on PHP 8.5.13, both with default CLI settings (OPcache off) and with OPcache plus the tracing JIT |
| **Claimed result** | Linux containers on an AMD Ryzen AI 9 HX 370, medians of three rounds: compiling templates 10.33x to 11.76x faster than PHP Twig (escaping 36.9 µs vs 434.1 µs) and 7.09x to 8.03x faster than PHP with OPcache and the JIT; rendering escaping 284.9 µs vs 1.35 ms (4.74x), inheritance 39.7 vs 82.4 µs (2.07x), loops 309.0 vs 450.2 µs (1.46x), dates 499.6 vs 605.6 µs (1.21x); filters 644.4 vs 633.7 µs (1.02x slower, 1.21x slower than OPcache + JIT); an empty for loop 379.2 vs 158.9 µs (2.39x slower) |
| **Workload** | Six template scenarios (dates, escaping, filters, inheritance, loops, macros) compiled from source and rendered with a warm cache, plus twelve micro templates, with Twig's default options and shared JSON contexts |
| **Metric** | median time per iteration |
| **Hardware** | AMD Ryzen AI 9 HX 370 (12 cores, 24 threads) |
| **OS** | Linux containers under Docker Desktop 28.5 (WSL 2) on Windows 11 Pro; a pinned native Windows run for before/after comparisons |
| **Toolchain** | rustc 1.100.0 (rust:1.100-slim-trixie), release profile opt-level 3, no LTO, criterion 0.8.2; PHP 8.5.13 NTS CLI with Twig 3.31.1 |
| **Measured** | 2026-11-27 |
| **Last commit** | 2026-12-04 |
| **Platforms** | Rust 1.88+ with a C compiler; Linux and Windows measured |
| **Install** | twig = { git = "https://github.com/Nercury/twig-rs" } (0.2.0 is not yet on crates.io; the crates.io twig 0.1.0 is the unrelated 2015 prototype) |
| **Links** | [repository](https://github.com/Nercury/twig-rs) · [benchmark](https://github.com/Nercury/twig-rs/blob/989859f53ff831f3969a24836461f265d4662500/research/benchmarks/README.md) |

## Verdict

With byte-identical output checked on both sides, twig-rs compiled every scenario's templates 10.3-11.8x faster than PHP Twig (7.1-8.0x against OPcache and the JIT) and rendered five of six scenarios faster (1.21x for dates to 4.74x for escaping). The README states the exceptions: rendering with filters is 1.02x slower (1.21x against the JIT) and an empty for loop 2.39x slower.

**Why tier A:** Criterion and PHP benchmark harnesses and the comparison script are in the repository, with the CPU, OS, container images, rustc version and profile settings stated; first-party, run by the project.

## Use it when

- You have Twig templates from a PHP project and want to render them from Rust with the same output.
- Template compilation time matters (many templates, cold starts): compile is about 11x faster than PHP's.

## Skip it when

- Templates are filter-heavy: that scenario renders slightly slower than PHP Twig, and 1.21x slower than PHP with the JIT.
- You are starting fresh in Rust: compiled-template engines or Tera/MiniJinja avoid PHP-compatibility costs; they were not compared.
- You need a crates.io release or a small binary (a release hello world is about 7.5 MB).

## How it is fast

Templates compile to bytecode for a Rust VM rather than to PHP classes; a fusion pass merges frequent instruction sequences (escaped prints, attribute reads, operator-then-store), arrays are reference-counted with copy-on-write and stored hashes, frames cache where each variable was last found, and argument vectors and buffers are reused within a render.

## What it costs

- Needs a C compiler for PCRE2 and pulls in date, Unicode and charset tables.
- Mixed licence (BSD-3-Clause with PHP and Zend licences); the optional iconv crate is LGPL.

## Problems with the evidence

- First-party numbers, measured by the project on one machine shared with other work (runs were gated on idle periods).
- PHP's compile time excludes PHP compiling the generated class, which favours PHP.
- Not compared with Rust template engines, the catalog's default for this category.
- On Windows the system allocator is slower; the project measured 1.05-1.4x gains from mimalloc after its first optimization pass.

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-09</summary>

> | compile/escaping | 33.0 µs | 36.9 µs | 0.89x | 434.1 µs | 275.7 µs | 11.76x faster | 7.47x faster |
>
> — [github.com/Nercury/twig-rs/blob/989859f53ff831f3969a24836461f265d46…](https://github.com/Nercury/twig-rs/blob/989859f53ff831f3969a24836461f265d4662500/research/benchmarks/README.md)

> | compile/inheritance | 126.1 µs | 139.8 µs | 0.90x | 1.44 ms | 990.9 µs | 10.33x faster | 7.09x faster |
>
> — [github.com/Nercury/twig-rs/blob/989859f53ff831f3969a24836461f265d46…](https://github.com/Nercury/twig-rs/blob/989859f53ff831f3969a24836461f265d4662500/research/benchmarks/README.md)

> | compile/macros | 73.1 µs | 78.2 µs | 0.94x | 877.8 µs | 628.3 µs | 11.22x faster | 8.03x faster |
>
> — [github.com/Nercury/twig-rs/blob/989859f53ff831f3969a24836461f265d46…](https://github.com/Nercury/twig-rs/blob/989859f53ff831f3969a24836461f265d4662500/research/benchmarks/README.md)

> | micro/empty_loop | 572.0 µs | 379.2 µs | 1.51x | 158.9 µs | 187.6 µs | 2.39x slower | 2.02x slower |
>
> — [github.com/Nercury/twig-rs/blob/989859f53ff831f3969a24836461f265d46…](https://github.com/Nercury/twig-rs/blob/989859f53ff831f3969a24836461f265d4662500/research/benchmarks/README.md)

> | render/dates | 708.0 µs | 499.6 µs | 1.42x | 605.6 µs | 558.8 µs | 1.21x faster | 1.12x faster |
>
> — [github.com/Nercury/twig-rs/blob/989859f53ff831f3969a24836461f265d46…](https://github.com/Nercury/twig-rs/blob/989859f53ff831f3969a24836461f265d4662500/research/benchmarks/README.md)

> | render/escaping | 441.5 µs | 284.9 µs | 1.55x | 1.35 ms | 1.17 ms | 4.74x faster | 4.12x faster |
>
> — [github.com/Nercury/twig-rs/blob/989859f53ff831f3969a24836461f265d46…](https://github.com/Nercury/twig-rs/blob/989859f53ff831f3969a24836461f265d4662500/research/benchmarks/README.md)

> | render/filters | 767.3 µs | 644.4 µs | 1.19x | 633.7 µs | 534.4 µs | 1.02x slower | 1.21x slower |
>
> — [github.com/Nercury/twig-rs/blob/989859f53ff831f3969a24836461f265d46…](https://github.com/Nercury/twig-rs/blob/989859f53ff831f3969a24836461f265d4662500/research/benchmarks/README.md)

> | render/inheritance | 58.6 µs | 39.7 µs | 1.48x | 82.4 µs | 66.6 µs | 2.07x faster | 1.68x faster |
>
> — [github.com/Nercury/twig-rs/blob/989859f53ff831f3969a24836461f265d46…](https://github.com/Nercury/twig-rs/blob/989859f53ff831f3969a24836461f265d4662500/research/benchmarks/README.md)

> | render/loops | 511.0 µs | 309.0 µs | 1.65x | 450.2 µs | 386.5 µs | 1.46x faster | 1.25x faster |
>
> — [github.com/Nercury/twig-rs/blob/989859f53ff831f3969a24836461f265d46…](https://github.com/Nercury/twig-rs/blob/989859f53ff831f3969a24836461f265d4662500/research/benchmarks/README.md)

> Linux, both engines in containers on the same Docker host; medians per iteration (criterion for twig-rs, `bench.php` for PHP), each the median of three rounds
>
> — [github.com/Nercury/twig-rs/blob/989859f53ff831f3969a24836461f265d46…](https://github.com/Nercury/twig-rs/blob/989859f53ff831f3969a24836461f265d4662500/research/benchmarks/README.md)

> Machine: AMD Ryzen AI 9 HX 370 (12 cores, 24 threads), Windows 11 Pro, Docker Desktop 28.5 (WSL 2 backend, all 24
>
> — [github.com/Nercury/twig-rs/blob/989859f53ff831f3969a24836461f265d46…](https://github.com/Nercury/twig-rs/blob/989859f53ff831f3969a24836461f265d4662500/research/benchmarks/README.md)

> twig-rs: rustc 1.100.0 in `rust:1.100-slim-trixie`, the benchmarks built by `cargo bench --no-run` (release profile:   `opt-level = 3`, no LTO)
>
> — [github.com/Nercury/twig-rs/blob/989859f53ff831f3969a24836461f265d46…](https://github.com/Nercury/twig-rs/blob/989859f53ff831f3969a24836461f265d4662500/research/benchmarks/README.md)

> PHP: the oracle image `twig-oracle:3.31.1` (PHP 8.5.13 NTS CLI, Twig 3.31.1).
>
> — [github.com/Nercury/twig-rs/blob/989859f53ff831f3969a24836461f265d46…](https://github.com/Nercury/twig-rs/blob/989859f53ff831f3969a24836461f265d4662500/research/benchmarks/README.md)

> Both engines produce byte-identical output for every scenario
>
> — [github.com/Nercury/twig-rs/blob/989859f53ff831f3969a24836461f265d46…](https://github.com/Nercury/twig-rs/blob/989859f53ff831f3969a24836461f265d4662500/research/benchmarks/README.md)

> PHP's `compile` time does not include PHP compiling the generated class (an `eval()` or an OPcache miss), which a template pays once more before its first render.
>
> — [github.com/Nercury/twig-rs/blob/989859f53ff831f3969a24836461f265d46…](https://github.com/Nercury/twig-rs/blob/989859f53ff831f3969a24836461f265d4662500/research/benchmarks/README.md)

</details>
