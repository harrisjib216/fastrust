# amqprs (async RabbitMQ / AMQP 0-9-1 client)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Redis, Cassandra and message-queue clients](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Lock-free async RabbitMQ client; published twice as fast as lapin 2.1 with a third of the CPU in its author's 2023 test, but level with it on consuming.

| | |
|---|---|
| **Beats** | lapin 2.1.1, the most-used Rust AMQP client, on a single-threaded Tokio runtime (February 2023); lapin is now 4.x |
| **Claimed result** | README: 'It's probably the best performance among existing Rust clients.' Publishing, single run under perf stat: 1.532406315 seconds elapsed vs 3.067579338 for lapin (2.0x), 483.68 vs 1381.09 msec task-clock (2.9x less CPU), 2675 vs 106891 context switches. Consuming: criterion time 32.675 ms vs 32.598 ms for lapin (a tie); single run 0.213868728 vs 0.200998869 seconds elapsed (lapin 1.06x faster), 32.68 vs 73.32 msec task-clock (2.2x less CPU) (ratios derived from page data). |
| **Workload** | Publishing a fixed list of messages to amq.topic (sizes following the Fibonacci sequence from 0 bytes up to the first size above the negotiated frame_max, repeated 32 times, so on the order of a thousand messages) and waiting until the queue holds them all; consuming the same messages from a prefilled queue. One connection and channel per client, both on a current-thread Tokio runtime against a local RabbitMQ. |
| **Metric** | time |
| **OS** | Linux (perf and strace); RabbitMQ from the bitnami image, version not stated |
| **Toolchain** | cargo bench (release) with criterion 0.4 and a single-shot harness run under perf stat; amqprs built with its traces feature; lapin 2.1.1, tokio 1.23.1 from Cargo.lock; rustc not stated |
| **Measured** | 2023-02 |
| **Last commit** | 2026-11-18 |
| **Platforms** | Tokio; RabbitMQ (AMQP 0-9-1); TLS through rustls (tls feature) |
| **Install** | cargo add amqprs |
| **Links** | [repository](https://github.com/gftea/amqprs) · [documentation](https://docs.rs/amqprs) · [benchmark](https://github.com/gftea/amqprs/blob/561604045451e3fb35e7895d73852627b6c03020/benchmarks/README.md) |

## Verdict

The README says amqprs probably has the best performance of the Rust clients. Its author's one comparison with lapin 2.1.1 backs that for publishing: 2.0x faster in wall time and with about a third of the CPU time. For consuming, wall time was a tie in criterion and lapin was 6% faster in the single-shot run; amqprs only used less CPU. lapin has had two major releases since, and nobody has rerun the comparison.

**Why tier C:** First-party run with public benchmark code and a committed Cargo.lock pinning lapin, but no CPU, OS version or rustc stated and a single timed run per client for the publish figures.

## Use it when

- Publishing is CPU- or latency-bound and you are on Tokio
- You want a small dependency tree and an API kept close to the Python RabbitMQ client's

## Skip it when

- Consumer throughput is what matters: the published consume times were level with lapin
- You need an executor other than Tokio, which lapin supports

## How it is fast

amqprs keeps no locks in the client: each connection and channel is served by Tokio tasks that own their state and pass frames over channels to the task that writes the socket. lapin 2.x drove the socket from its own I/O-loop thread, so every frame crossed threads; the strace tables show lapin's time in futex and epoll_wait calls, and it made 40 times as many context switches.

## What it costs

- Tokio only
- Smaller user base than lapin, and fewer integrations (lapin has deadpool-lapin and bb8-lapin pools)

## Problems with the evidence

- First-party benchmark by amqprs's author; no CPU, OS version or rustc stated, and RabbitMQ ran locally
- The publish figures come from one perf stat run per client; criterion's publish results are only in SVG charts
- The benchmark Cargo.toml asks for lapin "*", and the committed Cargo.lock resolved it to 2.1.1; lapin is now 4.13 and has been substantially reworked since, with no newer comparison
- The lapin publish loop awaits the publisher-confirm future of every message as well as the publish itself, while amqprs awaits only the publish; with confirms off this should resolve at once, but it is a difference in the harness
- The amqprs runs were built with its traces feature on

## Evidence

<details>
<summary>21 quotes from the sources, checked 2026-12-08</summary>

> It's probably the best performance among existing Rust clients.
>
> — [github.com/gftea/amqprs/blob/5455d7c707630b1ba2a7e2f12ffab5e8e8699f…](https://github.com/gftea/amqprs/blob/5455d7c707630b1ba2a7e2f12ffab5e8e8699f03/amqprs/README.md)

> 3. lock free: no mutex/lock in client library itself.
>
> — [github.com/gftea/amqprs/blob/5455d7c707630b1ba2a7e2f12ffab5e8e8699f…](https://github.com/gftea/amqprs/blob/5455d7c707630b1ba2a7e2f12ffab5e8e8699f03/amqprs/README.md)

> - both use tokio runtime - both use single-threaded runtime - benchmarking publishing or consuming messages independently
>
> — [github.com/gftea/amqprs/blob/561604045451e3fb35e7895d73852627b6c030…](https://github.com/gftea/amqprs/blob/561604045451e3fb35e7895d73852627b6c03020/benchmarks/README.md)

> Performance counter stats for 'target/release/deps/native_pub_amqprs-c3689813d5510222':                  483.68 msec task-clock
>
> — [github.com/gftea/amqprs/blob/561604045451e3fb35e7895d73852627b6c030…](https://github.com/gftea/amqprs/blob/561604045451e3fb35e7895d73852627b6c03020/benchmarks/README.md)

> 2675      context-switches
>
> — [github.com/gftea/amqprs/blob/561604045451e3fb35e7895d73852627b6c030…](https://github.com/gftea/amqprs/blob/561604045451e3fb35e7895d73852627b6c03020/benchmarks/README.md)

> 1.532406315 seconds time elapsed
>
> — [github.com/gftea/amqprs/blob/561604045451e3fb35e7895d73852627b6c030…](https://github.com/gftea/amqprs/blob/561604045451e3fb35e7895d73852627b6c03020/benchmarks/README.md)

> Performance counter stats for 'target/release/deps/native_pub_lapin-06aebe3a278e95b7':              1381.09 msec task-clock
>
> — [github.com/gftea/amqprs/blob/561604045451e3fb35e7895d73852627b6c030…](https://github.com/gftea/amqprs/blob/561604045451e3fb35e7895d73852627b6c03020/benchmarks/README.md)

> 106891      context-switches
>
> — [github.com/gftea/amqprs/blob/561604045451e3fb35e7895d73852627b6c030…](https://github.com/gftea/amqprs/blob/561604045451e3fb35e7895d73852627b6c03020/benchmarks/README.md)

> 3.067579338 seconds time elapsed
>
> — [github.com/gftea/amqprs/blob/561604045451e3fb35e7895d73852627b6c030…](https://github.com/gftea/amqprs/blob/561604045451e3fb35e7895d73852627b6c03020/benchmarks/README.md)

> amqprs-basic-consume    time:   [32.134 ms 32.675 ms 33.225 ms]
>
> — [github.com/gftea/amqprs/blob/561604045451e3fb35e7895d73852627b6c030…](https://github.com/gftea/amqprs/blob/561604045451e3fb35e7895d73852627b6c03020/benchmarks/README.md)

> lapin-basic-consume     time:   [31.967 ms 32.598 ms 33.302 ms]
>
> — [github.com/gftea/amqprs/blob/561604045451e3fb35e7895d73852627b6c030…](https://github.com/gftea/amqprs/blob/561604045451e3fb35e7895d73852627b6c03020/benchmarks/README.md)

> 32.68 msec task-clock
>
> — [github.com/gftea/amqprs/blob/561604045451e3fb35e7895d73852627b6c030…](https://github.com/gftea/amqprs/blob/561604045451e3fb35e7895d73852627b6c03020/benchmarks/README.md)

> 0.213868728 seconds time elapsed
>
> — [github.com/gftea/amqprs/blob/561604045451e3fb35e7895d73852627b6c030…](https://github.com/gftea/amqprs/blob/561604045451e3fb35e7895d73852627b6c03020/benchmarks/README.md)

> 73.32 msec task-clock
>
> — [github.com/gftea/amqprs/blob/561604045451e3fb35e7895d73852627b6c030…](https://github.com/gftea/amqprs/blob/561604045451e3fb35e7895d73852627b6c03020/benchmarks/README.md)

> 0.200998869 seconds time elapsed
>
> — [github.com/gftea/amqprs/blob/561604045451e3fb35e7895d73852627b6c030…](https://github.com/gftea/amqprs/blob/561604045451e3fb35e7895d73852627b6c03020/benchmarks/README.md)

> | 39.30 |   0.200329 |          6 |    28706 |        7 |futex
>
> — [github.com/gftea/amqprs/blob/561604045451e3fb35e7895d73852627b6c030…](https://github.com/gftea/amqprs/blob/561604045451e3fb35e7895d73852627b6c03020/benchmarks/README.md)

> name = "lapin" version = "2.1.1"
>
> — [github.com/gftea/amqprs/blob/561604045451e3fb35e7895d73852627b6c030…](https://github.com/gftea/amqprs/blob/561604045451e3fb35e7895d73852627b6c03020/Cargo.lock)

> lapin = { version = "*" }
>
> — [github.com/gftea/amqprs/blob/561604045451e3fb35e7895d73852627b6c030…](https://github.com/gftea/amqprs/blob/561604045451e3fb35e7895d73852627b6c03020/benchmarks/Cargo.toml)

> CARGO_OPTS="-F traces"
>
> — [github.com/gftea/amqprs/blob/561604045451e3fb35e7895d73852627b6c030…](https://github.com/gftea/amqprs/blob/561604045451e3fb35e7895d73852627b6c03020/benchmarks/run_native.sh)

> let fib = Fib::new(100);
>
> — [github.com/gftea/amqprs/blob/561604045451e3fb35e7895d73852627b6c030…](https://github.com/gftea/amqprs/blob/561604045451e3fb35e7895d73852627b6c03020/benchmarks/src/common/mod.rs)

> .await                 .unwrap()                 .await                 .unwrap();
>
> — [github.com/gftea/amqprs/blob/561604045451e3fb35e7895d73852627b6c030…](https://github.com/gftea/amqprs/blob/561604045451e3fb35e7895d73852627b6c03020/benchmarks/src/native_pub_lapin.rs)

</details>
