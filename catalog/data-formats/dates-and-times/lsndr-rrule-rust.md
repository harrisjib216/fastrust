# rrule-rust (RFC 5545 recurrence rules from Rust's rrule crate via napi-rs, against the rrule npm package)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Dates and times](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Recurrence rules for Node.js on Rust's rrule crate: about 12x the rrule package's throughput in UTC and several hundred times in a non-UTC time zone, on the author's M3 Pro.

| | |
|---|---|
| **Beats** | rrule 2.x (jkbrzt's pure-JavaScript RRULE implementation, the usual npm package for recurrence rules) |
| **Claimed result** | Apple M3 Pro, Node.js v24.11.1, 30 daily occurrences via rruleSet.all() without cache: ~240,000 ops/s against rrule's ~20,000 ops/s in UTC and ~235,000 against ~420 ops/s in Pacific/Kiritimati; with caches on, ~14,000,000 against ~1,300,000 ops/s |
| **Workload** | Generating 30 daily occurrences with rruleSet.all() for a DTSTART in UTC and in Pacific/Kiritimati, with result caches disabled and enabled |
| **Metric** | operations per second (benny) |
| **Hardware** | MacBook Pro 14-inch 2023, Apple M3 Pro, 36 GB |
| **OS** | macOS 14.4.1 |
| **Toolchain** | Node.js v24.11.1; rrule ^2.7.2 as the baseline; benny |
| **Measured** | 2025-11-14 |
| **Last commit** | 2026-12-04 |
| **Platforms** | Node.js addon with prebuilt binaries for macOS, Linux (glibc and musl), Windows, FreeBSD and Android on x64/arm64 (and some 32-bit targets), plus a WASI build |
| **Install** | npm i rrule-rust |
| **Links** | [repository](https://github.com/lsndr/rrule-rust) · [documentation](https://www.npmjs.com/package/rrule-rust) · [benchmark](https://github.com/lsndr/rrule-rust/blob/996958e0d0cd87ba5b5dc58b336c5c9b8548be78/README.md) |

## Verdict

The README's table shows the 'significant performance improvements' it claims, largest in a non-UTC zone: about 240,000 ops/s against 20,000 for 30 daily occurrences in UTC (about 12x, derived from page data) and 235,000 against 420 in Pacific/Kiritimati (about 560x, derived from page data). The benchmark script that builds both sides is in the repository.

**Why tier C:** First-party numbers with the machine, macOS and Node.js versions stated and the benny benchmark committed, but the figures are rounded approximations with no variance and one machine.

## Use it when

- You expand many recurrence rules on a Node.js server, especially with TZID set to a non-UTC zone
- You can adopt its own DateTime/RRuleSet API rather than rrule's Date-based one

## Skip it when

- You need to run in the browser without WASI support, or need rrule's text/natural-language helpers
- You expand a handful of rules: rrule at 20,000 ops/s in UTC is already fast enough for that

## How it is fast

Occurrence expansion runs in Rust (the rrule crate with a vendored chrono-tz) inside a napi-rs addon, so time-zone offsets come from compiled tz tables. The JavaScript rrule package resolves tzid through the runtime's Intl machinery for each date, which is where it collapses to about 420 ops/s outside UTC.

## What it costs

- A native addon per platform
- Different API from the rrule package

## Problems with the evidence

- Numbers are rounded ('~') with no run counts or variance
- One machine (Apple M3 Pro), one rule shape (30 daily occurrences)
- Not a drop-in replacement: the API differs from rrule's (DateTime and DtStart classes instead of JavaScript Date)

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> `rrule-rust` is a library for handling recurrence rules, powered by Rust's high-performance [rrule](https://crates.io/crates/rrule) crate.
>
> — [github.com/lsndr/rrule-rust/blob/996958e0d0cd87ba5b5dc58b336c5c9b85…](https://github.com/lsndr/rrule-rust/blob/996958e0d0cd87ba5b5dc58b336c5c9b8548be78/README.md)

> It provides significant performance improvements over pure JavaScript implementation, especially when working with non-UTC timezones.
>
> — [github.com/lsndr/rrule-rust/blob/996958e0d0cd87ba5b5dc58b336c5c9b85…](https://github.com/lsndr/rrule-rust/blob/996958e0d0cd87ba5b5dc58b336c5c9b8548be78/README.md)

> - **Host:** MacBook Pro, 14-inch, 2023 - **OS:** macOS 14.4.1 (23E224) - **Processor:** Apple M3 Pro - **Memory:** 36 GB LPDDR5 - **Node.js:** v24.11.1
>
> — [github.com/lsndr/rrule-rust/blob/996958e0d0cd87ba5b5dc58b336c5c9b85…](https://github.com/lsndr/rrule-rust/blob/996958e0d0cd87ba5b5dc58b336c5c9b8548be78/README.md)

> **Test Case:** Generating 30 daily occurrences using `rruleSet.all()`
>
> — [github.com/lsndr/rrule-rust/blob/996958e0d0cd87ba5b5dc58b336c5c9b85…](https://github.com/lsndr/rrule-rust/blob/996958e0d0cd87ba5b5dc58b336c5c9b8548be78/README.md)

> | **rrule-rust**   | ~240,000 ops/s | ~14,000,000 ops/s | | **rrule (node)** | ~20,000 ops/s  | ~1,300,000 ops/s  |
>
> — [github.com/lsndr/rrule-rust/blob/996958e0d0cd87ba5b5dc58b336c5c9b85…](https://github.com/lsndr/rrule-rust/blob/996958e0d0cd87ba5b5dc58b336c5c9b8548be78/README.md)

> #### Other Timezone (Pacific/Kiritimati)
>
> — [github.com/lsndr/rrule-rust/blob/996958e0d0cd87ba5b5dc58b336c5c9b85…](https://github.com/lsndr/rrule-rust/blob/996958e0d0cd87ba5b5dc58b336c5c9b8548be78/README.md)

> | **rrule-rust**   | ~235,000 ops/s | ~14,000,000 ops/s | | **rrule (node)** | ~420 ops/s     | ~1,300,000 ops/s  |
>
> — [github.com/lsndr/rrule-rust/blob/996958e0d0cd87ba5b5dc58b336c5c9b85…](https://github.com/lsndr/rrule-rust/blob/996958e0d0cd87ba5b5dc58b336c5c9b8548be78/README.md)

> import * as Node from 'rrule';
>
> — [github.com/lsndr/rrule-rust/blob/996958e0d0cd87ba5b5dc58b336c5c9b85…](https://github.com/lsndr/rrule-rust/blob/996958e0d0cd87ba5b5dc58b336c5c9b8548be78/benchmark/index.ts)

> "rrule": "^2.7.2",
>
> — [github.com/lsndr/rrule-rust/blob/996958e0d0cd87ba5b5dc58b336c5c9b85…](https://github.com/lsndr/rrule-rust/blob/996958e0d0cd87ba5b5dc58b336c5c9b8548be78/package.json)

> "license": "MIT",
>
> — [github.com/lsndr/rrule-rust/blob/996958e0d0cd87ba5b5dc58b336c5c9b85…](https://github.com/lsndr/rrule-rust/blob/996958e0d0cd87ba5b5dc58b336c5c9b8548be78/package.json)

</details>
