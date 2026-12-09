# hopper (disk-backed unbounded mpsc channel)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Channels](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🔴 abandoned

> Unbounded mpsc channel that pages overflow to disk to keep memory bounded; by its own account 30% to 70x slower than std's mpsc.

| | |
|---|---|
| **Beats** | std::sync::mpsc |
| **Claimed result** | Slower than the default: from 30% slower than std::sync::mpsc up to 70x worse, depending on configuration options and disk IO speed (no figures or setup published). |
| **Workload** | Sending values through the channel and receiving them, compared with std::sync::mpsc (benches/stdlib_comparison.rs) |
| **Metric** | relative throughput |
| **Measured** | 2018-02 |
| **Last commit** | 2021-10-27 |
| **Platforms** | Any platform with a writable directory for the overflow files |
| **Install** | cargo add hopper |
| **Links** | [repository](https://github.com/postmates/hopper) · [documentation](https://docs.rs/hopper) · [benchmark](https://github.com/postmates/hopper/blob/05833ce5b514a7897e65ca8b134228e570cbc300/README.md) |

## Verdict

As a speed choice it loses to the default: the README says its own benchmarks run from 30% slower than std's mpsc up to 70x worse, depending on configuration and disk speed. Its purpose is bounded memory with disk overflow, not throughput, and the repository is archived in favour of a fork.

**Why tier D:** A first-party range with no figures; a std comparison benchmark ships in benches/, but no results, hardware or toolchain are published.

## Use it when

- Producers can outrun the consumer, inputs must not be dropped, and memory has to stay bounded

## Skip it when

- Throughput matters: std's mpsc is faster by the README's own account
- You need the queue to survive restarts: hopper does not preserve writes across restarts

## How it is fast

It does not aim to be faster: values go to an in-memory buffer and, once that is full, are serialized to append-only queue files on disk, trading throughput for bounded memory.

## What it costs

- Only one exclusive Sender and one exclusive Receiver touch the disk files at a time, which limits concurrency
- Without max_disk_files the overflow can fill the disk

## Problems with the evidence

- The 30% to 70x range comes with no figures, hardware or setup
- The repository is archived and the README points to a fork

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> Hopper ships with benchmarks. We've seen performance only 30% slower than stdlib's mpsc all the way up to 70x worse, depending on configuration options, disk IO speeds and the like.
>
> — [github.com/postmates/hopper/blob/05833ce5b514a7897e65ca8b134228e570…](https://github.com/postmates/hopper/blob/05833ce5b514a7897e65ca8b134228e570cbc300/README.md)

> _hopper_ will not be maintained in this repository going forward.
>
> — [github.com/postmates/hopper/blob/05833ce5b514a7897e65ca8b134228e570…](https://github.com/postmates/hopper/blob/05833ce5b514a7897e65ca8b134228e570cbc300/README.md)

> Hopper maintains an in-memory buffer of inputs with disk overflow when the in-memory buffer is full. While hopper does page to disk it will not preserve writes across restarts, much in the same way as stdlib mpsc.
>
> — [github.com/postmates/hopper/blob/05833ce5b514a7897e65ca8b134228e570…](https://github.com/postmates/hopper/blob/05833ce5b514a7897e65ca8b134228e570cbc300/README.md)

</details>
