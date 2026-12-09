# redust (async Redis client and RESP parser)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Redis, Cassandra and message-queue clients](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> A small async Redis client whose README shows parity with redis-rs on single commands and about 1.3x on 1000-command pipelines; its RESP parser is several times faster in isolation.

| | |
|---|---|
| **Beats** | redis-rs 1.8.0 (the redis crate), each client on one connection driven sequentially; fred 10.1.0 is also in the table. For the parser, the RESP parser inside redis-rs 1.8.0 and redis-protocol 6.0.0 (fred's parser) |
| **Claimed result** | Criterion medians, redust vs redis-rs 1.8.0 (fred 10.1.0 in brackets): PING 307 vs 317 µs (324); SET + GET with 16 B values 622 vs 632 µs (651); 1 KiB 615 vs 647 µs (642); 64 KiB 44.0 vs 44.0 ms (44.1); pipeline of 10 SETs 316 vs 331 µs (523); 100 SETs 441 vs 498 µs (1.29 ms); 1000 SETs 1.30 vs 1.74 ms (8.17 ms). README: 'about 25% faster than redis-rs and 6× faster than fred at 1000 commands'. In-memory RESP parsing: +OK 34.1 ns owned (18.5 ns borrowed) vs 390 ns for redis-rs's parser and 80.2 ns for redis-protocol; 64 KiB bulk string 1.31 µs vs 8.51 µs (1.49 µs); array of 1000 × 16 B 90.9 µs vs 217 µs, with redis-protocol fastest at 87.5 µs. Encoding a SET command: 210 vs 362 ns at 16 B, 1.21 vs 3.08 µs at 64 KiB. About 1.34x for 1000 pipelined SETs and 1.03x for PING (derived from page data) |
| **Workload** | benches/client.rs runs each client against a local Redis 8.10.3 in Docker Desktop over one connection, sequentially: PING, a SET followed by a GET with 16 B, 1 KiB and 64 KiB values, and pipelines of 10, 100 and 1000 SETs. benches/resp.rs parses RESP frames (+OK, an integer, 1 KiB and 64 KiB bulk strings, arrays of 100 and 1000 16-byte strings) into each library's dynamic value type, and encodes a SET command. |
| **Metric** | latency (criterion median per iteration) |
| **Hardware** | AMD Ryzen 9 3900X |
| **OS** | Windows 10; Redis 8.10.3 in Docker Desktop on the same machine |
| **Toolchain** | Rust 1.95; cargo bench with criterion 0.8.2 (default bench profile) |
| **Measured** | 2026-10-28 |
| **Last commit** | 2026-10-28 |
| **Platforms** | Anywhere Tokio runs; redust-resp has no network dependency |
| **Install** | cargo add redust (optional features: command, model, pool, script); cargo add redust-resp for the parser alone |
| **Links** | [repository](https://github.com/appellation/redust) · [documentation](https://docs.rs/redust) · [benchmark](https://github.com/appellation/redust/blob/4fb866c3219523e44310313da9ea64373f54f9b7/README.md) |

## Verdict

End to end, the README's own numbers show no meaningful gap for ordinary commands: PING is 307 vs 317 µs and SET+GET is within about 5% at every size, because the network round trip dominates. The gap appears only when pipelining many commands (1.30 vs 1.74 ms for 1000 SETs, about 1.34x). The RESP parser is much faster in isolation (34.1 vs 390 ns for +OK), but parsing is a small share of a request, and everything was measured on Windows 10 against Redis in Docker Desktop.

**Why tier A:** First-party, but the benches crate pins redis 1.8, fred 10.1 and redis-protocol 6 and is in the repository, and the CPU, OS, Redis version and Rust version are stated; one machine, criterion medians only.

## Use it when

- You pipeline hundreds of commands at a time and client-side encoding and parsing show up in profiles
- You want to parse or produce RESP without a Redis client, for a proxy or a test server (redust-resp)
- You prefer sending raw argument lists and deserializing replies with serde over a typed command API

## Skip it when

- Your traffic is single commands: the README's own numbers put all three clients within a few percent
- You need Redis Cluster, Sentinel, RESP3 or client-side caching, which redis-rs and fred support and redust's README doesn't mention
- You want a widely used client: redust has a few thousand downloads and one maintainer

## How it is fast

The RESP parser is hand-written (it replaced a nom parser in October 2026), parses through serde, and borrows strings from the input instead of copying them; the tokio-util codec decodes incrementally and hands out bulk strings as Bytes slices of the read buffer. A Connection is a plain Stream/Sink of RESP values, and pipelines write a batch of commands before reading the replies.

## What it costs

- Commands are lists of arguments by default; the typed command layer covers only a few commands behind the command feature
- RESP2 only (the parser crate implements RESP2)
- Single connections are driven sequentially; pooling is an optional deadpool feature

## Problems with the evidence

- First-party benchmark on one desktop, on Windows 10 with Redis running in Docker Desktop, where the network path adds a virtualized hop to every round trip
- Only medians are published; no variance or repeated runs
- The 64 KiB SET+GET case is about 44 ms for every client because of TCP delayed-ACK stalls, as the README says, so it measures the network stack, not the clients
- The parser comparison is against redis-rs's internal parser, which redis-rs users don't call directly; it matters only through the end-to-end numbers
- The project had no commits between October 2023 and October 2026; the benchmarks and the hand-written parser are from the latest burst of work

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-08</summary>

> End-to-end comparison with [redis-rs](https://crates.io/crates/redis) 1.8.0 and [fred](https://crates.io/crates/fred) 10.1.0, each using a single connection driven sequentially. Times are criterion's median estimate per iteration; lower is better.
>
> — [github.com/appellation/redust/blob/4fb866c3219523e44310313da9ea6437…](https://github.com/appellation/redust/blob/4fb866c3219523e44310313da9ea64373f54f9b7/README.md)

> | `PING` | **307 µs** | 317 µs | 324 µs | | `SET` + `GET`, 16 B | **622 µs** | 632 µs | 651 µs | | `SET` + `GET`, 1 KiB | **615 µs** | 647 µs | 642 µs | | `SET` + `GET`, 64 KiB | 44.0 ms | 44.0 ms | 44.1 ms | | pipeline, 10 × `SET` | **316 µs** | 331 µs | 523 µs | | pipeline, 100 × `SET` | **441 µs** | 498 µs | 1.29 ms | | pipeline, 1000 × `SET` | **1.30 ms** | 1.74 ms | 8.17 ms |
>
> — [github.com/appellation/redust/blob/4fb866c3219523e44310313da9ea6437…](https://github.com/appellation/redust/blob/4fb866c3219523e44310313da9ea64373f54f9b7/README.md)

> Single commands are dominated by network round trips, so all three clients are within a few percent of each other; the 64 KiB case is bound by TCP delayed-ACK stalls (~40 ms) for every client. Pipelining is where client overhead shows: redust is about 25% faster than redis-rs and 6× faster than fred at 1000 commands.
>
> — [github.com/appellation/redust/blob/4fb866c3219523e44310313da9ea6437…](https://github.com/appellation/redust/blob/4fb866c3219523e44310313da9ea64373f54f9b7/README.md)

> Measured on an AMD Ryzen 9 3900X running Windows 10 and Rust 1.95, against Redis 8.10.3 in Docker Desktop on the same machine.
>
> — [github.com/appellation/redust/blob/4fb866c3219523e44310313da9ea6437…](https://github.com/appellation/redust/blob/4fb866c3219523e44310313da9ea64373f54f9b7/README.md)

> In-memory comparison with the parser built into [redis-rs](https://crates.io/crates/redis) 1.8.0 and [redis-protocol](https://crates.io/crates/redis-protocol) 6.0.0 (the parser used by fred).
>
> — [github.com/appellation/redust/blob/4fb866c3219523e44310313da9ea6437…](https://github.com/appellation/redust/blob/4fb866c3219523e44310313da9ea64373f54f9b7/resp/README.md)

> | `+OK` | 18.5 ns | **34.1 ns** | 390 ns | 80.2 ns |
>
> — [github.com/appellation/redust/blob/4fb866c3219523e44310313da9ea6437…](https://github.com/appellation/redust/blob/4fb866c3219523e44310313da9ea64373f54f9b7/resp/README.md)

> | bulk string, 64 KiB | 15.1 ns | **1.31 µs** | 8.51 µs | 1.49 µs | | array of 100 × 16 B | 1.93 µs | 9.80 µs | 23.4 µs | **9.40 µs** | | array of 1000 × 16 B | 18.8 µs | 90.9 µs | 217 µs | **87.5 µs** |
>
> — [github.com/appellation/redust/blob/4fb866c3219523e44310313da9ea6437…](https://github.com/appellation/redust/blob/4fb866c3219523e44310313da9ea64373f54f9b7/resp/README.md)

> | 16 B | **210 ns** | 362 ns | 400 ns | | 1 KiB | **219 ns** | 384 ns | 440 ns | | 64 KiB | **1.21 µs** | 3.08 µs | 3.57 µs |
>
> — [github.com/appellation/redust/blob/4fb866c3219523e44310313da9ea6437…](https://github.com/appellation/redust/blob/4fb866c3219523e44310313da9ea64373f54f9b7/resp/README.md)

> - **Zero-copy**: parsed strings borrow from the input wherever possible. Owned data from the   codec shares the read buffer instead of copying out of it.
>
> — [github.com/appellation/redust/blob/4fb866c3219523e44310313da9ea6437…](https://github.com/appellation/redust/blob/4fb866c3219523e44310313da9ea64373f54f9b7/resp/README.md)

> criterion = { version = "0.8.2", features = ["async_tokio"] } fred = { version = "10.1", default-features = false, features = ["i-keys", "i-server"] } redis = { version = "1.8", default-features = false, features = ["tokio-comp"] } redis-protocol = { version = "6", features = ["resp2"] }
>
> — [github.com/appellation/redust/blob/4fb866c3219523e44310313da9ea6437…](https://github.com/appellation/redust/blob/4fb866c3219523e44310313da9ea64373f54f9b7/benches/Cargo.toml)

</details>
