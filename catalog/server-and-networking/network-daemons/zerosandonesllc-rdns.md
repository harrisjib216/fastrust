# rDNS (rdns-server, caching DNS resolver and authoritative server)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [DNS, time and routing daemons](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Rust DNS server whose own benchmark puts it level with multi-threaded Unbound on cached queries, not faster, with Unbound ahead on latency.

| | |
|---|---|
| **Beats** | Unbound 1.19 as a caching forwarder on all 24 cores (num-threads 24, so-reuseport yes) |
| **Claimed result** | Cached UDP queries per second, rDNS vs Unbound (medians of 3): 50 clients 639,581 vs 596,564 (1.07x); 100 clients 621,983 vs 621,024 (1.00x); 200 clients 605,527 vs 615,914 (0.98x); 500 clients 565,544 vs 609,617 (0.93x). Average latency 98-116 us for rDNS against 70-79 us for Unbound. The earlier claim, against single-threaded Unbound 1.19.2, was 1.30x at 50 clients and 1.53x at 10 |
| **Workload** | dnsperf with 12 sender threads, 10-second runs at 50, 100, 200 and 500 concurrent clients, replaying 100 unique queries (A, AAAA, MX, NS, TXT, NXDOMAIN) that are all cached; both servers forward to 1.1.1.1 with DNSSEC off and logging at error level, on the same machine as the load generator. |
| **Metric** | queries per second (cached, UDP) and average latency |
| **Hardware** | 24-core AMD64 machine, 32 GB RAM |
| **OS** | Linux 6.6.87 (WSL2) |
| **Toolchain** | rDNS v1.17.17 built with LTO fat, codegen-units=1, target-cpu=native; Unbound 1.19; dnsperf; Rust version not stated |
| **Measured** | 2026-07-08 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Linux, FreeBSD and macOS |
| **Install** | cargo install rdns-server, or a release binary; configured with a TOML file |
| **Links** | [repository](https://github.com/ZerosAndOnesLLC/rDNS) · [documentation](https://zerosandonesllc.github.io/rDNS/) · [benchmark](https://github.com/ZerosAndOnesLLC/rDNS/blob/1ca63e6f2851444fb00c9e110491541b4d4cda69/BENCHMARKS.md) |

## Verdict

The project now claims parity, not a speedup, and its own table supports that. On cached queries rDNS v1.17.17 served 1.07x Unbound's rate at 50 clients, 1.00x at 100, 0.98x at 200 and 0.93x at 500. The project itself gives run-to-run variance as ±5-10%. Unbound had lower average latency at every concurrency level tested, about 70-79 µs against 98-116 µs. The project's earlier 1.30x-1.53x lead came from a single-threaded Unbound. The July 2026 rewrite of BENCHMARKS.md withdrew those numbers.

**Why tier C:** First-party. The benchmark script, query file and both server configurations are in the repository, along with rDNS's build flags, Unbound's settings and the dnsperf parameters. The CPU is given only as 24 AMD64 cores under WSL2, the Rust version is not stated, and the load generator shares the machine.

## Use it when

- You want a memory-safe caching resolver or forwarder that also serves authoritative zones, DNS-over-TLS and RPZ from one binary, and Unbound-level cached throughput is enough
- You are tuning a Rust DNS hot path: the BENCHMARKS.md write-up of each optimization round, with perf profiles, is a useful guide

## Skip it when

- You want more cached throughput than Unbound: the published numbers are level, within the stated run-to-run variance
- Tail or average latency under load matters most: Unbound was faster at every concurrency level tested
- You need a long production record: Unbound has been deployed for many years, and rDNS's repository dates from 2026

## How it is fast

Cache hits stay on a synchronous fast path inside the receive loop. It parses only the question from the wire, takes a read lock on one of 256 cache shards and copies a response that was encoded once and stored with the entry, patching only the TTLs. Each worker has its own SO_REUSEPORT socket. Hashing uses FxHash. Unbound gets most of the same scaling from num-threads and so-reuseport, which is why the two come out level.

## What it costs

- A young codebase compared with Unbound, BIND or Knot Resolver
- Cached performance depends on its own sharded cache and precomputed responses, which add memory per entry

## Problems with the evidence

- First-party, measured under WSL2 with the load generator on the same 24 cores as the server
- Only cached queries were measured. Cold-cache recursion, DNSSEC validation and authoritative serving were not compared
- Earlier README and BENCHMARKS.md versions claimed 1.30x-1.53x leads, against Unbound with one thread. Copies of those numbers may still circulate, for example in older crate documentation
- The project says rDNS's single-client throughput is lower than Unbound's, because SO_REUSEPORT sends one source to one worker

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-08</summary>

> **Both servers use all cores** — earlier revisions of this document compared against a single-threaded Unbound, which is not a fair throughput test; the numbers below are all-cores-vs-all-cores.
>
> — [github.com/ZerosAndOnesLLC/rDNS/blob/1ca63e6f2851444fb00c9e11049154…](https://github.com/ZerosAndOnesLLC/rDNS/blob/1ca63e6f2851444fb00c9e110491541b4d4cda69/BENCHMARKS.md)

> | CPU | 24 cores (AMD64) | | RAM | 32 GB | | OS | Linux 6.6.87 (WSL2) | | rDNS | v1.17.17, release build (LTO fat, codegen-units=1, `target-cpu=native`) | | Unbound | 1.19, `num-threads: 24`, `so-reuseport: yes`, module-config: iterator | | Workload | 100 unique queries (A, AAAA, MX, NS, TXT, NXDOMAIN), all cached | | Tool | `dnsperf`, 12 sender threads, 10-second runs, medians of 3 |
>
> — [github.com/ZerosAndOnesLLC/rDNS/blob/1ca63e6f2851444fb00c9e11049154…](https://github.com/ZerosAndOnesLLC/rDNS/blob/1ca63e6f2851444fb00c9e110491541b4d4cda69/BENCHMARKS.md)

> | 50 | 639,581 | 596,564 | 1.07x | rDNS | | 100 | 621,983 | 621,024 | 1.00x | Parity | | 200 | 605,527 | 615,914 | 0.98x | ~Parity | | 500 | 565,544 | 609,617 | 0.93x | Unbound |
>
> — [github.com/ZerosAndOnesLLC/rDNS/blob/1ca63e6f2851444fb00c9e11049154…](https://github.com/ZerosAndOnesLLC/rDNS/blob/1ca63e6f2851444fb00c9e110491541b4d4cda69/BENCHMARKS.md)

> | 50 | 98 us | 76 us | | 100 | 110 us | 70 us | | 200 | 107 us | 74 us | | 500 | 116 us | 79 us |
>
> — [github.com/ZerosAndOnesLLC/rDNS/blob/1ca63e6f2851444fb00c9e11049154…](https://github.com/ZerosAndOnesLLC/rDNS/blob/1ca63e6f2851444fb00c9e110491541b4d4cda69/BENCHMARKS.md)

> Numbers are medians of 3 runs. The load generator is co-located, so run-to-run variance is real (±5–10%); treat the two servers as at parity rather than reading a precise multiplier into any single row.
>
> — [github.com/ZerosAndOnesLLC/rDNS/blob/1ca63e6f2851444fb00c9e11049154…](https://github.com/ZerosAndOnesLLC/rDNS/blob/1ca63e6f2851444fb00c9e110491541b4d4cda69/BENCHMARKS.md)

> These benchmarks measure cached query throughput only. Cold-cache performance depends on upstream latency and is not measured here.
>
> — [github.com/ZerosAndOnesLLC/rDNS/blob/1ca63e6f2851444fb00c9e11049154…](https://github.com/ZerosAndOnesLLC/rDNS/blob/1ca63e6f2851444fb00c9e110491541b4d4cda69/BENCHMARKS.md)

> Single-client performance is lower than Unbound because SO_REUSEPORT distributes by flow hash — with one source, only one of N workers receives packets.
>
> — [github.com/ZerosAndOnesLLC/rDNS/blob/1ca63e6f2851444fb00c9e11049154…](https://github.com/ZerosAndOnesLLC/rDNS/blob/1ca63e6f2851444fb00c9e110491541b4d4cda69/BENCHMARKS.md)

> The wire body (compression resolved, TTL placeholders) is now built once and memoized on the entry; hits `memcpy` it and patch the TTL fields.
>
> — [github.com/ZerosAndOnesLLC/rDNS/blob/1ca63e6f2851444fb00c9e11049154…](https://github.com/ZerosAndOnesLLC/rDNS/blob/1ca63e6f2851444fb00c9e110491541b4d4cda69/BENCHMARKS.md)

> Earlier releases published far higher multipliers, but those compared against a **single-threaded** Unbound — this table is the honest all-cores-vs-all-cores result.
>
> — [github.com/ZerosAndOnesLLC/rDNS/blob/1ca63e6f2851444fb00c9e11049154…](https://github.com/ZerosAndOnesLLC/rDNS/blob/1ca63e6f2851444fb00c9e110491541b4d4cda69/README.md)

> # Multi-threaded, matching rDNS's use of all cores for a fair comparison.     num-threads: 24     so-reuseport: yes
>
> — [github.com/ZerosAndOnesLLC/rDNS/blob/1ca63e6f2851444fb00c9e11049154…](https://github.com/ZerosAndOnesLLC/rDNS/blob/1ca63e6f2851444fb00c9e110491541b4d4cda69/bench/unbound-bench.conf)

> | Unbound | 1.19.2-1ubuntu3.7, single-threaded, module-config: iterator |
>
> — [github.com/ZerosAndOnesLLC/rDNS/blob/ce6b3c2e09c572ed12c5a1dd7dd3ee…](https://github.com/ZerosAndOnesLLC/rDNS/blob/ce6b3c2e09c572ed12c5a1dd7dd3ee7710c4d9a5/BENCHMARKS.md)

> | 10 | 401,752 | 262,187 | 1.53x | rDNS | | 50 | 437,434 | 335,813 | 1.30x | rDNS |
>
> — [github.com/ZerosAndOnesLLC/rDNS/blob/ce6b3c2e09c572ed12c5a1dd7dd3ee…](https://github.com/ZerosAndOnesLLC/rDNS/blob/ce6b3c2e09c572ed12c5a1dd7dd3ee7710c4d9a5/BENCHMARKS.md)

</details>
