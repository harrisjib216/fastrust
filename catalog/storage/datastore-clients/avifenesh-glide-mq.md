# glide-mq (Node.js job queue on Valkey/Redis using the Rust valkey-glide client, against BullMQ)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Redis, Cassandra and message-queue clients](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `TypeScript with Valkey server functions; Redis client core in Rust (valkey-glide via @glidemq/speedkey NAPI bindings)` · `Apache-2.0` · 🟢 active

> BullMQ-style Node.js job queue that runs 9-38% more jobs per second than BullMQ on ElastiCache by completing and fetching jobs in one server-side call; the Rust part is the valkey-glide client.

| | |
|---|---|
| **Beats** | BullMQ 5.x on ioredis, the standard Redis-backed job queue for Node.js |
| **Claimed result** | AWS ElastiCache Valkey 8.2 (r7g.large), TLS, EC2 client in the same region, jobs per second, glide-mq vs 'Leading Alternative' (BullMQ in benchmarks/elasticache-head-to-head.ts): c=5 10,754 vs 9,866 (+9%); c=10 18,218 vs 13,541 (+35%); c=15 19,583 vs 14,162 (+38%); c=20 19,408 vs 16,085 (+21%) |
| **Workload** | Processing 10,000 pre-added jobs with a no-op handler (after 500 warmup jobs) by one worker at concurrency 5-20 against a single ElastiCache Valkey node over TLS |
| **Metric** | jobs per second (higher is better) |
| **Hardware** | AWS ElastiCache Valkey 8.2 on r7g.large; EC2 client in the same region (type not stated) |
| **Last commit** | 2026-12-02 |
| **Platforms** | Node.js with Valkey 7.0+ or Redis 7.0+ |
| **Install** | npm install glide-mq |
| **Links** | [repository](https://github.com/avifenesh/glide-mq) · [documentation](https://www.npmjs.com/package/glide-mq) · [benchmark](https://github.com/avifenesh/glide-mq/blob/7e4da40d71cb8aa7a5383dd5c9ce81ce6c9353c0/README.md) |

## Verdict

The gain over BullMQ is modest (9-38% more jobs per second on ElastiCache over TLS) and comes from protocol design, not from Rust: glide-mq completes a job and fetches the next in a single Valkey Function call (one round trip). The queue logic is TypeScript and Valkey Functions; Rust enters only as the valkey-glide client core. The README calls the competitor only 'Leading Alternative'.

**Why tier C:** First-party; the head-to-head script is in the repository and the server instance type is stated, but the client instance, Node version, payload and run count are not, and one table is published.

## Use it when

- Queue throughput over a real network (managed Valkey/Redis with TLS) limits a BullMQ deployment

## Skip it when

- You need Redis older than 7.0 or a server without Functions
- The jobs themselves dominate run time; a 9-38% queue-overhead gain will not show

## How it is fast

A persistent Valkey Function library completes the current job and claims the next in one FCALL, so each job costs one network round trip instead of several; keys are hash-tagged for clusters. The Rust valkey-glide core handles the protocol instead of a JavaScript parser.

## What it costs

- Requires loading a Valkey Function library on the server
- Native client dependency rather than pure-JavaScript ioredis

## Problems with the evidence

- The README names the competitor only as 'Leading Alternative'; the script compares with BullMQ
- In the script the glide-mq worker runs with events: false and metrics: false while the BullMQ worker keeps its defaults
- The advantage narrows at c=20 (21%) as both approach the server's single-thread limit
- The speedup is attributable to round trips, not to Rust
- Single first-party run on one ElastiCache configuration

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> High-performance message queue for Node.js with first-class AI orchestration. Built on Valkey/Redis Streams with a Rust NAPI core.
>
> — [github.com/avifenesh/glide-mq/blob/7e4da40d71cb8aa7a5383dd5c9ce81ce…](https://github.com/avifenesh/glide-mq/blob/7e4da40d71cb8aa7a5383dd5c9ce81ce6c9353c0/README.md)

> Benchmarked on AWS ElastiCache Valkey 8.2 (r7g.large) with TLS, EC2 client in the same region.
>
> — [github.com/avifenesh/glide-mq/blob/7e4da40d71cb8aa7a5383dd5c9ce81ce…](https://github.com/avifenesh/glide-mq/blob/7e4da40d71cb8aa7a5383dd5c9ce81ce6c9353c0/README.md)

> |     c=5     | 10,754 j/s |          9,866 j/s  |  +9%  | |    c=10     | 18,218 j/s |         13,541 j/s  | +35%  | |    c=15     | 19,583 j/s |         14,162 j/s  | +38%  | |    c=20     | 19,408 j/s |         16,085 j/s  | +21%  |
>
> — [github.com/avifenesh/glide-mq/blob/7e4da40d71cb8aa7a5383dd5c9ce81ce…](https://github.com/avifenesh/glide-mq/blob/7e4da40d71cb8aa7a5383dd5c9ce81ce6c9353c0/README.md)

> The advantage comes from completing and fetching the next job in a single FCALL.
>
> — [github.com/avifenesh/glide-mq/blob/7e4da40d71cb8aa7a5383dd5c9ce81ce…](https://github.com/avifenesh/glide-mq/blob/7e4da40d71cb8aa7a5383dd5c9ce81ce6c9353c0/README.md)

> | **Client**          | Rust NAPI bindings via [valkey-glide](https://github.com/valkey-io/valkey-glide) - no JS protocol parsing |
>
> — [github.com/avifenesh/glide-mq/blob/7e4da40d71cb8aa7a5383dd5c9ce81ce…](https://github.com/avifenesh/glide-mq/blob/7e4da40d71cb8aa7a5383dd5c9ce81ce6c9353c0/README.md)

>  * Standalone head-to-head benchmark: glide-mq vs BullMQ on ElastiCache with TLS.
>
> — [github.com/avifenesh/glide-mq/blob/7e4da40d71cb8aa7a5383dd5c9ce81ce…](https://github.com/avifenesh/glide-mq/blob/7e4da40d71cb8aa7a5383dd5c9ce81ce6c9353c0/benchmarks/elasticache-head-to-head.ts)

>  *   N                  - jobs per run (default: 10000)
>
> — [github.com/avifenesh/glide-mq/blob/7e4da40d71cb8aa7a5383dd5c9ce81ce…](https://github.com/avifenesh/glide-mq/blob/7e4da40d71cb8aa7a5383dd5c9ce81ce6c9353c0/benchmarks/elasticache-head-to-head.ts)

>       { connection: GLIDE_CONN, concurrency, events: false, metrics: false },
>
> — [github.com/avifenesh/glide-mq/blob/7e4da40d71cb8aa7a5383dd5c9ce81ce…](https://github.com/avifenesh/glide-mq/blob/7e4da40d71cb8aa7a5383dd5c9ce81ce6c9353c0/benchmarks/elasticache-head-to-head.ts)

>       { connection: IOREDIS_CONN, concurrency },
>
> — [github.com/avifenesh/glide-mq/blob/7e4da40d71cb8aa7a5383dd5c9ce81ce…](https://github.com/avifenesh/glide-mq/blob/7e4da40d71cb8aa7a5383dd5c9ce81ce6c9353c0/benchmarks/elasticache-head-to-head.ts)

</details>
