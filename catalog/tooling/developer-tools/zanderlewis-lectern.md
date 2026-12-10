# Lectern (composer-rs), a Rust rewrite of PHP's Composer

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> A Rust Composer replacement whose 15-220x speedups over Composer come largely from answering search, show and outdated from a local cache that Composer revalidates online.

| | |
|---|---|
| **Beats** | Composer (PHP's standard dependency manager), version not recorded, run with --quiet --no-interaction on the same project |
| **Claimed result** | hyperfine, warm caches, mean ms (Lectern vs Composer): install 53.4 vs 1212.7 (22.7x); update 44.5 vs 775.3 (17.4x); search 4.8 vs 581.6 (121.2x); show 6.9 vs 129.3 (18.7x); outdated 10.8 vs 2374.7 (219.9x); licenses 5.8 vs 146.9 (25.3x); status 3.9 vs 109.1 (28.0x); require 53.8 vs 816.8 (15.2x); remove 43.4 vs 664.9 (15.3x) |
| **Workload** | A three-dependency PHP project (monolog/monolog ^3.0, guzzlehttp/guzzle ^7.2, phpunit/phpunit ^10.0) set up once by Lectern; nine CLI commands timed with hyperfine (2 warmups and 5 runs, or 1 and 3 for require/remove), install with vendor/ and composer.lock deleted before each run. |
| **Metric** | wall time |
| **OS** | Linux (the script uses GNU sed -i) |
| **Toolchain** | cargo build --release; Composer and PHP versions not recorded |
| **Measured** | 2025-10-06 |
| **Last commit** | 2026-02-03 |
| **Platforms** | Linux; other platforms not stated |
| **Install** | cargo install lectern (0.0.2, October 2025) |
| **Links** | [repository](https://github.com/zanderlewis/lectern) · [documentation](https://docs.rs/crate/lectern/0.0.2) · [benchmark](https://docs.rs/crate/lectern/0.0.2/source/BENCHMARK.md) |

## Verdict

The 15x to 220x speedups (install 53.4 ms vs 1212.7 ms, outdated 10.8 ms vs 2374.7 ms, search 4.8 ms vs 581.6 ms) compare a tool answering from its own disk cache with one that asks Packagist. Lectern 0.0.2 caches Packagist search results for 2 hours and package metadata for 12 hours and checks that cache before any request, while Composer revalidates its metadata over the network on each run. The largest ratios (search, outdated) are the commands that are almost pure network round-trips in Composer, so they measure cache freshness policy rather than Rust. Nothing in the report records hardware, versions or how much of Composer's own behaviour Lectern implements.

**Why tier C:** First-party. The hyperfine script (bench.sh) and the test composer.json ship in the 0.0.2 crate, but the report omits hardware and both tools' versions, and the GitHub repository has since been rewritten (renamed composer-rs, history restarted in February 2026) so the benchmarked code survives only in the crates.io package.

## Use it when

- Experimenting with faster read-only Composer queries (show, licenses, status) on a machine where a slightly stale package list is acceptable

## Skip it when

- You need Composer's exact resolution, plugin and script behaviour; 0.0.2 is an early rewrite with no stated parity
- You need search or outdated to reflect Packagist right now: results can be up to 2 or 12 hours old

## How it is fast

A native binary with no PHP interpreter start-up, async HTTP for Packagist, and an in-memory plus on-disk cache of Packagist responses (search results kept 2 hours, package metadata 12 hours) that is consulted before any network request.

## What it costs

- Faster answers come with staleness: search results and package metadata are served from cache for hours

## Problems with the evidence

- Only one 0.0.2 release (October 2025); the repository was later renamed composer-rs and its history restarted, so the benchmarked code is only in the crates.io package
- Hardware, OS and Composer/PHP versions are not in the report even though bench.sh has placeholders for the versions
- Composer was not given an equivalent offline mode (for example COMPOSER_DISABLE_NETWORK or a local Packagist mirror), so network latency is part of every Composer number
- A seven-day dependency-resolution cache is defined in cache.rs but not called anywhere in 0.0.2, so install still resolves

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-09</summary>

> Generated on: 2025-10-06 14:55:17
>
> — [docs.rs/crate/lectern/0.0.2/source/BENCHMARK.md](https://docs.rs/crate/lectern/0.0.2/source/BENCHMARK.md)

> Warm cache conditions for both tools
>
> — [docs.rs/crate/lectern/0.0.2/source/BENCHMARK.md](https://docs.rs/crate/lectern/0.0.2/source/BENCHMARK.md)

> | install | 53.4 | 1212.7 | 22.7x |
>
> — [docs.rs/crate/lectern/0.0.2/source/BENCHMARK.md](https://docs.rs/crate/lectern/0.0.2/source/BENCHMARK.md)

> | update | 44.5 | 775.3 | 17.4x |
>
> — [docs.rs/crate/lectern/0.0.2/source/BENCHMARK.md](https://docs.rs/crate/lectern/0.0.2/source/BENCHMARK.md)

> | search | 4.8 | 581.6 | 121.2x |
>
> — [docs.rs/crate/lectern/0.0.2/source/BENCHMARK.md](https://docs.rs/crate/lectern/0.0.2/source/BENCHMARK.md)

> | show | 6.9 | 129.3 | 18.7x |
>
> — [docs.rs/crate/lectern/0.0.2/source/BENCHMARK.md](https://docs.rs/crate/lectern/0.0.2/source/BENCHMARK.md)

> | outdated | 10.8 | 2374.7 | 219.9x |
>
> — [docs.rs/crate/lectern/0.0.2/source/BENCHMARK.md](https://docs.rs/crate/lectern/0.0.2/source/BENCHMARK.md)

> | licenses | 5.8 | 146.9 | 25.3x |
>
> — [docs.rs/crate/lectern/0.0.2/source/BENCHMARK.md](https://docs.rs/crate/lectern/0.0.2/source/BENCHMARK.md)

> | status | 3.9 | 109.1 | 28.0x |
>
> — [docs.rs/crate/lectern/0.0.2/source/BENCHMARK.md](https://docs.rs/crate/lectern/0.0.2/source/BENCHMARK.md)

> | require | 53.8 | 816.8 | 15.2x |
>
> — [docs.rs/crate/lectern/0.0.2/source/BENCHMARK.md](https://docs.rs/crate/lectern/0.0.2/source/BENCHMARK.md)

> | remove | 43.4 | 664.9 | 15.3x |
>
> — [docs.rs/crate/lectern/0.0.2/source/BENCHMARK.md](https://docs.rs/crate/lectern/0.0.2/source/BENCHMARK.md)

> --prepare "rm -rf vendor composer.lock"
>
> — [docs.rs/crate/lectern/0.0.2/source/bench.sh](https://docs.rs/crate/lectern/0.0.2/source/bench.sh)

> "monolog/monolog": "^3.0",
>
> — [docs.rs/crate/lectern/0.0.2/source/bench.sh](https://docs.rs/crate/lectern/0.0.2/source/bench.sh)

> "$COMPOSER search monolog --quiet"
>
> — [docs.rs/crate/lectern/0.0.2/source/bench.sh](https://docs.rs/crate/lectern/0.0.2/source/bench.sh)

> const SEARCH_TTL: Duration = Duration::from_secs(7200); // 2 hours for search results
>
> — [docs.rs/crate/lectern/0.0.2/source/src/core/cache.rs](https://docs.rs/crate/lectern/0.0.2/source/src/core/cache.rs)

> const PACKAGE_INFO_TTL: Duration = Duration::from_secs(43200); // 12 hours for package info
>
> — [docs.rs/crate/lectern/0.0.2/source/src/core/cache.rs](https://docs.rs/crate/lectern/0.0.2/source/src/core/cache.rs)

> // First check cache for all packages
>
> — [docs.rs/crate/lectern/0.0.2/source/src/resolver/packagist.rs](https://docs.rs/crate/lectern/0.0.2/source/src/resolver/packagist.rs)

> let cache_key = format!("search:{query}");
>
> — [docs.rs/crate/lectern/0.0.2/source/src/resolver/packagist.rs](https://docs.rs/crate/lectern/0.0.2/source/src/resolver/packagist.rs)

</details>
