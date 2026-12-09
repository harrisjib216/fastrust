# mongo-php-async-driver (drop-in ext-mongodb replacement in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered PHP extensions](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PHP extension through ext-php-rs, with a built-in Revolt event loop)` · `Apache-2.0 AND SSPL-1.0` · 🟢 active

> A Rust reimplementation of PHP's mongodb extension that halves client CPU per call against ext-mongodb and lets fibers run queries concurrently.

| | |
|---|---|
| **Beats** | ext-mongodb 2.5.6, the official MongoDB PHP extension on libmongoc and libbson (PECL build) |
| **Claimed result** | Client CPU per operation, ext-mongodb 2.5.6 vs this driver, PHP 8.4 pinned to one core, local MongoDB 8.0: findOne 27.1 → 12.1 µs (−55%, wall −18%); insertOne 28.7 → 12.3 µs (−57%, wall −19%); find of 1000 documents in batches of 100 810 → 518 µs (−36%, wall −19%); BSON 59% less time over 48 cases; TLS connection setup 1324 → 375 µs CPU. findOne in 50 or 200 fibers: 43–44k ops/s (maxPoolSize=4) and 54–56k (32) vs 12.9k for ext-mongodb one call at a time, 3.3–4.3× |
| **Workload** | findOne, insertOne, ping, multi-document inserts and finds against a local standalone MongoDB 8.0, BSON encode/decode cases, connection setup, and findOne from concurrent PHP fibers; medians over alternating rounds. |
| **Metric** | client CPU time per operation (and wall time) |
| **Hardware** | Linux x86-64 (CPU not named for this comparison; the event-loop section of the same page uses an AMD Ryzen 9 5950X) |
| **OS** | Linux |
| **Toolchain** | PHP 8.4 CLI pinned to one core; ext-mongodb 2.5.6 (PECL); release build of the driver at 6b904a5 |
| **Measured** | 2026-11-10 |
| **Last commit** | 2026-11-26 |
| **Platforms** | PHP 8.2-8.6 on Linux, macOS and Windows; prebuilt binaries through PIE on release targets |
| **Install** | pie install danog/mongo-php-async-driver (uninstall ext-mongodb first; it registers as the mongodb extension) |
| **Links** | [repository](https://github.com/danog/mongo-php-async-driver) · [documentation](https://github.com/danog/mongo-php-async-driver/blob/9ae320e4f86ffc28fae9346775c6af2ef7968a23/README.md) · [benchmark](https://github.com/danog/mongo-php-async-driver/blob/9ae320e4f86ffc28fae9346775c6af2ef7968a23/docs/PERFORMANCE.md) |

## Verdict

Client CPU per operation is 55-57% lower for findOne, insertOne and ping and 36-37% lower for finds of 100-1000 documents, BSON work takes 59% less time on average, and TLS connection setup 72% less CPU; wall time, which includes the server, improves 14-32%. The 3.3-4.3x throughput figure compares 50-200 concurrent fibers with ext-mongodb's one-call-at-a-time model, a capability difference rather than a faster call.

**Why tier C:** First-party, with an A/A control, alternating rounds and the scripts in tools/bench, but the CPU of the ext-mongodb comparison is given only as Linux x86-64.

## Use it when

- PHP services whose MongoDB client CPU matters (many small reads and writes per request)
- Fiber-based apps (Amp, Revolt) that want concurrent queries without rewriting code written for ext-mongodb

## Skip it when

- You need ext-mongodb's exact behaviour everywhere; check DIVERGENCES.md
- Queries are dominated by server time, where wall-clock gains are 14-35%
- You can't accept the SSPL text in the default build

## How it is fast

Per findOne it makes 2 system calls (one send, one receive) where ext-mongodb makes 8, and its BSON code and server selection do far less work: the page counts 26,600 user-space instructions per findOne against 62,800, most of the difference in libbson element walking, malloc/free and string comparisons. Network waits go through an event loop built into the extension, so fibers overlap round trips.

## What it costs

- Replaces the official, MongoDB-maintained extension with a single-maintainer project
- The default sspl-text-fold feature brings SSPL-1.0 into the licence expression

## Problems with the evidence

- First-party; CPU model for the ext-mongodb comparison not named
- The 3.3-4.3x throughput compares concurrent fibers with ext-mongodb's sequential calls
- Measured against ext-mongodb 2.5.6 while the driver targets 2.5.8 compatibility

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> A drop-in replacement for the `mongodb` PHP extension (ext-mongodb 2.5.8), written in pure Rust,
>
> — [github.com/danog/mongo-php-async-driver/blob/9ae320e4f86ffc28fae934…](https://github.com/danog/mongo-php-async-driver/blob/9ae320e4f86ffc28fae9346775c6af2ef7968a23/README.md)

> **Faster:** about half the CPU time of ext-mongodb per operation, and 3.3–4.3× its throughput
>
> — [github.com/danog/mongo-php-async-driver/blob/9ae320e4f86ffc28fae934…](https://github.com/danog/mongo-php-async-driver/blob/9ae320e4f86ffc28fae9346775c6af2ef7968a23/README.md)

> Compared with ext-mongodb 2.5.6 (a standard PECL build), measured on 2026-11-10 at 6b904a5 on
>
> — [github.com/danog/mongo-php-async-driver/blob/9ae320e4f86ffc28fae934…](https://github.com/danog/mongo-php-async-driver/blob/9ae320e4f86ffc28fae9346775c6af2ef7968a23/docs/PERFORMANCE.md)

> Linux x86-64: PHP 8.4 CLI pinned to one core, a local MongoDB 8.0 server, release builds,
>
> — [github.com/danog/mongo-php-async-driver/blob/9ae320e4f86ffc28fae934…](https://github.com/danog/mongo-php-async-driver/blob/9ae320e4f86ffc28fae9346775c6af2ef7968a23/docs/PERFORMANCE.md)

> | `findOne` | 27.1 → 12.1 µs (−55%) | −18% |
>
> — [github.com/danog/mongo-php-async-driver/blob/9ae320e4f86ffc28fae934…](https://github.com/danog/mongo-php-async-driver/blob/9ae320e4f86ffc28fae9346775c6af2ef7968a23/docs/PERFORMANCE.md)

> | `insertOne` | 28.7 → 12.3 µs (−57%) | −19% |
>
> — [github.com/danog/mongo-php-async-driver/blob/9ae320e4f86ffc28fae934…](https://github.com/danog/mongo-php-async-driver/blob/9ae320e4f86ffc28fae9346775c6af2ef7968a23/docs/PERFORMANCE.md)

> | find, 1000 documents in batches of 100 | 810 → 518 µs (−36%) | −19% |
>
> — [github.com/danog/mongo-php-async-driver/blob/9ae320e4f86ffc28fae934…](https://github.com/danog/mongo-php-async-driver/blob/9ae320e4f86ffc28fae9346775c6af2ef7968a23/docs/PERFORMANCE.md)

> **BSON** encoding and decoding: 59% less time on average (geometric mean over 48 cases); faster in
>
> — [github.com/danog/mongo-php-async-driver/blob/9ae320e4f86ffc28fae934…](https://github.com/danog/mongo-php-async-driver/blob/9ae320e4f86ffc28fae9346775c6af2ef7968a23/docs/PERFORMANCE.md)

> −72% with TLS (375 µs against 1324 µs); wall time −16% and −39%.
>
> — [github.com/danog/mongo-php-async-driver/blob/9ae320e4f86ffc28fae934…](https://github.com/danog/mongo-php-async-driver/blob/9ae320e4f86ffc28fae9346775c6af2ef7968a23/docs/PERFORMANCE.md)

> sequential calls in `{main}` run at 15.9k operations/s (ext-mongodb: 12.9k)
>
> — [github.com/danog/mongo-php-async-driver/blob/9ae320e4f86ffc28fae934…](https://github.com/danog/mongo-php-async-driver/blob/9ae320e4f86ffc28fae9346775c6af2ef7968a23/docs/PERFORMANCE.md)

> With 50 or 200 concurrent fibers, 43–44k operations/s with `maxPoolSize=4` and 54–56k with 32: 3.3–4.3× what ext-mongodb does one call at a time.
>
> — [github.com/danog/mongo-php-async-driver/blob/9ae320e4f86ffc28fae934…](https://github.com/danog/mongo-php-async-driver/blob/9ae320e4f86ffc28fae9346775c6af2ef7968a23/docs/PERFORMANCE.md)

> Per `findOne`, this driver makes 2 system calls (one send, one receive); ext-mongodb makes 8 (3 receives, 3 `getpid`, a `poll` and a send).
>
> — [github.com/danog/mongo-php-async-driver/blob/9ae320e4f86ffc28fae934…](https://github.com/danog/mongo-php-async-driver/blob/9ae320e4f86ffc28fae9346775c6af2ef7968a23/docs/PERFORMANCE.md)

</details>
