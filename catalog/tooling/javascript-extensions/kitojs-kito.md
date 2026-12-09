# Kito (TypeScript web framework on a Rust hyper core)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered npm packages (napi-rs and WebAssembly)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (hyper, napi-rs) with a TypeScript API` · `MIT` · 🟢 active

> A TypeScript web framework on a Rust hyper server whose 28x-over-Express hello-world benchmark is served from a precomputed Rust response without running the JavaScript handler.

| | |
|---|---|
| **Beats** | Express, the default Node.js web framework, and Fastify, Hono, Koa, Restify, TinyHTTP, Hapi and Elysia |
| **Claimed result** | bench/results/comparison-node.json (Node runtime, i5-8600K): kito 282020.9 req/s, fastify 42597.14, hono 37869.16, express 9914.66 ('-96.48%'); comparison-bun.json: kito 283106.67, elysia 149351.06, express 36992.17. About 28x Express and 6.6x Fastify on Node (derived from page data). |
| **Workload** | wrk with 100 threads and 100 keep-alive connections for 30 s against a single GET / route returning "hello world!" in each framework, client and server on the same machine; the config's pipelining: 10 is not passed to wrk. |
| **Metric** | throughput (requests per second) |
| **Hardware** | Intel Core i5-8600K @ 3.60GHz, 31 GB |
| **OS** | Linux 6.12.48 (Manjaro) |
| **Last commit** | 2026-01-03 |
| **Platforms** | Node.js and Bun on platforms with prebuilt napi binaries |
| **Install** | npm install kitojs |
| **Links** | [repository](https://github.com/kitojs/kito) · [documentation](https://www.npmjs.com/package/kitojs) · [benchmark](https://github.com/kitojs/kito/blob/33b3c40ef365c3af396051b22bc89f0a2e7915c7/bench/results/comparison-node.json) |

## Verdict

The published hello-world run (282,020.9 req/s against Express's 9,914.66 and Fastify's 42,597.14 on Node, about 28x and 6.6x, derived from page data) does not exercise JavaScript request handling: Kito parses each handler's source with acorn, and a handler that only sends a constant, like the benchmark's ctx.res.send("hello world!"), is compiled into a prebuilt Rust response that hyper serves without calling into JavaScript. That is why Node and Bun score the same (282,020.9 and 283,106.67). Real handlers with logic, context access or middleware take the normal JS-callback path, which was not measured.

**Why tier C:** First-party; the harness, cases and result JSON with the machine (i5-8600K, Linux) are in the repository, but it is a single hello-world route with no versions of the competing frameworks and no rustc version.

## Use it when

- You serve many constant or template-only routes and want them answered entirely in Rust
- You are prepared to measure your own handlers on an alpha framework

## Skip it when

- You expect the published 28x to carry over to handlers with real logic: those call back into JavaScript and were not benchmarked
- You need a mature middleware ecosystem (Express, Fastify)

## How it is fast

HTTP parsing, routing and response writing run in hyper inside a napi addon. In addition, at route registration Kito parses each handler's source with acorn; handlers that only send a constant (or a simple parameter template) and have no middleware become a precomputed response in Rust, so those requests never cross into JavaScript.

## What it costs

- Native addon and an alpha API
- Handler source analysis means behaviour depends on how a handler is written

## Problems with the evidence

- The benchmarked handler is eligible for the static-response fast path, so the JS callback path is unmeasured
- Single hello-world route; wrk client on the same 6-core machine with 100 threads
- The config lists pipelining: 10, but the wrk command does not use it
- No framework versions or date recorded with the results

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-09</summary>

> "cpu": "Intel(R) Core(TM) i5-8600K CPU @ 3.60GHz",     "memory": "31 GB",     "platform": "linux 6.12.48-1-MANJARO"
>
> — [github.com/kitojs/kito/blob/33b3c40ef365c3af396051b22bc89f0a2e7915c…](https://github.com/kitojs/kito/blob/33b3c40ef365c3af396051b22bc89f0a2e7915c7/bench/results/comparison-node.json)

> "framework": "kito",       "requests": 282020.9,
>
> — [github.com/kitojs/kito/blob/33b3c40ef365c3af396051b22bc89f0a2e7915c…](https://github.com/kitojs/kito/blob/33b3c40ef365c3af396051b22bc89f0a2e7915c7/bench/results/comparison-node.json)

> "framework": "fastify",       "requests": 42597.14,
>
> — [github.com/kitojs/kito/blob/33b3c40ef365c3af396051b22bc89f0a2e7915c…](https://github.com/kitojs/kito/blob/33b3c40ef365c3af396051b22bc89f0a2e7915c7/bench/results/comparison-node.json)

> "framework": "hono",       "requests": 37869.16,
>
> — [github.com/kitojs/kito/blob/33b3c40ef365c3af396051b22bc89f0a2e7915c…](https://github.com/kitojs/kito/blob/33b3c40ef365c3af396051b22bc89f0a2e7915c7/bench/results/comparison-node.json)

> "framework": "express",       "requests": 9914.66,       "latency": 12.59,       "throughput": 2369781.76,       "difference": "-96.48%"
>
> — [github.com/kitojs/kito/blob/33b3c40ef365c3af396051b22bc89f0a2e7915c…](https://github.com/kitojs/kito/blob/33b3c40ef365c3af396051b22bc89f0a2e7915c7/bench/results/comparison-node.json)

> "framework": "kito",       "requests": 283106.67,
>
> — [github.com/kitojs/kito/blob/33b3c40ef365c3af396051b22bc89f0a2e7915c…](https://github.com/kitojs/kito/blob/33b3c40ef365c3af396051b22bc89f0a2e7915c7/bench/results/comparison-bun.json)

> "framework": "elysia",       "requests": 149351.06,
>
> — [github.com/kitojs/kito/blob/33b3c40ef365c3af396051b22bc89f0a2e7915c…](https://github.com/kitojs/kito/blob/33b3c40ef365c3af396051b22bc89f0a2e7915c7/bench/results/comparison-bun.json)

> "framework": "express",       "requests": 36992.17,
>
> — [github.com/kitojs/kito/blob/33b3c40ef365c3af396051b22bc89f0a2e7915c…](https://github.com/kitojs/kito/blob/33b3c40ef365c3af396051b22bc89f0a2e7915c7/bench/results/comparison-bun.json)

> app.get("/", (ctx) => {     ctx.res.send("hello world!");   });
>
> — [github.com/kitojs/kito/blob/33b3c40ef365c3af396051b22bc89f0a2e7915c…](https://github.com/kitojs/kito/blob/33b3c40ef365c3af396051b22bc89f0a2e7915c7/bench/cases/basic/kito.ts)

> if (this.middlewares.length === 0 && routeMiddlewares.length === 0) {       staticResponse = analyzeHandler(finalHandler);     }
>
> — [github.com/kitojs/kito/blob/33b3c40ef365c3af396051b22bc89f0a2e7915c…](https://github.com/kitojs/kito/blob/33b3c40ef365c3af396051b22bc89f0a2e7915c7/packages/kitojs/src/server/server.ts)

> export function analyzeHandler(handler: Function): StaticResponseType {   const source = handler.toString();
>
> — [github.com/kitojs/kito/blob/33b3c40ef365c3af396051b22bc89f0a2e7915c…](https://github.com/kitojs/kito/blob/33b3c40ef365c3af396051b22bc89f0a2e7915c7/packages/kitojs/src/server/analyzer.ts)

> ResponseStrategy::FullStatic(response)
>
> — [github.com/kitojs/kito/blob/33b3c40ef365c3af396051b22bc89f0a2e7915c…](https://github.com/kitojs/kito/blob/33b3c40ef365c3af396051b22bc89f0a2e7915c7/packages/core/src/server/routes.rs)

> const cmd = `wrk -t${connections} -c${connections} -d${duration}s -H "Connection: keep-alive" ${url}`;
>
> — [github.com/kitojs/kito/blob/33b3c40ef365c3af396051b22bc89f0a2e7915c…](https://github.com/kitojs/kito/blob/33b3c40ef365c3af396051b22bc89f0a2e7915c7/bench/utils/http.ts)

</details>
