# pks / packs (packwerk reimplementation)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Rust reimplementation of the packwerk Rails boundary checker, about 10-13x faster on a whole codebase and 12-29x on a single file.

| | |
|---|---|
| **Beats** | packwerk, Shopify's Ruby gem for package boundaries in Rails monoliths (run with and without Spring) |
| **Claimed result** | Whole codebase, hot cache: pks update 2.219 s vs bin/packwerk update 21.439 s (9.66x) and DISABLE_SPRING=1 29.653 s (13.37x); single file: pks check 579.9 ms vs 6749.6 ms (11.64x) and 16693.2 ms (28.79x); README: "Currently ~10-20x as fast as the ruby implementation" |
| **Workload** | packwerk update over a whole Rails monolith and check of one file, hot cache, hyperfine |
| **Metric** | wall time (hyperfine mean) |
| **Toolchain** | cargo build --release (rust-toolchain 1.81) |
| **Last commit** | 2026-02-24 |
| **Platforms** | macOS (x86_64, aarch64), Linux x86_64 |
| **Install** | cargo install pks (or the release binaries) |
| **Links** | [repository](https://github.com/alexevanczuk/packs) · [documentation](https://docs.rs/pks) · [benchmark](https://github.com/alexevanczuk/packs/blob/953d016a8cf7aa1a813391f29de969289404c6f5/BENCHMARKS.md) |

## Verdict

hyperfine on a large Rails app shows pks update at 2.219 s against 21.439 s for packwerk with Spring (9.66x) and 29.653 s without (13.37x), and a single-file check at 579.9 ms against 6749.6 ms and 16693.2 ms (11.64x and 28.79x). That supports the README's "currently ~10-20x"; the 20x heading is a goal it reaches only on single files without Spring.

**Why tier C:** First-party hyperfine tables with a public benchmark script, but on an unnamed private codebase and machine, with no date; warm cache only.

## Use it when

- Large Rails monoliths using packwerk, where update/check runs in CI or editor hooks

## Skip it when

- You rely on packwerk behaviour pks does not reproduce (verify outputs match first, as the README asks)

## How it is fast

A compiled binary that parses Ruby files in parallel and caches per-file references, without booting the Rails app or Ruby VM that packwerk needs.

## What it costs

- A separate implementation that must track packwerk behaviour

## Problems with the evidence

- Single private codebase on an unnamed machine
- Hot cache only; cold-cache times are not reported
- The --experimental-parser mode is slower (2.506 s, 1041.3 ms)

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> ## Run 20x faster than `packwerk` on most projects
>
> — [github.com/alexevanczuk/packs/blob/953d016a8cf7aa1a813391f29de96928…](https://github.com/alexevanczuk/packs/blob/953d016a8cf7aa1a813391f29de969289404c6f5/README.md)

> - Currently ~10-20x as fast as the ruby implementation.
>
> — [github.com/alexevanczuk/packs/blob/953d016a8cf7aa1a813391f29de96928…](https://github.com/alexevanczuk/packs/blob/953d016a8cf7aa1a813391f29de969289404c6f5/README.md)

> Note that benchmarks are done with cache only.
>
> — [github.com/alexevanczuk/packs/blob/953d016a8cf7aa1a813391f29de96928…](https://github.com/alexevanczuk/packs/blob/953d016a8cf7aa1a813391f29de969289404c6f5/BENCHMARKS.md)

> | `../pks/target/release/pks update` | 2.219 ± 0.221 | 2.049 | 2.469 | 1.00 |
>
> — [github.com/alexevanczuk/packs/blob/953d016a8cf7aa1a813391f29de96928…](https://github.com/alexevanczuk/packs/blob/953d016a8cf7aa1a813391f29de969289404c6f5/BENCHMARKS.md)

> | `DISABLE_SPRING=1 bin/packwerk update` | 29.653 ± 2.329 | 27.122 | 31.706 | 13.37 ± 1.70 |
>
> — [github.com/alexevanczuk/packs/blob/953d016a8cf7aa1a813391f29de96928…](https://github.com/alexevanczuk/packs/blob/953d016a8cf7aa1a813391f29de969289404c6f5/BENCHMARKS.md)

> | `bin/packwerk update` | 21.439 ± 2.535 | 19.080 | 24.120 | 9.66 ± 1.49 |
>
> — [github.com/alexevanczuk/packs/blob/953d016a8cf7aa1a813391f29de96928…](https://github.com/alexevanczuk/packs/blob/953d016a8cf7aa1a813391f29de969289404c6f5/BENCHMARKS.md)

> | `../pks/target/release/pks check config/initializers/inflections.rb` | 579.9 ± 22.7 | 564.6 | 606.0 | 1.00 |
>
> — [github.com/alexevanczuk/packs/blob/953d016a8cf7aa1a813391f29de96928…](https://github.com/alexevanczuk/packs/blob/953d016a8cf7aa1a813391f29de969289404c6f5/BENCHMARKS.md)

> | `DISABLE_SPRING=1 bin/packwerk check config/initializers/inflections.rb` | 16693.2 ± 455.8 | 16361.6 | 17213.0 | 28.79 ± 1.37 |
>
> — [github.com/alexevanczuk/packs/blob/953d016a8cf7aa1a813391f29de96928…](https://github.com/alexevanczuk/packs/blob/953d016a8cf7aa1a813391f29de969289404c6f5/BENCHMARKS.md)

> | `bin/packwerk check config/initializers/inflections.rb` | 6749.6 ± 106.0 | 6658.2 | 6865.8 | 11.64 ± 0.49 |
>
> — [github.com/alexevanczuk/packs/blob/953d016a8cf7aa1a813391f29de96928…](https://github.com/alexevanczuk/packs/blob/953d016a8cf7aa1a813391f29de969289404c6f5/BENCHMARKS.md)

> | `../pks/target/release/pks --experimental-parser update` | 2.506 ± 0.260 | 2.316 | 2.803 | 1.13 ± 0.16 |
>
> — [github.com/alexevanczuk/packs/blob/953d016a8cf7aa1a813391f29de96928…](https://github.com/alexevanczuk/packs/blob/953d016a8cf7aa1a813391f29de969289404c6f5/BENCHMARKS.md)

</details>
