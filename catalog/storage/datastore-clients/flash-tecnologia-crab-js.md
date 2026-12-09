# kafka-crab-js (Kafka client for Node.js on Rust and librdkafka, against KafkaJS)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Redis, Cassandra and message-queue clients](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Kafka client for Node.js built on Rust, napi-rs and librdkafka that consumed small messages 1.98x faster than KafkaJS in batch mode and 1.40x faster one message at a time, with less JS heap.

| | |
|---|---|
| **Beats** | KafkaJS 2.2.4, the most used pure-JavaScript Kafka client; @platformatic/kafka 2.11.0 as a second JavaScript client |
| **Claimed result** | Apple M4, Node.js 24.20.0, three local brokers, small messages, aggregate msg/s: kafka-crab-js Web batch 1,663,382; @platformatic/kafka message stream 998,122; kafka-crab-js Web serial 915,664; KafkaJS eachBatch 841,194; KafkaJS eachMessage 655,365; KafkaJS eachMessage with concurrency 3 646,613. Batch 1.98x KafkaJS eachBatch and serial 1.40x KafkaJS eachMessage. Peak JS heap 29.0 MiB (crab batch) vs 71.7 MiB (KafkaJS batch); peak RSS 266.3 MiB vs 238.9 MiB |
| **Workload** | Consuming small records (73-75-byte values, 11-byte keys, one header) from a two-partition topic on three local brokers, counting messages in the handler; 20,000 warmup then 20,000 measured messages per run, 120 runs per scenario across four processes |
| **Metric** | aggregate messages per second; peak RSS and JS heap; GC time |
| **Hardware** | Apple M4, 10 CPUs, 16 GiB RAM |
| **OS** | macOS (Darwin 25.6.0, arm64) |
| **Toolchain** | Node.js 24.20.0; kafka-crab-js development build after 4.1.3 (napi-rs 3, rust-rdkafka 0.39 over librdkafka); KafkaJS 2.2.4; @platformatic/kafka 2.11.0 |
| **Measured** | 2026-09-12 |
| **Last commit** | 2026-11-11 |
| **Platforms** | Node.js 24 addon (napi-rs) with prebuilt binaries for Linux (glibc and musl) and macOS; librdkafka bundled |
| **Install** | npm install kafka-crab-js |
| **Links** | [repository](https://github.com/flash-tecnologia/crab-js) · [documentation](https://www.npmjs.com/package/kafka-crab-js) · [benchmark](https://github.com/flash-tecnologia/crab-js/blob/6d8db9d2568027df06e9caa0a96474e83161fbec/BENCHMARKS.md) |

## Verdict

In a 960-run September 2026 capture on an Apple M4, the Rust/librdkafka consumer delivered 1.66M messages/s in batch mode, 1.98x KafkaJS eachBatch, and 916K messages/s serially, 1.40x KafkaJS eachMessage, with less than half of KafkaJS's peak JS heap. The JavaScript @platformatic/kafka stream beat crab's serial mode, and the numbers are from an unpublished development build.

**Why tier A:** First-party, but with a public harness, exact reproduction commands, binding fingerprints, stated host (Apple M4, Darwin 25.6.0), Node.js 24.20.0 and competitor versions, and 120 runs per scenario with dispersion reported.

## Use it when

- A Node.js service consumes high-volume Kafka topics and KafkaJS's CPU or heap use is the limit
- You can process messages in batches

## Skip it when

- You need message-at-a-time streaming throughput: @platformatic/kafka (pure JavaScript) beat crab's serial mode in the same run
- You can't ship native binaries or need platforms beyond Linux and macOS

## How it is fast

Fetching, decoding and batching happen in librdkafka's C threads and Rust, and messages cross into JavaScript in batches (4,096 messages or 2 ms in the tested configuration) or through a prefetch queue, so the event loop sees few, large handoffs. KafkaJS implements the Kafka protocol, buffering and decoding in JavaScript on the main thread, which costs CPU and creates garbage per message (its GC share was 7-11% against crab's 3-4%).

## What it costs

- A native addon bundling librdkafka, so librdkafka's configuration model and failure modes apply
- Batch delivery changes handler structure compared with KafkaJS eachMessage

## Problems with the evidence

