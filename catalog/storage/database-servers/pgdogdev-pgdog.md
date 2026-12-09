# PgDog (PostgreSQL pooler, load balancer and sharding proxy)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Database servers and SQL caches](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `AGPL-3.0-only` · 🟢 active

> Multi-threaded Rust Postgres pooler and sharding proxy; ahead of PgBouncer at high connection counts on an 8-core box, behind it on a 4 vCPU VM in an independent test.

| | |
|---|---|
| **Beats** | PgBouncer, the single-threaded C connection pooler, in transaction pooling mode in front of the same PostgreSQL |
| **Claimed result** | PgDog blog (Ryzen 7 5800X, pgbench -S, pool size 10, PgDog with 2 workers): 112,112 vs 89,287 TPS at 50 connections, 102,189 vs 81,021 at 1,000 and 92,783 vs 76,178 at 2,000; PgBouncer ahead at 1 connection (16,729 vs 15,522) and 10 (101,449 vs 100,615); 'on average, by 10%'. elest.io (4 vCPU VM, pool size 20): PgBouncer ahead at every client count, 48,816 vs 40,249 TPS at 10 clients, 47,301 vs 42,549 at 50 and 45,056 vs 42,136 at 100; single-threaded PgBouncer at 47,758 TPS beat PgDog at any worker count; 434 vs 248 TPS per % CPU at 50 clients |
| **Workload** | pgbench select-only (-S) transactions through each pooler in transaction mode to one PostgreSQL database, at increasing client counts; the elest.io run also measured connection churn, CPU and memory, with the database capped at two cores. |
| **Metric** | transactions per second |
| **Hardware** | AMD Ryzen 7 5800X, 64 GB RAM, everything on one machine (PgDog blog); 4 vCPU, 8 GB VM with PostgreSQL 17 capped at two cores (elest.io) |
| **OS** | Arch Linux (PgDog blog); not stated (elest.io) |
| **Toolchain** | PgBouncer 1.25.2 and a pre-1.0 PgDog build from early September 2026 (elest.io); versions not stated in the May 2025 blog |
| **Measured** | 2026-09-08 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux (Tokio with epoll; the author notes macOS and Windows are slower) |
| **Install** | Docker image or Helm chart, or build from source with cargo |
| **Links** | [repository](https://github.com/pgdogdev/pgdog) · [documentation](https://docs.pgdog.dev/) · [benchmark](https://blog.elest.io/pgbouncer-vs-odyssey-vs-pgdog-which-postgres-pooler/) |

## Verdict

PgDog's own pgbench run on an 8-core desktop shows it about 25% ahead of PgBouncer from 50 connections up and slightly behind at 1 and 10 ('on average, by 10%'). An independent run by elest.io on a 4 vCPU VM found the opposite: PgBouncer led at 10, 50 and 100 clients and delivered about 1.75x the throughput per unit of CPU, though PgDog held its throughput better as clients grew. The advantage depends on spare cores; on small machines PgBouncer is as fast or faster.

**Why tier B:** The second run is by elest.io, a hosting company with no stake in either pooler, with versions, settings, machine size and medians of three runs stated (PgDog's exact build was not pinned); the first-party run publishes its configs and the desktop it ran on.

## Use it when

- You need more than pooling: query routing, read/write splitting, load balancing or sharding
- Many client connections on a machine with spare cores, where single-threaded PgBouncer saturates a core
- Pooling a managed database over TLS, which PgDog negotiated out of the box in the elest.io test

## Skip it when

- Small VMs or few connections, where PgBouncer was faster and far cheaper per CPU cycle
- You want the most battle-tested, lightest pooler (PgBouncer used 2.1 MB against PgDog's 7.0 MB)
- AGPL licensing is a problem

## How it is fast

It runs the pooler on a multi-threaded Tokio runtime, so client connections are served by several cores where PgBouncer's libevent loop is capped at one; the extra cores only pay off once there are enough clients and the database can keep up.

## What it costs

- Pre-1.0 software with frequent releases and an open-core model
- Uses more CPU and memory than PgBouncer for the same throughput

## Problems with the evidence

- The first-party run used one machine for Postgres, the poolers and pgbench, with a select-only workload
- The elest.io run did not pin a PgDog release, so its figures are a snapshot of a weekly-shipping project
- Worker count matters: PgDog regressed going from two to four workers on the 4 vCPU VM

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-08</summary>

> As of this writing, PgDog outperforms it, on average, by 10%.
>
> — [pgdog.dev/blog/pgbouncer-vs-pgdog](https://pgdog.dev/blog/pgbouncer-vs-pgdog)

> It's also faster than PgBouncer once we use more than 50 connections.
>
> — [pgdog.dev/blog/pgbouncer-vs-pgdog](https://pgdog.dev/blog/pgbouncer-vs-pgdog)

> 1 15,522 16,729 15,139 10 100,615 101,449 97,908 50 112,112 89,287 110,887 100 110,688 89,146 108,139 250 108,281 88,381 108,037 1,000 102,189 81,021 93,369 2,000 92,783 76,178 88,230
>
> — [pgdog.dev/blog/pgbouncer-vs-pgdog](https://pgdog.dev/blog/pgbouncer-vs-pgdog)

> Both PgDog and PgCat were configured to use 2 worker threads. PgBouncer is single-threaded.
>
> — [pgdog.dev/blog/pgbouncer-vs-pgdog](https://pgdog.dev/blog/pgbouncer-vs-pgdog)

> pgbench -c 50 -t 500000 --protocol simple -S -P 1
>
> — [pgdog.dev/blog/pgbouncer-vs-pgdog](https://pgdog.dev/blog/pgbouncer-vs-pgdog)

> Arch Linux (latest kernel) AMD Ryzen 7 5800X, 8 CPUs, 16 threads 64 GB RAM
>
> — [pgdog.dev/blog/pgbouncer-vs-pgdog](https://pgdog.dev/blog/pgbouncer-vs-pgdog)

> default_pool_size = 10
>
> — [pgdog.dev/blog/pgbouncer-vs-pgdog](https://pgdog.dev/blog/pgbouncer-vs-pgdog)

> taking 104 measurements on a 4 vCPU, 8 GB machine on 8 September 2026
>
> — [blog.elest.io/pgbouncer-vs-odyssey-vs-pgdog-which-postgres-pooler/](https://blog.elest.io/pgbouncer-vs-odyssey-vs-pgdog-which-postgres-pooler/)

> Measured on 8 September 2026 against PgBouncer 1.25.2 and Odyssey 1.5.1. PgDog was a pre-1.0 build from that same week; the project ships weekly and we did not pin a tag, so treat its figures as a snapshot rather than a standing result.
>
> — [blog.elest.io/pgbouncer-vs-odyssey-vs-pgdog-which-postgres-pooler/](https://blog.elest.io/pgbouncer-vs-odyssey-vs-pgdog-which-postgres-pooler/)

> All three poolers connected with strictly aligned settings, pool size 20, transaction mode.
>
> — [blog.elest.io/pgbouncer-vs-odyssey-vs-pgdog-which-postgres-pooler/](https://blog.elest.io/pgbouncer-vs-odyssey-vs-pgdog-which-postgres-pooler/)

> Clients Direct PgBouncer PgDog Odyssey 10 75,948 48,816 40,249 25,377 50 57,907 47,301 42,549 22,687 100 52,865 45,056 42,136 22,682
>
> — [blog.elest.io/pgbouncer-vs-odyssey-vs-pgdog-which-postgres-pooler/](https://blog.elest.io/pgbouncer-vs-odyssey-vs-pgdog-which-postgres-pooler/)

> PgDog gained 10% going to two workers, then regressed at four as it started fighting the database and the load generator for cores. Single-threaded PgBouncer, at 47,758 transactions per second, stayed ahead of both.
>
> — [blog.elest.io/pgbouncer-vs-odyssey-vs-pgdog-which-postgres-pooler/](https://blog.elest.io/pgbouncer-vs-odyssey-vs-pgdog-which-postgres-pooler/)

> PgBouncer 97.6% 2.1 MB 434 PgDog 163.9% 7.0 MB 248
>
> — [blog.elest.io/pgbouncer-vs-odyssey-vs-pgdog-which-postgres-pooler/](https://blog.elest.io/pgbouncer-vs-odyssey-vs-pgdog-which-postgres-pooler/)

> On a sixteen or thirty-two core box with a database able to keep up, the ranking would very likely invert.
>
> — [blog.elest.io/pgbouncer-vs-odyssey-vs-pgdog-which-postgres-pooler/](https://blog.elest.io/pgbouncer-vs-odyssey-vs-pgdog-which-postgres-pooler/)

</details>
