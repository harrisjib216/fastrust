# rumongo (napi-rs MongoDB read driver for Node.js)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Redis, Cassandra and message-queue clients](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> MongoDB read driver for Node in Rust: 1.6-3.7x faster find than the official driver and about 2x faster than Mongoose .lean(), on localhost.

| | |
|---|---|
| **Beats** | Official MongoDB Node.js driver and Mongoose (.lean() and hydrated) |
| **Claimed result** | find vs official driver 1.64×-3.65× (649 vs 178 ms on few fields, 2032 vs 1031 ms full); vs Mongoose .lean() 1.68×-2.69×; 5.0× vs hydrated Mongoose; event-loop jitter 149.2ms vs 13.8ms; lazy few-field read 7.3× |
| **Workload** | Reading 30k MongoDB documents with 45 fields at several projection widths; lazy few-field reads of wide documents |
| **Metric** | mean ± sd wall time per find (ms); event-loop jitter |
| **Hardware** | 12 cores (CPU not named); localhost MongoDB 8.0 |
| **Toolchain** | Node v20.4; napi-rs |
| **Last commit** | 2026-06-16 |
| **Platforms** | Node.js native addon (napi-rs) |
| **Install** | npm install rumongo |
| **Links** | [repository](https://github.com/PiyushBhangale/rumongo) · [benchmark](https://github.com/PiyushBhangale/rumongo/blob/7debae6da1bd85ab679c4b3af6cc915585a90408/README.md) |

## Verdict

The final suite tables show eager find calls 1.64-3.65x faster than the official driver and 1.68-2.69x faster than Mongoose .lean(), on 30k docs with 45 fields, reported as mean ± sd. The README itself says the 15-20x headline from its log shows up only under lazy or worker-offload patterns. Every run is against a localhost MongoDB, which the README notes is an upper bound for CPU-bound wins. It handles reads only; writes, hooks, populate and validation stay with the official driver.

**Why tier A:** Benchmark suite (bench/suite.js) and a full progressive log committed; MongoDB, Node version and core count stated, CPU model not. First-party.

## Use it when

- Read-heavy Node services spend their time decoding large MongoDB result sets or see event-loop stalls from it

## Skip it when

- You need writes, hooks, virtuals, populate or validation through the same API
- Your queries are network-bound rather than decode-bound

## How it is fast

BSON decoding runs in Rust on several threads, off the JS thread, with pipelined batch fetching. An optional lazy mode decodes only the fields you touch.

## What it costs

- A second driver alongside the official one for writes

## Problems with the evidence

- Localhost-only measurements
- 15-20x figures need lazy or worker-offload patterns
- Read path only

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> | few | 4 | 649 ± 95 | 178 ± 17 | **3.65×** |
>
> — [github.com/PiyushBhangale/rumongo/blob/7debae6da1bd85ab679c4b3af6cc…](https://github.com/PiyushBhangale/rumongo/blob/7debae6da1bd85ab679c4b3af6cc915585a90408/README.md)

> | medium | 15 | 687 ± 49 | 418 ± 54 | 1.64× |
>
> — [github.com/PiyushBhangale/rumongo/blob/7debae6da1bd85ab679c4b3af6cc…](https://github.com/PiyushBhangale/rumongo/blob/7debae6da1bd85ab679c4b3af6cc915585a90408/README.md)

> | full | 45 | 2032 ± 135 | 1031 ± 59 | 1.97× |
>
> — [github.com/PiyushBhangale/rumongo/blob/7debae6da1bd85ab679c4b3af6cc…](https://github.com/PiyushBhangale/rumongo/blob/7debae6da1bd85ab679c4b3af6cc915585a90408/README.md)

> | few | 4 | 477 ± 53 | 177 ± 18 | 2.69× | | small | 9 | 559 ± 35 | 284 ± 31 | 1.97× | | medium | 15 | 680 ± 68 | 405 ± 35 | 1.68× |
>
> — [github.com/PiyushBhangale/rumongo/blob/7debae6da1bd85ab679c4b3af6cc…](https://github.com/PiyushBhangale/rumongo/blob/7debae6da1bd85ab679c4b3af6cc915585a90408/README.md)

> official `149.2ms` · rumongo `13.8ms` (~10× lower).
>
> — [github.com/PiyushBhangale/rumongo/blob/7debae6da1bd85ab679c4b3af6cc…](https://github.com/PiyushBhangale/rumongo/blob/7debae6da1bd85ab679c4b3af6cc915585a90408/README.md)

> rumongo lazy **7.3× vs the official driver**
>
> — [github.com/PiyushBhangale/rumongo/blob/7debae6da1bd85ab679c4b3af6cc…](https://github.com/PiyushBhangale/rumongo/blob/7debae6da1bd85ab679c4b3af6cc915585a90408/README.md)

> warmup + 6 iters, mean ± sd. Local MongoDB 8.0, Node v20.4, 12 cores.
>
> — [github.com/PiyushBhangale/rumongo/blob/7debae6da1bd85ab679c4b3af6cc…](https://github.com/PiyushBhangale/rumongo/blob/7debae6da1bd85ab679c4b3af6cc915585a90408/README.md)

> shows up only under lazy/narrow-read or worker-offload patterns, not eager
>
> — [github.com/PiyushBhangale/rumongo/blob/7debae6da1bd85ab679c4b3af6cc…](https://github.com/PiyushBhangale/rumongo/blob/7debae6da1bd85ab679c4b3af6cc915585a90408/README.md)

> Read path only. Writes / hooks / virtuals / populate / validation are **not** > covered
>
> — [github.com/PiyushBhangale/rumongo/blob/7debae6da1bd85ab679c4b3af6cc…](https://github.com/PiyushBhangale/rumongo/blob/7debae6da1bd85ab679c4b3af6cc915585a90408/README.md)

> **5.0× vs hydrated Mongoose**
>
> — [github.com/PiyushBhangale/rumongo/blob/7debae6da1bd85ab679c4b3af6cc…](https://github.com/PiyushBhangale/rumongo/blob/7debae6da1bd85ab679c4b3af6cc915585a90408/BENCHMARKS.md)

> "license": "MIT",
>
> — [github.com/PiyushBhangale/rumongo/blob/7debae6da1bd85ab679c4b3af6cc…](https://github.com/PiyushBhangale/rumongo/blob/7debae6da1bd85ab679c4b3af6cc915585a90408/package.json)

</details>