- The tested build was an unpublished development snapshot after 4.1.3; the page says results must not be attributed to the published 4.1.3
- Default fetch backoff differs between crab versions and clients; only two partitions held data
- Crab batch had higher peak RSS than KafkaJS (266.3 vs 238.9 MiB) even with a smaller JS heap
- Local single-host brokers; no claims about replicated durability or failure recovery

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-08</summary>

> | kafka-crab-js development · Web batch       |       1,663,382 | 1,824,367 | 1,201,649 | 2,041,085 | | @platformatic/kafka 2.11.0 · message stream |         998,122 | 1,025,488 |   805,694 | 1,230,523 | | kafka-crab-js development · Web serial      |         915,664 |   969,084 |   648,395 | 1,026,582 | | KafkaJS 2.2.4 · eachBatch                   |         841,194 |   875,562 |   620,807 |   93…
>
> — [github.com/flash-tecnologia/crab-js/blob/6d8db9d2568027df06e9caa0a9…](https://github.com/flash-tecnologia/crab-js/blob/6d8db9d2568027df06e9caa0a96474e83161fbec/BENCHMARKS.md)

> The September 12, 2026 development build delivered **1.66 million messages/s in batch mode**, **1.98× KafkaJS `eachBatch`**, in this small-message consumer workload. Serial delivered **916 thousand messages/s**, **1.40× KafkaJS `eachMessage`**. Platformatic's message stream was faster than crab serial.
>
> — [github.com/flash-tecnologia/crab-js/blob/6d8db9d2568027df06e9caa0a9…](https://github.com/flash-tecnologia/crab-js/blob/6d8db9d2568027df06e9caa0a96474e83161fbec/BENCHMARKS.md)

> Current batch peaked at 29.0 MiB of JS heap versus KafkaJS batch's 71.7 MiB, about 60% lower in this capture. Its RSS was 266.3 MiB versus 238.9 MiB.
>
> — [github.com/flash-tecnologia/crab-js/blob/6d8db9d2568027df06e9caa0a9…](https://github.com/flash-tecnologia/crab-js/blob/6d8db9d2568027df06e9caa0a96474e83161fbec/BENCHMARKS.md)

> | Host                    | Apple M4, 10 CPUs, 16 GiB RAM, Darwin 25.6.0, arm64                                                  | | Runtime                 | Node.js 24.20.0; `node --expose-gc --import tsx consumer.ts`                                         |
>
> — [github.com/flash-tecnologia/crab-js/blob/6d8db9d2568027df06e9caa0a9…](https://github.com/flash-tecnologia/crab-js/blob/6d8db9d2568027df06e9caa0a96474e83161fbec/BENCHMARKS.md)

> | Sample                  | 32 records per nonempty partition; 73/75-byte values, 11-byte keys, one 38-byte header entry         |
>
> — [github.com/flash-tecnologia/crab-js/blob/6d8db9d2568027df06e9caa0a9…](https://github.com/flash-tecnologia/crab-js/blob/6d8db9d2568027df06e9caa0a96474e83161fbec/BENCHMARKS.md)

> | kafka-crab-js development · Web batch       |        62.01 |    4.29% |     61 |               2.29 |             0 |
>
> — [github.com/flash-tecnologia/crab-js/blob/6d8db9d2568027df06e9caa0a9…](https://github.com/flash-tecnologia/crab-js/blob/6d8db9d2568027df06e9caa0a96474e83161fbec/BENCHMARKS.md)

> | KafkaJS 2.2.4 · eachMessage                 |       396.02 |   10.81% |    295 |               3.87 |             0 |
>
> — [github.com/flash-tecnologia/crab-js/blob/6d8db9d2568027df06e9caa0a9…](https://github.com/flash-tecnologia/crab-js/blob/6d8db9d2568027df06e9caa0a96474e83161fbec/BENCHMARKS.md)

> The current results must not be attributed to the published 4.1.3 package.
>
> — [github.com/flash-tecnologia/crab-js/blob/6d8db9d2568027df06e9caa0a9…](https://github.com/flash-tecnologia/crab-js/blob/6d8db9d2568027df06e9caa0a96474e83161fbec/BENCHMARKS.md)

> Build Kafka services in JavaScript and TypeScript with Rust, NAPI-RS, and librdkafka handling the native transport.
>
> — [github.com/flash-tecnologia/crab-js/blob/6d8db9d2568027df06e9caa0a9…](https://github.com/flash-tecnologia/crab-js/blob/6d8db9d2568027df06e9caa0a96474e83161fbec/packages/kafka-crab-js/README.md)

</details>
