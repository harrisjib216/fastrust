# Encore.ts (TypeScript backend framework on a Rust/Tokio/Hyper runtime)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Web frameworks](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust runtime (Tokio, Hyper) with a TypeScript framework on Node.js` · `MPL-2.0` · 🟢 active

> TypeScript backend framework whose Rust runtime handles HTTP and validation: 9x Express's req/s in its own hello-world benchmark, about 2x Fastify's.

| | |
|---|---|
| **Beats** | Express.js 4.19.2 on Node.js (with Zod for validation), with Fastify 4.27, Bun 1.1.12, Elysia and Hono alongside |
| **Claimed result** | Requests/sec without / with schema validation: Encore 121,005 / 107,018; Bun (+ Zod) 101,611 / 33,772; Elysia 82,617 / 35,124; Hono 71,202 / 33,150; Fastify (+ Ajv) 62,207 / 48,397; Express (+ Zod) 15,707 / 11,878. P99 latency: Encore 2.3 / 3.6 ms, Fastify 4.1 / 5.4 ms, Express 11.9 / 18.2 ms. Headlines: 9x faster than Express.js, 3x faster than ElysiaJS & Hono; launch post: throughput by 7x, latency by 85%. Against Express 7.7x without validation and 9.0x with; against Fastify 1.9x and 2.2x; against Bun 1.2x without validation (derived from page data) |
| **Workload** | oha with 150 concurrent workers for 10 s against a GET /hello endpoint and a POST endpoint whose query, headers and JSON body are schema-validated; best of five runs per framework. |
| **Metric** | throughput (requests/s) and P99 latency |
| **Toolchain** | oha load generator; Encore v1.38.7, Express 4.19.2, Fastify 4.27.0, Bun 1.1.12, Elysia 1.1.16, Hono 4.6.3 |
| **Measured** | 2024 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Linux, macOS and Windows (Node.js); deploys to AWS or GCP |
| **Install** | brew install encoredev/tap/encore (or the install script), then npm install encore.dev |
| **Links** | [repository](https://github.com/encoredev/encore) · [documentation](https://encore.dev/docs/ts) · [benchmark](https://encore.dev/blog/event-loops) |

## Verdict

Encore's benchmark serves a hello-world GET and one validated POST: Encore.ts handled 121,005 and 107,018 req/s against Express's 15,707 and 11,878, so the 9x headline is the with-validation case (7.7x without, derived from page data). Express is the slowest framework in the table; against Fastify the gap is 1.9x to 2.2x, against Bun 1.2x without validation, and the '3x faster than Elysia and Hono' holds only with schema validation (about 1.5x to 1.7x without, derived from page data). The vendor's numbers come from oha on an unstated machine, best of five runs, and say nothing about handlers doing real work, where Encore also moves database and Pub/Sub calls into Rust.

**Why tier C:** First-party vendor benchmark; the load commands and per-framework code are public (ts-benchmarks), but the machine, Node.js version and thread counts are not stated.

## Use it when

- New Node.js/TypeScript APIs where request parsing and validation dominate handler time, and Encore's framework and infrastructure model suit you

## Skip it when

- Existing Express or Fastify apps you can't restructure around Encore's API declarations
- CPU-heavy handlers, where the JavaScript event loop remains the bottleneck

## How it is fast

A multi-threaded Tokio/Hyper event loop accepts connections, parses requests and validates them against schemas Encore extracts from the TypeScript types at build time, then hands only decoded objects to Node.js's single-threaded event loop; database, Pub/Sub and tracing calls also run in Rust.

## What it costs

- Ties the application to Encore's framework, code generation and toolchain
- Validation and I/O behaviour live in a native runtime that is harder to debug from JavaScript

## Problems with the evidence

- Vendor benchmark of trivial endpoints; hardware and Node.js version not stated
- The 9x is against Express, the slowest framework measured, and only with validation
- The table lists framework versions released after the June 2024 post, so numbers were updated without a date

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Encore.ts — 9x faster than Express.js, 3x faster than ElysiaJS & Hono
>
> — [encore.dev/blog/event-loops](https://encore.dev/blog/event-loops)

> For each benchmark we took the best result of five runs. Each run was performed by making as many requests as possible with 150 concurrent workers, over 10s.
>
> — [encore.dev/blog/event-loops](https://encore.dev/blog/event-loops)

> Requests/sec Without validation With schema validation 121,005 107,018 Encore v1.38.7 101,611 33,772 Bun (+ Zod) v1.1.12 / v3.23.8 82,617 35,124 Elysia (+ TypeBox) v1.1.16 / v0.33.12 71,202 33,150 Hono (+ TypeBox) v4.6.3 / v0.33.12 62,207 48,397 Fastify (+ Ajv) v4.27.0 / v8.16.0 15,707 11,878 Express (+ Zod) v4.19.2 / v3.23.8
>
> — [encore.dev/blog/event-loops](https://encore.dev/blog/event-loops)

> Response Latency (P99) Without validation With schema validation 2.3 ms 3.6 ms Encore v1.38.7 3.7 ms 14.9 ms Bun (+ Zod) v1.1.12 (+ v3.23.8) 4.1 ms 5.4 ms Fastify (+ Ajv) v4.27.0 / v8.16.0 11.9 ms 18.2 ms Express (+ Zod) v4.19.2 / v3.23.8
>
> — [encore.dev/blog/event-loops](https://encore.dev/blog/event-loops)

> A high-performance runtime, with a multi-threaded, asynchronous event loop written in Rust (using Tokio and
>
> — [encore.dev/blog/event-loops](https://encore.dev/blog/event-loops)

> Using Rust leads to a massive performance increase over standard Node.js, increasing throughput by 7x and reducing response latency by 85%
>
> — [encore.dev/blog/encore-for-typescript](https://encore.dev/blog/encore-for-typescript)

> PORT=3030 oha -c 150 -z 10s -m GET "http://127.0.0.1:$PORT/hello"
>
> — [github.com/encoredev/ts-benchmarks/blob/f1d7be86d222aed956392bac2ce…](https://github.com/encoredev/ts-benchmarks/blob/f1d7be86d222aed956392bac2ce950800405370e/README.md)

</details>
