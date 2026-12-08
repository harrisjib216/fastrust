# Tailcall (configuration-driven GraphQL runtime in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [GraphQL servers, parsers and federation routers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🔴 abandoned

> A Rust GraphQL runtime whose own benchmark shows it 21x faster than async-graphql, mostly through upstream request deduplication the async-graphql server lacked; the project is gone.

| | |
|---|---|
| **Beats** | A hand-written async-graphql 7.0.3 server on axum with a DataLoader for users, in Tailcall's own benchmark suite |
| **Claimed result** | Requests/sec against async-graphql: { posts { id userId title user { id name email }}} 22,805.00 vs 1,080.88 (21.1x); { posts { title }} 36,300.30 vs 5,296.11 (6.85x); { greet } 46,811.10 vs 25,616.50 (1.83x), where Caliban did 47,657.70. Latency 4.30 vs 91.86 ms on the first query (ratios derived from page data) |
| **Workload** | wrk with 4 threads and 100 connections (10 s, or 30 s for query 2) POSTing one of three GraphQL queries; the servers fetch /posts and /users/{id} from jsonplaceholder.typicode.com through a caching nginx proxy; three runs per server after warm-up, averaged. |
| **Metric** | throughput |
| **Hardware** | A self-hosted GitHub Actions runner group named benchmarking-runner; CPU not stated |
| **Toolchain** | Tailcall 0.136.0 prebuilt binary from npm; async-graphql 7.0.3 with axum 0.8 and mimalloc, cargo build --release with the rustup default toolchain |
| **Measured** | 2025-01 |
| **Platforms** | Prebuilt binaries for Linux, macOS and Windows distributed through npm (@tailcallhq/tailcall) |
| **Install** | npm i @tailcallhq/tailcall (the last release, 1.6.14, was published on 2026-01-22) |
| **Links** | [repository](https://github.com/tailcallhq/tailcall) · [benchmark](https://github.com/tailcallhq/graphql-benchmarks/blob/dbb7ae58d608a127918e0bbdbb2165634417fe7b/README.md) |

## Verdict

The 21x lead over async-graphql on the nested query comes mostly from the setup, not the engine: Tailcall's config sets dedupe: true on both upstream HTTP calls, which coalesces identical in-flight upstream requests across clients, while the async-graphql DataLoader fetches the users of a batch one after another. On the query with no upstream I/O ({ greet }) the gap shrinks to 1.83x, and Caliban edges Tailcall there. The project has also disappeared: its GitHub repository no longer serves and tailcall.run redirects to an unrelated product.

**Why tier C:** First-party (run by Tailcall in its own repository); the code for every server and the wrk settings are public, but the runner hardware is an unnamed self-hosted group and no compiler versions are given.

## Use it when

- Not recommended for new work: the project is no longer maintained or published on GitHub

## Skip it when

- Always for new projects; use async-graphql, or a maintained federation router, instead
- You are comparing GraphQL engines: this benchmark mainly measures upstream request coalescing and the quality of each hand-written server

## How it is fast

Tailcall compiles a declarative schema with @http directives into a resolver plan, and with dedupe: true it coalesces identical upstream HTTP requests that are in flight at the same time, so concurrent clients asking for the same /posts or /users/{id} share one upstream call. In this benchmark every client sends the same query, so that coalescing removes most upstream work.

## What it costs

- Configuration-driven: resolvers are directives over HTTP, gRPC or GraphQL upstreams rather than Rust code

## Problems with the evidence

- The async-graphql server's DataLoader awaits each user fetch in turn inside a batch, and it has no request coalescing, while Tailcall's config turns on dedupe for both upstream calls
- The README says the servers were evaluated 'ensuring no caching on the GraphQL server side', but in-flight deduplication still saves upstream round trips under 100 concurrent identical requests
- First-party benchmark from January 2025 on an unnamed self-hosted runner
- The tailcallhq/tailcall repository returned 404 on raw.githubusercontent.com when checked, and the company site now redirects to a different product

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-08</summary>

> | 1 | `{ posts { id userId title user { id name email }}}` | || [Tailcall] | `22,805.00` | `4.30` | `214.34x` | || [async-graphql] | `1,080.88` | `91.86` | `10.16x` |
>
> — [github.com/tailcallhq/graphql-benchmarks/blob/dbb7ae58d608a127918e0…](https://github.com/tailcallhq/graphql-benchmarks/blob/dbb7ae58d608a127918e0bbdbb2165634417fe7b/README.md)

> || [Tailcall] | `36,300.30` | `2.69` | `82.05x` |
>
> — [github.com/tailcallhq/graphql-benchmarks/blob/dbb7ae58d608a127918e0…](https://github.com/tailcallhq/graphql-benchmarks/blob/dbb7ae58d608a127918e0bbdbb2165634417fe7b/README.md)

> || [async-graphql] | `5,296.11` | `18.90` | `11.97x` |
>
> — [github.com/tailcallhq/graphql-benchmarks/blob/dbb7ae58d608a127918e0…](https://github.com/tailcallhq/graphql-benchmarks/blob/dbb7ae58d608a127918e0bbdbb2165634417fe7b/README.md)

> | 3 | `{ greet }` | || [Caliban] | `47,657.70` | `2.04` | `30.11x` | || [Tailcall] | `46,811.10` | `2.09` | `29.57x` |
>
> — [github.com/tailcallhq/graphql-benchmarks/blob/dbb7ae58d608a127918e0…](https://github.com/tailcallhq/graphql-benchmarks/blob/dbb7ae58d608a127918e0bbdbb2165634417fe7b/README.md)

> || [async-graphql] | `25,616.50` | `3.92` | `16.18x` |
>
> — [github.com/tailcallhq/graphql-benchmarks/blob/dbb7ae58d608a127918e0…](https://github.com/tailcallhq/graphql-benchmarks/blob/dbb7ae58d608a127918e0bbdbb2165634417fe7b/README.md)

> Our tested GraphQL server. We evaluated various implementations, ensuring no caching on the GraphQL server side.
>
> — [github.com/tailcallhq/graphql-benchmarks/blob/dbb7ae58d608a127918e0…](https://github.com/tailcallhq/graphql-benchmarks/blob/dbb7ae58d608a127918e0bbdbb2165634417fe7b/README.md)

> posts: [Post]     @http(url: "http://jsonplaceholder.typicode.com/posts", dedupe: true)
>
> — [github.com/tailcallhq/graphql-benchmarks/blob/dbb7ae58d608a127918e0…](https://github.com/tailcallhq/graphql-benchmarks/blob/dbb7ae58d608a127918e0bbdbb2165634417fe7b/graphql/tailcall/benchmark.graphql)

> user: User @http(url: "http://jsonplaceholder.typicode.com/users/{{value.userId}}", dedupe: true)
>
> — [github.com/tailcallhq/graphql-benchmarks/blob/dbb7ae58d608a127918e0…](https://github.com/tailcallhq/graphql-benchmarks/blob/dbb7ae58d608a127918e0bbdbb2165634417fe7b/graphql/tailcall/benchmark.graphql)

> for &key in keys {             let user_url = format!("{}/{}", BASE_URL_USERS, key);             let user = self                 .client                 .get(&user_url)                 .send()                 .await?
>
> — [github.com/tailcallhq/graphql-benchmarks/blob/dbb7ae58d608a127918e0…](https://github.com/tailcallhq/graphql-benchmarks/blob/dbb7ae58d608a127918e0bbdbb2165634417fe7b/graphql/async_graphql/src/main.rs)

> async-graphql = { version = "7.0.3", features = ["dataloader"] }
>
> — [github.com/tailcallhq/graphql-benchmarks/blob/dbb7ae58d608a127918e0…](https://github.com/tailcallhq/graphql-benchmarks/blob/dbb7ae58d608a127918e0bbdbb2165634417fe7b/graphql/async_graphql/Cargo.toml)

> "@tailcallhq/tailcall": "0.136.0"
>
> — [github.com/tailcallhq/graphql-benchmarks/blob/dbb7ae58d608a127918e0…](https://github.com/tailcallhq/graphql-benchmarks/blob/dbb7ae58d608a127918e0bbdbb2165634417fe7b/graphql/tailcall/package.json)

> wrk -d 10 -t 4 -c 100 -s "$(pwd)/wrk/wrk${whichBench}.lua" "$graphqlEndpoint"
>
> — [github.com/tailcallhq/graphql-benchmarks/blob/dbb7ae58d608a127918e0…](https://github.com/tailcallhq/graphql-benchmarks/blob/dbb7ae58d608a127918e0bbdbb2165634417fe7b/wrk/bench.sh)

> group: benchmarking-runner
>
> — [github.com/tailcallhq/graphql-benchmarks/blob/dbb7ae58d608a127918e0…](https://github.com/tailcallhq/graphql-benchmarks/blob/dbb7ae58d608a127918e0bbdbb2165634417fe7b/.github/workflows/bench.yml)

</details>
