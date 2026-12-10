# SpacetimeDB

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Database servers and SQL caches](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Ships with Rust · `Rust (server), with modules in Rust, C#, TypeScript or C++` · `BUSL-1.1 (converts to AGPL-3.0 with a linking exception on 2031-12-07)` · 🟢 active

> Database that runs app logic in-process as modules; vendor run: 279k TPS vs 10.7k for Bun + Drizzle + Postgres on transfers, against an ORM-round-trip baseline.

| | |
|---|---|
| **Beats** | A Node.js (or Bun) HTTP server using the Drizzle ORM against PostgreSQL on the same machine; SQLite, Supabase, PlanetScale, CockroachDB and Convex stacks are also in the table |
| **Claimed result** | alpha=0 TPS: SpacetimeDB 279,024; Bun + Postgres 10,729; Node.js + Postgres 9,904; Node.js + Supabase 7,362; Node.js + SQLite 3,121; Convex 1,140. alpha=1.5 TPS: SpacetimeDB 303,919; Bun + Postgres 2,772; Node.js + Postgres 961; Convex 126. About 26x Bun + Postgres at alpha=0 (derived from page data). Third-party variants cited by the vendor: Postgres stored procedures over 32,000 and almost 8,000 TPS; batched SQLite 163,075 TPS |
| **Workload** | Transfer transactions (read-modify-write between two of 100,000 seeded accounts) chosen uniformly (alpha=0) or Zipf-skewed (alpha=1.5, about 80% contention), 64 clients, one 300-second run per system with a 30-second warm-up excluded; SpacetimeDB runs its TypeScript module with confirmed reads on and up to 40 in-flight requests per client. |
| **Metric** | throughput (transactions per second), with p50/p99 latency |
| **Hardware** | PhoenixNAP s3.c3.medium bare metal: Intel i9-14900K, 24 cores (32 threads), 128 GB DDR5 |
| **OS** | Ubuntu 24.04 |
| **Measured** | 2026-05-14 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux, macOS and Windows servers; managed SpacetimeDB cloud |
| **Install** | Install the spacetime CLI and run spacetime start, or use the hosted service |
| **Links** | [repository](https://github.com/clockworklabs/spacetimedb) · [documentation](https://spacetimedb.com/docs) · [benchmark](https://github.com/clockworklabs/spacetimedb/blob/ee46ac0af62339e0d918eab9c5f9a42b1587e9e9/templates/keynote-2/README.md) |

## Verdict

The vendor's transfer-transaction benchmark on an i9-14900K shows SpacetimeDB at 279,024 TPS at low contention against 10,729 for Bun + Postgres and 9,904 for Node.js + Postgres (about 26x and 28x, derived from page data), and 303,919 against 2,772 and 961 at alpha=1.5. The gap is real but measures an architecture, not a faster Postgres replacement: the baseline does each transfer as several ORM round trips from a separate app server under serializable isolation, SpacetimeDB alone gets 40-deep pipelining in the headline tables, and every number is one 300-second run. The vendor's own follow-up post reports that a Postgres stored-procedure variant reached over 32,000 TPS (low contention) and almost 8,000 (high) on other hardware, and that a batched Node + SQLite setup reached 163,075 TPS.

**Why tier C:** First-party but detailed: the benchmark code, client counts, pool sizes, isolation settings and server hardware are published in the repository, but software versions are not, each configuration is a single run, and the baselines are configured by the vendor.

## Use it when

- You are building a real-time or game backend and are willing to move your server logic into database modules
- Your workload is many small contended transactions and your current bottleneck is app-server-to-database round trips

## Skip it when

- You need a general SQL server for existing applications; SpacetimeDB is a different programming model, not a drop-in for Postgres
- You can put the hot transactions into Postgres stored procedures, which closed much of the gap in a third-party variant
- The Business Source License's single-instance and database-service limits rule out your deployment

## How it is fast

Application logic is uploaded into the database as modules (Rust, C#, TypeScript or C++) and runs inside the database process, with hot data kept in memory and a commit log for durability, so a transaction is a local function call instead of several network round trips from an app server through an ORM. Clients connect directly to the database and can pipeline requests.

## What it costs

- Business Source License 1.1, not an open-source license until the change date
- Your whole backend lives inside the database as modules, which ties the application to SpacetimeDB

## Problems with the evidence

- Vendor-run benchmark of its own product with the competitors configured by the vendor
- SpacetimeDB is the only system pipelined in the headline tables; when every connector was pipelined the others stayed in the same range (e.g. Bun + Postgres 10,184 TPS)
- Local Postgres ran with serializable isolation, which collapses under the alpha=1.5 contention profile; managed Postgres services ran at READ COMMITTED
- Single-node SpacetimeDB Standalone only; replicated deployments were not measured
- One 300-second run per system and contention level
- Independent rerun: Tanay, a developer not affiliated with SpacetimeDB, reran the v2 launch benchmark's Node.js + SQLite connector on an i7-13700K with a local NVMe SSD (dev.to, 22 March 2026) and found its Drizzle updates were never executed, so the launch chart's 7,416 TPS for SQLite measured no writes; with the writes fixed, default SQLite managed 360 TPS, and with WAL, a WebSocket server, write batching and more in-flight requests per worker it reached 163,075 TPS, close to the 167,915 TPS shown for SpacetimeDB (Rust). He could not get the SpacetimeDB side of the benchmark running, so SpacetimeDB itself was not remeasured.

## Evidence

<details>
<summary>27 quotes from the sources, checked 2026-12-10</summary>

> | SpacetimeDB | 64 | 40 | N/A | 279,024 | 4,763 | 8 | 12 | | Node.js + SQLite | 64 | off | N/A | 3,121 | 80 | 19 | 40 | | Node.js + Supabase | 64 | off | 64 | 7,362 | 1,179 | 6 | 18 | | Bun + Postgres | 64 | off | 64 | 10,729 | 146 | 5 | 11 | | Node.js + Postgres | 64 | off | 64 | 9,904 | 223 | 6 | 11 |
>
> — [github.com/clockworklabs/spacetimedb/blob/ee46ac0af62339e0d918eab9c…](https://github.com/clockworklabs/spacetimedb/blob/ee46ac0af62339e0d918eab9c5f9a42b1587e9e9/templates/keynote-2/README.md)

> | Convex | 64 | off | N/A | 1,140 | 118 | 53 | 62 |
>
> — [github.com/clockworklabs/spacetimedb/blob/ee46ac0af62339e0d918eab9c…](https://github.com/clockworklabs/spacetimedb/blob/ee46ac0af62339e0d918eab9c5f9a42b1587e9e9/templates/keynote-2/README.md)

> | SpacetimeDB | 64 | 40 | N/A | 303,919 | 4,712 | 7 | 11 |
>
> — [github.com/clockworklabs/spacetimedb/blob/ee46ac0af62339e0d918eab9c…](https://github.com/clockworklabs/spacetimedb/blob/ee46ac0af62339e0d918eab9c5f9a42b1587e9e9/templates/keynote-2/README.md)

> | Bun + Postgres | 64 | off | 64 | 2,772 | 61 | 7 | 13 | | Node.js + Postgres | 64 | off | 64 | 961 | 25 | 10 | 16 |
>
> — [github.com/clockworklabs/spacetimedb/blob/ee46ac0af62339e0d918eab9c…](https://github.com/clockworklabs/spacetimedb/blob/ee46ac0af62339e0d918eab9c5f9a42b1587e9e9/templates/keynote-2/README.md)

> | Convex | 64 | off | N/A | 126 | 52 | 20 | 1,081 |
>
> — [github.com/clockworklabs/spacetimedb/blob/ee46ac0af62339e0d918eab9c…](https://github.com/clockworklabs/spacetimedb/blob/ee46ac0af62339e0d918eab9c5f9a42b1587e9e9/templates/keynote-2/README.md)

> | Bun + Postgres | 64 | 40 | 64 | 10,184 | 120 | 250.1 | 260.5 |
>
> — [github.com/clockworklabs/spacetimedb/blob/ee46ac0af62339e0d918eab9c…](https://github.com/clockworklabs/spacetimedb/blob/ee46ac0af62339e0d918eab9c5f9a42b1587e9e9/templates/keynote-2/README.md)

> Each row reports mean TPS and sample standard deviation of per-second throughput within a single 300-second run. `alpha=1.5` corresponds to ~80% contention.
>
> — [github.com/clockworklabs/spacetimedb/blob/ee46ac0af62339e0d918eab9c…](https://github.com/clockworklabs/spacetimedb/blob/ee46ac0af62339e0d918eab9c5f9a42b1587e9e9/templates/keynote-2/README.md)

> the local Postgres instance (and Bun, which uses the same Postgres instance) is configured with `default_transaction_isolation = 'serializable'`.
>
> — [github.com/clockworklabs/spacetimedb/blob/ee46ac0af62339e0d918eab9c…](https://github.com/clockworklabs/spacetimedb/blob/ee46ac0af62339e0d918eab9c5f9a42b1587e9e9/templates/keynote-2/README.md)

> The managed Postgres services (Supabase, PlanetScale) run at their default isolation level of `READ COMMITTED`.
>
> — [github.com/clockworklabs/spacetimedb/blob/ee46ac0af62339e0d918eab9c…](https://github.com/clockworklabs/spacetimedb/blob/ee46ac0af62339e0d918eab9c5f9a42b1587e9e9/templates/keynote-2/README.md)

> Main comparison runs use `MAX_INFLIGHT_PER_WORKER=40` for SpacetimeDB only
>
> — [github.com/clockworklabs/spacetimedb/blob/ee46ac0af62339e0d918eab9c…](https://github.com/clockworklabs/spacetimedb/blob/ee46ac0af62339e0d918eab9c5f9a42b1587e9e9/templates/keynote-2/README.md)

> PhoenixNAP s3.c3.medium bare metal instance - Intel i9-14900k 24 cores (32 threads), 128GB DDR5 Memory, OS: Ubuntu 24.04
>
> — [github.com/clockworklabs/spacetimedb/blob/ee46ac0af62339e0d918eab9c…](https://github.com/clockworklabs/spacetimedb/blob/ee46ac0af62339e0d918eab9c5f9a42b1587e9e9/templates/keynote-2/README.md)

> | Postgres + Node HTTP + Drizzle    | Node.js HTTP server → Drizzle ORM → PostgreSQL          |
>
> — [github.com/clockworklabs/spacetimedb/blob/ee46ac0af62339e0d918eab9c…](https://github.com/clockworklabs/spacetimedb/blob/ee46ac0af62339e0d918eab9c5f9a42b1587e9e9/templates/keynote-2/README.md)

> The benchmark results shown use `withConfirmedReads = ON` for fair comparison with databases that provide similar durability guarantees.
>
> — [github.com/clockworklabs/spacetimedb/blob/ee46ac0af62339e0d918eab9c…](https://github.com/clockworklabs/spacetimedb/blob/ee46ac0af62339e0d918eab9c5f9a42b1587e9e9/templates/keynote-2/README.md)

> The SpacetimeDB rows were obtained using a single-node SpacetimeDB Standalone instance
>
> — [github.com/clockworklabs/spacetimedb/blob/ee46ac0af62339e0d918eab9c…](https://github.com/clockworklabs/spacetimedb/blob/ee46ac0af62339e0d918eab9c5f9a42b1587e9e9/templates/keynote-2/README.md)

> Change License:       GNU Affero General Public License v3.0 with a linking                       exception
>
> — [github.com/clockworklabs/spacetimedb/blob/ee46ac0af62339e0d918eab9c…](https://github.com/clockworklabs/spacetimedb/blob/ee46ac0af62339e0d918eab9c5f9a42b1587e9e9/LICENSE.txt)

> SpacetimeDB compiles it, runs it inside the database, and automatically synchronizes state to connected clients in real-time.
>
> — [github.com/clockworklabs/spacetimedb/blob/ee46ac0af62339e0d918eab9c…](https://github.com/clockworklabs/spacetimedb/blob/ee46ac0af62339e0d918eab9c5f9a42b1587e9e9/README.md)

> Hot data stays in memory for fast access and colder data lives on disk, while a commit log provides [durability](#durability) and crash recovery.
>
> — [github.com/clockworklabs/spacetimedb/blob/ee46ac0af62339e0d918eab9c…](https://github.com/clockworklabs/spacetimedb/blob/ee46ac0af62339e0d918eab9c5f9a42b1587e9e9/README.md)

> Change Date:          2031-12-07
>
> — [github.com/clockworklabs/spacetimedb/blob/ee46ac0af62339e0d918eab9c…](https://github.com/clockworklabs/spacetimedb/blob/ee46ac0af62339e0d918eab9c5f9a42b1587e9e9/LICENSE.txt)

> provided that you do not use the Licensed Work for a                       Database Service.
>
> — [github.com/clockworklabs/spacetimedb/blob/ee46ac0af62339e0d918eab9c…](https://github.com/clockworklabs/spacetimedb/blob/ee46ac0af62339e0d918eab9c5f9a42b1587e9e9/LICENSE.txt)

> posted May 14th, 2026
>
> — [spacetimedb.com/blog/benchmarking](https://spacetimedb.com/blog/benchmarking)

> He was able to get Postgres over 32,000 TPS in the low contention case, and almost 8,000 TPS in the high contention case. Notably, he did not run this on our benchmarking hardware
>
> — [spacetimedb.com/blog/benchmarking](https://spacetimedb.com/blog/benchmarking)

> 163,075 TPS. We did it. We touched SpacetimeDB's benchmark numbers, maintained durable disk writes, and used nothing but Node.js and out of the box SQLite + Drizzle ORM.
>
> — [spacetimedb.com/blog/benchmarking](https://spacetimedb.com/blog/benchmarking)

> That 7K TPS number for Node.js + SQLite is so clearly, obviously off that I just had to clone their code and try to reproduce the results myself.
>
> — [dev.to/tanay/a-closer-look-at-the-spacetimedb-v2-benchmark-is-it-re…](https://dev.to/tanay/a-closer-look-at-the-spacetimedb-v2-benchmark-is-it-really-23x-faster-than-sqlite-2l9f)

> The update statements are never RUN.
>
> — [dev.to/tanay/a-closer-look-at-the-spacetimedb-v2-benchmark-is-it-re…](https://dev.to/tanay/a-closer-look-at-the-spacetimedb-v2-benchmark-is-it-really-23x-faster-than-sqlite-2l9f)

> So, I'm only going to focus on the SQLite numbers.
>
> — [dev.to/tanay/a-closer-look-at-the-spacetimedb-v2-benchmark-is-it-re…](https://dev.to/tanay/a-closer-look-at-the-spacetimedb-v2-benchmark-is-it-really-23x-faster-than-sqlite-2l9f)

> I have a 13th Gen Intel Core i7-13700K, 32GB memory, and a local NVMe SSD.
>
> — [dev.to/tanay/a-closer-look-at-the-spacetimedb-v2-benchmark-is-it-re…](https://dev.to/tanay/a-closer-look-at-the-spacetimedb-v2-benchmark-is-it-really-23x-faster-than-sqlite-2l9f)

> We did it. We touched SpacetimeDB's benchmark numbers, maintained durable disk writes, and used nothing but Node.js and out of the box SQLite + Drizzle ORM.
>
> — [dev.to/tanay/a-closer-look-at-the-spacetimedb-v2-benchmark-is-it-re…](https://dev.to/tanay/a-closer-look-at-the-spacetimedb-v2-benchmark-is-it-really-23x-faster-than-sqlite-2l9f)

</details>
