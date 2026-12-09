# tomlrs-php (TOML parser for PHP on the toml crate)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered PHP extensions](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PHP extension through ext-php-rs)` · `MIT` · 🔴 abandoned

> An experimental PHP extension exposing the Rust toml crate as parse_toml(); about 18x faster than yosymfony/toml and 3x faster than the fastest pure-PHP parser on the author's file.

| | |
|---|---|
| **Beats** | Pure-PHP TOML packages: yosymfony/toml (the most used), leonelquinteros/php-toml and jamesmoss/toml |
| **Claimed result** | Average time per parse of the example TOML file over 1000 runs: tomlrs-php 0.129 ms vs yosymfony/toml 2.298 ms, leonelquinteros/php-toml 0.847 ms and jamesmoss/toml 0.381 ms; about 17.8x, 6.6x and 3.0x faster (derived from page data) |
| **Workload** | Parse one example TOML file (benchmarks/test.toml) 1,000 times per library and average the time per parse. |
| **Metric** | time per parse |
| **Hardware** | MacBook Pro, 8-core Intel Core i9 at 2.4 GHz, 64 GB |
| **OS** | macOS |
| **Toolchain** | ext-php-rs 0.7.3 with the toml crate; PHP version not stated |
| **Measured** | 2022 |
| **Last commit** | 2022-03-29 |
| **Platforms** | Wherever ext-php-rs 0.7 builds (tested on macOS) |
| **Install** | Build from source (cargo build --release) and load with php -dextension=...; not published on Packagist or PECL |
| **Links** | [repository](https://github.com/jphenow/tomlrs-php) · [benchmark](https://github.com/jphenow/tomlrs-php/blob/a0cfeaa2b4fdfa47810db30fd5074371c2267c08/README.md) |

## Verdict

On the author's example file the extension parses in 0.129 ms against 2.298 ms for yosymfony/toml, about 17.8x, 6.6x against leonelquinteros/php-toml and 3.0x against the fastest PHP parser, jamesmoss/toml (derived from page data). The claim is only 'fast TOML parsing', which the numbers support, but it is a 2022 experiment on one small file that was never published.

**Why tier C:** First-party; the per-library harness is in the repository and the Mac is described, but the PHP version is not given and there is one small input.

## Use it when

- You parse TOML in a hot path and can build and ship your own extension
- As a starting point for a maintained extension

## Skip it when

- You need a maintained, installable package: this one was never published and is abandoned
- TOML parsing is a one-off at boot, where 2 ms does not matter

## How it is fast

The PHP parsers tokenise TOML with regular expressions and string functions in userland code; tomlrs-php reads the file and parses it with the toml crate in native code, then converts the result to a PHP array in one pass.

## What it costs

- A native extension instead of a Composer package
- Only a single parse_toml(path) function; no serialisation

## Problems with the evidence

- One small example file and one machine; PHP version and opcache settings not stated
- Built on ext-php-rs 0.7.3 (2022); expect to port it to a current ext-php-rs and PHP
- The PHP libraries implement older TOML versions than the toml crate, so the parsers do not accept identical input

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> Use Rust to provide fast TOML parsing to PHP.
>
> — [github.com/jphenow/tomlrs-php/blob/a0cfeaa2b4fdfa47810db30fd5074371…](https://github.com/jphenow/tomlrs-php/blob/a0cfeaa2b4fdfa47810db30fd5074371c2267c08/README.md)

> This is somewhat experimental at the moment, but happy to help anyone take it to the next stage.
>
> — [github.com/jphenow/tomlrs-php/blob/a0cfeaa2b4fdfa47810db30fd5074371…](https://github.com/jphenow/tomlrs-php/blob/a0cfeaa2b4fdfa47810db30fd5074371c2267c08/README.md)

> I will not be using PHP professionally for the foreseeable future, so if you'd like to take this project and turn it into a published library please do so.
>
> — [github.com/jphenow/tomlrs-php/blob/a0cfeaa2b4fdfa47810db30fd5074371…](https://github.com/jphenow/tomlrs-php/blob/a0cfeaa2b4fdfa47810db30fd5074371c2267c08/README.md)

> Processor Name: 8-Core Intel Core i9 Processor Speed: 2.4 GHz
>
> — [github.com/jphenow/tomlrs-php/blob/a0cfeaa2b4fdfa47810db30fd5074371…](https://github.com/jphenow/tomlrs-php/blob/a0cfeaa2b4fdfa47810db30fd5074371c2267c08/README.md)

> Memory: 64 GB
>
> — [github.com/jphenow/tomlrs-php/blob/a0cfeaa2b4fdfa47810db30fd5074371…](https://github.com/jphenow/tomlrs-php/blob/a0cfeaa2b4fdfa47810db30fd5074371c2267c08/README.md)

> Running each parser of an example toml file 1000 times and collecting the average time to parse:
>
> — [github.com/jphenow/tomlrs-php/blob/a0cfeaa2b4fdfa47810db30fd5074371…](https://github.com/jphenow/tomlrs-php/blob/a0cfeaa2b4fdfa47810db30fd5074371c2267c08/README.md)

> | `jamesmoss/toml` | 0.381ms |
>
> — [github.com/jphenow/tomlrs-php/blob/a0cfeaa2b4fdfa47810db30fd5074371…](https://github.com/jphenow/tomlrs-php/blob/a0cfeaa2b4fdfa47810db30fd5074371c2267c08/README.md)

> | `leonelquinteros/php-toml` | 0.847ms |
>
> — [github.com/jphenow/tomlrs-php/blob/a0cfeaa2b4fdfa47810db30fd5074371…](https://github.com/jphenow/tomlrs-php/blob/a0cfeaa2b4fdfa47810db30fd5074371c2267c08/README.md)

> | `yosymfony/toml` | 2.298ms |
>
> — [github.com/jphenow/tomlrs-php/blob/a0cfeaa2b4fdfa47810db30fd5074371…](https://github.com/jphenow/tomlrs-php/blob/a0cfeaa2b4fdfa47810db30fd5074371c2267c08/README.md)

> | `tomlrs-php` | 0.129ms |
>
> — [github.com/jphenow/tomlrs-php/blob/a0cfeaa2b4fdfa47810db30fd5074371…](https://github.com/jphenow/tomlrs-php/blob/a0cfeaa2b4fdfa47810db30fd5074371c2267c08/README.md)

</details>
