# rabbit-rs (RabbitMQ extension and Laravel queue driver)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered PHP extensions](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust (PHP extension through ext-php-rs; AMQP via lapin)` · `MIT` · 🟢 active

> A Rust RabbitMQ client for PHP whose ~8-11x win over php-amqplib comes from push versus basic_get polling in Laravel workers; on like-for-like consume it is 1.36x amqplib and slower than ext-amqp.

| | |
|---|---|
| **Beats** | php-amqplib 3.7.4 (the usual Composer AMQP client, and Laravel's RabbitMQ driver base) and ext-amqp 2.2.0 (PECL, on librabbitmq) |
| **Claimed result** | Messages/s, median of 5 interleaved cycles, rabbit-rs / php-amqplib / ext-amqp: confirmed publish 15,562 / 38,550 / 54,208; push consume with manual ACK, prefetch 128: 26,135 / 19,165 / 44,233 (rabbit-rs 1.36× amqplib); Laravel-worker shape, where the PHP drivers poll with basic_get: 16,518 / 1,520 / 1,677. README: 12 963 vs 2 255 ops/s against php-amqplib on that worker shape |
| **Workload** | 1024-byte persistent messages on a durable classic queue of a 3-node RabbitMQ 4.2.9 cluster in Docker: 50k confirmed publishes in batches of 256, 50k push-consumed with manual ACKs, and a 10k-message Laravel queue worker drain; 1 warmup cycle excluded. |
| **Metric** | throughput (messages per second) |
| **Hardware** | Apple M2 Max (Mac14,6), 12 cores, 32 GB; broker cluster in Docker under colima |
| **OS** | macOS 26.6.2 |
| **Toolchain** | PHP 8.5.6 (rabbit-rs, php-amqplib) and 8.4.21 (ext-amqp); rabbit-rs 0.3.12 release cdylib; RabbitMQ 4.2.9 |
| **Measured** | 2026-10-25 |
| **Last commit** | 2026-12-06 |
| **Platforms** | PHP 8.2-8.5 on Linux x86_64/ARM64 (NTS and ZTS) and macOS ARM64 (NTS); CLI, FPM and Octane |
| **Install** | pie install goopil/rabbit-rs-native; composer require goopil/rabbit-rs-laravel for the Laravel queue driver |
| **Links** | [repository](https://github.com/Goopil/php-rabbit-rs) · [documentation](https://github.com/Goopil/php-rabbit-rs/blob/dc72b2c3378747e75849b829323129b53cd6e1ec/README.md) · [benchmark](https://github.com/Goopil/php-rabbit-rs/blob/dc72b2c3378747e75849b829323129b53cd6e1ec/BENCHMARK.md) |

## Verdict

The README's 12,963 vs 2,255 ops/s is a workload where php-amqplib polls with basic_get while rabbit-rs gets pushed deliveries; the project's own three-way benchmark says so and finds that with every driver on push consume rabbit-rs is 1.36x php-amqplib and behind ext-amqp (26,135 vs 44,233 msg/s), and that confirmed publish is its weakest case (15,562 vs 38,550 and 54,208). The large gain is real for Laravel's default worker shape, not for consuming in general.

**Why tier A:** First-party, but with a one-command public harness, interleaved cycles, archived raw JSON, pinned broker image and driver versions, and the machine stated; it publishes its negative results.

## Use it when

- Laravel queue workers on RabbitMQ that currently drain with basic_get
- You want publisher confirms, recovery and at-least-once delivery handled in one native client

## Skip it when

- Publish-heavy workloads with confirms, where php-amqplib and ext-amqp were 2.5-3.5x faster
- You already use ext-amqp with push consumption, which led the raw consume test

## How it is fast

The extension keeps a pushed subscription with a prefetch window open in a native runtime and hands messages to PHP as they arrive, while Laravel's stock AMQP worker shape fetches one message per basic_get round trip. Where both sides push, the difference shrinks to the per-message overhead of decoding frames in Rust rather than PHP.

## What it costs

- A native extension (PIE or Homebrew) instead of a Composer-only library
- Bounded in-memory replay buffer; no crash durability for unconfirmed publishes

## Problems with the evidence

- The README headline compares push with polling, as the project's own benchmark page explains
- Measured on a laptop with the broker cluster in Docker; ext-amqp ran on PHP 8.4, the others on 8.5

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> rabbit-rs reaches **12 963 ops/s against 2 255 ops/s** for php-amqplib on the same session
>
> — [github.com/Goopil/php-rabbit-rs/blob/dc72b2c3378747e75849b829323129…](https://github.com/Goopil/php-rabbit-rs/blob/dc72b2c3378747e75849b829323129b53cd6e1ec/README.md)

> php-amqplib pulls one `basic_get` per message, rabbit-rs runs a pushed subscription with prefetch 64 and manual acks
>
> — [github.com/Goopil/php-rabbit-rs/blob/dc72b2c3378747e75849b829323129…](https://github.com/Goopil/php-rabbit-rs/blob/dc72b2c3378747e75849b829323129b53cd6e1ec/README.md)

> ## Summary (median of 5 interleaved cycles, 2026-10-25, msg/s)
>
> — [github.com/Goopil/php-rabbit-rs/blob/dc72b2c3378747e75849b829323129…](https://github.com/Goopil/php-rabbit-rs/blob/dc72b2c3378747e75849b829323129b53cd6e1ec/BENCHMARK.md)

> | Publish, confirmed (50k × 1024 B, batches of 256) | 15,562 | 38,550 | **54,208** |
>
> — [github.com/Goopil/php-rabbit-rs/blob/dc72b2c3378747e75849b829323129…](https://github.com/Goopil/php-rabbit-rs/blob/dc72b2c3378747e75849b829323129b53cd6e1ec/BENCHMARK.md)

> | Consume, push, manual ACK, prefetch 128 (50k × 1024 B) | 26,135 | 19,165 | **44,233** |
>
> — [github.com/Goopil/php-rabbit-rs/blob/dc72b2c3378747e75849b829323129…](https://github.com/Goopil/php-rabbit-rs/blob/dc72b2c3378747e75849b829323129b53cd6e1ec/BENCHMARK.md)

> | Consume, Laravel-worker shape (10k × 1024 B, prefetch 64) | **16,518** | 1,520 | 1,677 |
>
> — [github.com/Goopil/php-rabbit-rs/blob/dc72b2c3378747e75849b829323129…](https://github.com/Goopil/php-rabbit-rs/blob/dc72b2c3378747e75849b829323129b53cd6e1ec/BENCHMARK.md)

> rabbit-rs is 1.36× amqplib — and ext-amqp leads the cell.
>
> — [github.com/Goopil/php-rabbit-rs/blob/dc72b2c3378747e75849b829323129…](https://github.com/Goopil/php-rabbit-rs/blob/dc72b2c3378747e75849b829323129b53cd6e1ec/BENCHMARK.md)

> It measures polling vs push, not raw consume speed.
>
> — [github.com/Goopil/php-rabbit-rs/blob/dc72b2c3378747e75849b829323129…](https://github.com/Goopil/php-rabbit-rs/blob/dc72b2c3378747e75849b829323129b53cd6e1ec/BENCHMARK.md)

> **Confirmed publish is rabbit-rs' weakest cell** (15.6k vs 38.6k / 54.2k on
>
> — [github.com/Goopil/php-rabbit-rs/blob/dc72b2c3378747e75849b829323129…](https://github.com/Goopil/php-rabbit-rs/blob/dc72b2c3378747e75849b829323129b53cd6e1ec/BENCHMARK.md)

> | PHP | 8.5.6 (rabbit-rs + amqplib), 8.4.21 (ext-amqp — pecl amqp ships for 8.4 locally) |
>
> — [github.com/Goopil/php-rabbit-rs/blob/dc72b2c3378747e75849b829323129…](https://github.com/Goopil/php-rabbit-rs/blob/dc72b2c3378747e75849b829323129b53cd6e1ec/BENCHMARK.md)

> | Hardware | Apple M2 Max (Mac14,6), 12 cores, 32 GB, macOS 26.6.2, Docker 29.2.1 in colima (Virtualization.framework, virtiofs) |
>
> — [github.com/Goopil/php-rabbit-rs/blob/dc72b2c3378747e75849b829323129…](https://github.com/Goopil/php-rabbit-rs/blob/dc72b2c3378747e75849b829323129b53cd6e1ec/BENCHMARK.md)

</details>
