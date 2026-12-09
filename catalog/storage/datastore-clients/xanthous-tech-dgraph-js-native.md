# dgraph-js-native (Neon wrapper of the dgraph-tonic Rust gRPC client, against dgraph-js)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Redis, Cassandra and message-queue clients](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> A 2020 Neon wrapper of a Rust gRPC Dgraph client that ran mutation transactions 1.2x to 2.1x faster than dgraph-js in single runs.

| | |
|---|---|
| **Beats** | dgraph-js 20.3, Dgraph's official Node.js client over the grpc package |
| **Claimed result** | ms per transaction run, native vs dgraph-js: 10 batches x 10 nodes x 1 predicate 88 vs 139; 10x100x100 4507 vs 6105; 10x1000x10 4793 vs 6666; 100x10x100 15955 vs 33062; 100x100x10 16993 vs 33128; 10x1000x100 48270 vs DNF. That is 1.35x to 2.07x in these cases, and 1.17x to 2.07x across all cells both finished (derived from page data) |
| **Workload** | One transaction pushing batches of N-Quad mutations (10 or 100 batches of 10 to 1,000 nodes with 1 to 100 random predicates each) to a local Dgraph alpha, then discarding |
| **Metric** | wall-clock milliseconds per configuration, single run |
| **Toolchain** | Node.js 12.16.3 (volta pin); Neon 0.4, dgraph-tonic fork on tokio 0.2; dgraph-js ^20.3.0; Dgraph v20.03.0 in Docker |
| **Measured** | 2020-05-14 |
| **Last commit** | 2020-05-20 |
| **Platforms** | Node.js addon (Neon 0.4) |
| **Install** | npm install dgraph-js-native |
| **Links** | [repository](https://github.com/xanthous-tech/dgraph-js-native) · [documentation](https://www.npmjs.com/package/dgraph-js-native) · [benchmark](https://github.com/xanthous-tech/dgraph-js-native-benchmarks/blob/16d87ae0d1e333c92ffccec6f664c539b14a0519/README.md) |

## Verdict

In single Date.now() timings against a local Dgraph 20.03, the native client finished mutation transactions 1.2x to 2.1x faster than dgraph-js in every case both completed (88 vs 139 ms for the smallest case, 15955 vs 33062 ms for 100 batches of 10 nodes with 100 predicates) and completed several large cases where dgraph-js did not finish. That is a real but modest gain from 2020, one run per cell, against the deprecated native grpc package rather than today's @grpc/grpc-js.

**Why tier C:** First-party benchmark repository with script and docker-compose; one run per configuration, no hardware stated.

## Use it when

- You are reproducing 2020-era Dgraph ingestion from Node; there is no maintained release

## Skip it when

- You need a supported client: dgraph-js on @grpc/grpc-js is maintained, this is not

## How it is fast

Mutations are serialised and sent by tonic's HTTP/2 gRPC stack inside Rust, avoiding the JavaScript protobuf encoding and the grpc package's per-call overhead in Node.

## What it costs

- API differs from dgraph-js in client construction; native addon on Neon 0.4

## Problems with the evidence

- One run per configuration with Date.now()
- The script at that commit only re-runs the largest JS cases, so most JS cells come from an earlier edit
- Baseline used the deprecated native grpc package

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-09</summary>

> The motivation behind this client is to eliminate performance bottleneck between NodeJS gRPC related libraries and dGraph by wrapping a native gRPC client ([dgraph-tonic](https://github.com/selmeci/dgraph-tonic)) and using in NodeJS.
>
> — [github.com/xanthous-tech/dgraph-js-native/blob/69a60e9eef661434283f…](https://github.com/xanthous-tech/dgraph-js-native/blob/69a60e9eef661434283f9acbe562f66c06f48330/README.md)

> |10     |10           |1        |88       |
>
> — [github.com/xanthous-tech/dgraph-js-native-benchmarks/blob/16d87ae0d…](https://github.com/xanthous-tech/dgraph-js-native-benchmarks/blob/16d87ae0d1e333c92ffccec6f664c539b14a0519/README.md)

> |10     |10           |1        |139      |
>
> — [github.com/xanthous-tech/dgraph-js-native-benchmarks/blob/16d87ae0d…](https://github.com/xanthous-tech/dgraph-js-native-benchmarks/blob/16d87ae0d1e333c92ffccec6f664c539b14a0519/README.md)

> |10     |100          |100      |4507     |
>
> — [github.com/xanthous-tech/dgraph-js-native-benchmarks/blob/16d87ae0d…](https://github.com/xanthous-tech/dgraph-js-native-benchmarks/blob/16d87ae0d1e333c92ffccec6f664c539b14a0519/README.md)

> |10     |100          |100      |6105     |
>
> — [github.com/xanthous-tech/dgraph-js-native-benchmarks/blob/16d87ae0d…](https://github.com/xanthous-tech/dgraph-js-native-benchmarks/blob/16d87ae0d1e333c92ffccec6f664c539b14a0519/README.md)

> |10     |1000         |10       |4793     |
>
> — [github.com/xanthous-tech/dgraph-js-native-benchmarks/blob/16d87ae0d…](https://github.com/xanthous-tech/dgraph-js-native-benchmarks/blob/16d87ae0d1e333c92ffccec6f664c539b14a0519/README.md)

> |10     |1000         |10       |6666     |
>
> — [github.com/xanthous-tech/dgraph-js-native-benchmarks/blob/16d87ae0d…](https://github.com/xanthous-tech/dgraph-js-native-benchmarks/blob/16d87ae0d1e333c92ffccec6f664c539b14a0519/README.md)

> |100    |10           |100      |15955    |
>
> — [github.com/xanthous-tech/dgraph-js-native-benchmarks/blob/16d87ae0d…](https://github.com/xanthous-tech/dgraph-js-native-benchmarks/blob/16d87ae0d1e333c92ffccec6f664c539b14a0519/README.md)

> |100    |10           |100      |33062    |
>
> — [github.com/xanthous-tech/dgraph-js-native-benchmarks/blob/16d87ae0d…](https://github.com/xanthous-tech/dgraph-js-native-benchmarks/blob/16d87ae0d1e333c92ffccec6f664c539b14a0519/README.md)

> |100    |100          |10       |16993    |
>
> — [github.com/xanthous-tech/dgraph-js-native-benchmarks/blob/16d87ae0d…](https://github.com/xanthous-tech/dgraph-js-native-benchmarks/blob/16d87ae0d1e333c92ffccec6f664c539b14a0519/README.md)

> |100    |100          |10       |33128    |
>
> — [github.com/xanthous-tech/dgraph-js-native-benchmarks/blob/16d87ae0d…](https://github.com/xanthous-tech/dgraph-js-native-benchmarks/blob/16d87ae0d1e333c92ffccec6f664c539b14a0519/README.md)

> |10     |1000         |100      |48270    |
>
> — [github.com/xanthous-tech/dgraph-js-native-benchmarks/blob/16d87ae0d…](https://github.com/xanthous-tech/dgraph-js-native-benchmarks/blob/16d87ae0d1e333c92ffccec6f664c539b14a0519/README.md)

> |10     |1000         |100      |DNF      |
>
> — [github.com/xanthous-tech/dgraph-js-native-benchmarks/blob/16d87ae0d…](https://github.com/xanthous-tech/dgraph-js-native-benchmarks/blob/16d87ae0d1e333c92ffccec6f664c539b14a0519/README.md)

> "node": "12.16.3",
>
> — [github.com/xanthous-tech/dgraph-js-native-benchmarks/blob/16d87ae0d…](https://github.com/xanthous-tech/dgraph-js-native-benchmarks/blob/16d87ae0d1e333c92ffccec6f664c539b14a0519/package.json)

> image: dgraph/dgraph:v20.03.0
>
> — [github.com/xanthous-tech/dgraph-js-native-benchmarks/blob/16d87ae0d…](https://github.com/xanthous-tech/dgraph-js-native-benchmarks/blob/16d87ae0d1e333c92ffccec6f664c539b14a0519/docker-compose.yml)

</details>
