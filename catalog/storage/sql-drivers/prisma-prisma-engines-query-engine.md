# Prisma query engine (the native Rust engine behind Prisma Client 2-6)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [SQL drivers and ORMs](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🔴 abandoned

> Prisma's native Rust query engine lost to a TypeScript executor with a Wasm-compiled planner: up to 3.4x slower on large results because of cross-language serialization, so Prisma removed it.

| | |
|---|---|
| **Beats** | Prisma's replacement Query Compiler: query planning in Rust compiled to WebAssembly, with execution in TypeScript through JavaScript database drivers (default in Prisma 7) |
| **Claimed result** | Query Compiler vs Rust engine: findMany (25,000 records) 55.0 ms vs 185.0 ms, "qc 3.4x faster"; findMany take 2000 3.1 ms vs 6.6 ms (2.1x); findMany with to-many relational filter, take 100: 333.0 ms vs 330.0 ms ("rust 1.01x faster"). Bundle about 14 MB (7 MB gzipped) for the Rust engine vs about 1.6 MB for the Query Compiler. Prisma 7: "some benchmarks show prisma 7 running slower than other orms and even slower than prisma 6 in some cases" |
| **Workload** | Prisma Client queries (findMany with filters, joins and take, findUnique) returning small to large result sets, run through Prisma's ORM benchmark suite |
| **Metric** | latency (ms per query) and bundle size |
| **Toolchain** | Prisma 6.x (Rust engine) vs Query Compiler preview; Node.js |
| **Measured** | 2025-03 |
| **Last commit** | 2026-09-01 |
| **Platforms** | Shipped as per-platform native binaries or Node-API libraries with Prisma Client up to v6 |
| **Install** | Prisma 6 and earlier (default engine); Prisma 7 uses the Rust-free Query Compiler by default |
| **Links** | [repository](https://github.com/prisma/prisma-engines) · [documentation](https://www.prisma.io/blog/prisma-orm-without-rust-latest-performance-benchmarks) · [benchmark](https://www.prisma.io/blog/rust-to-typescript-update-boosting-prisma-orm-performance) |

## Verdict

Prisma retired its native Rust query engine because shipping results across the Rust-JavaScript boundary was slower than doing the work in TypeScript: in Prisma's benchmarks the TypeScript/Wasm path was faster on 10 of 11 queries, up to 3.4x on a 25,000-row findMany, with small queries about equal. Community microbenchmarks of many tiny queries in a loop went the other way, which Prisma acknowledges as a Prisma 7 regression. A native Rust engine was not a speed win for a Node.js ORM; where it was faster is narrow.

**Why tier C:** Prisma's own benchmarks with a public benchmark repository, but the blog gives no hardware, database or driver versions; the counter-evidence is community benchmarks Prisma describes rather than quotes.

## Use it when

- Tight loops of tiny queries on Prisma 6, where community benchmarks found the old engine faster than Prisma 7 before Prisma's fixes

## Skip it when

- New projects: Prisma 7 and later default to the Rust-free client and the native engine is retired
- Queries that return large result sets, where the Rust engine was up to 3.4x slower
- Edge runtimes and serverless bundles, where the roughly 14 MB native engine was a deployment burden

## How it is fast

The engine ran as a separate native library or binary that received a query, generated SQL, talked to the database through its own Rust drivers and serialized results back to JavaScript. That last step dominated on large result sets. The replacement compiles a query plan in WebAssembly and executes it in TypeScript with the application's own driver, so rows never cross a language boundary; the per-query plan compilation is what made tiny repeated queries slower.

## What it costs

- Moving off the native engine added a per-query compilation step in the client, which showed up as a regression on microbenchmarks of tiny queries

## Problems with the evidence

- All head-to-head numbers are Prisma's own, from a 2025 preview, with no hardware or database details on the page
- The replacement still contains Rust (the query planner, compiled to WebAssembly); what lost is the native engine plus serialization, not Rust code as such
- Community benchmarks showing Prisma 7 slower are described by Prisma but not quoted with numbers here

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> findMany (25,000 records) 55.0 ms 185.0 ms QC 3.4x faster findMany, take 2000 3.1 ms 6.6 ms QC 2.1x faster
>
> — [prisma.io/blog/rust-to-typescript-update-boosting-prisma-orm-perfor…](https://www.prisma.io/blog/rust-to-typescript-update-boosting-prisma-orm-performance)

> findMany with to-many relational filter, take 100 333.0 ms 330.0 ms Rust 1.01x faster
>
> — [prisma.io/blog/rust-to-typescript-update-boosting-prisma-orm-perfor…](https://www.prisma.io/blog/rust-to-typescript-update-boosting-prisma-orm-performance)

> Benchmark QC Rust Conclusion
>
> — [prisma.io/blog/rust-to-typescript-update-boosting-prisma-orm-perfor…](https://www.prisma.io/blog/rust-to-typescript-update-boosting-prisma-orm-performance)

> The main driver behind this project is that while Rust is very quick, the cost of serializing data between Rust and TypeScript is very high. This cost negates any benefit gained from having our Query Engine in Rust
>
> — [prisma.io/blog/rust-to-typescript-update-boosting-prisma-orm-perfor…](https://www.prisma.io/blog/rust-to-typescript-update-boosting-prisma-orm-performance)

> the Rust-based Prisma query engine clocks in roughly 14 MB (7 MB gzipped), the new Query Compiler is just about 1.6 MB (600 KB gzipped)
>
> — [prisma.io/blog/rust-to-typescript-update-boosting-prisma-orm-perfor…](https://www.prisma.io/blog/rust-to-typescript-update-boosting-prisma-orm-performance)

> When only small sets of data are returned both implementations perform effectively the same
>
> — [prisma.io/blog/rust-to-typescript-update-boosting-prisma-orm-perfor…](https://www.prisma.io/blog/rust-to-typescript-update-boosting-prisma-orm-performance)

> March 3, 2025
>
> — [prisma.io/blog/rust-to-typescript-update-boosting-prisma-orm-perfor…](https://www.prisma.io/blog/rust-to-typescript-update-boosting-prisma-orm-performance)

> Prisma ORM's core engine has undergone a major shift from the Rust based query engine to a leaner TypeScript/WASM core (the Query Compiler )
>
> — [prisma.io/blog/prisma-orm-without-rust-latest-performance-benchmarks](https://www.prisma.io/blog/prisma-orm-without-rust-latest-performance-benchmarks)

> Some benchmarks show Prisma 7 running slower than other ORMs and even slower than Prisma 6 in some cases
>
> — [prisma.io/blog/prisma-7-performance-benchmarks](https://www.prisma.io/blog/prisma-7-performance-benchmarks)

> In these tiny queries, Prisma performs a small compilation step that is needed before running the SQL
>
> — [prisma.io/blog/prisma-7-performance-benchmarks](https://www.prisma.io/blog/prisma-7-performance-benchmarks)

> This slowdown was often caused by the handoff between Rust and JavaScript
>
> — [prisma.io/blog/prisma-7-performance-benchmarks](https://www.prisma.io/blog/prisma-7-performance-benchmarks)

> _Query compiler_ - compiles Prisma Client queries into executable plans (SQL + orchestration) that the client runs through driver adapters in JavaScript land.
>
> — [github.com/prisma/prisma-engines/blob/d1b3f377ca835d73fd50954a5e221…](https://github.com/prisma/prisma-engines/blob/d1b3f377ca835d73fd50954a5e22128b9ebdd6b8/README.md)

</details>
