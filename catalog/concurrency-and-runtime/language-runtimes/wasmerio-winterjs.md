# WinterJS (Service Workers JavaScript server)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Language interpreters and VMs](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (embedding the C++ SpiderMonkey engine)` · `MIT` · 🔴 abandoned

> A Rust HTTP server running WinterCG Service Workers on SpiderMonkey; 150k req/s native vs workerd's 40k on hello-world, but 12.5k as WASIX and now deprecated.

| | |
|---|---|
| **Beats** | Cloudflare workerd v1.20231030.0 (V8) running the same Service Worker script, and a plain Node.js http server; Bun.serve, wrangler 3.15.0 and WinterJS under Wasmer (WASIX) are also in the table |
| **Claimed result** | wrk -t12 -c400 -d10s, Requests/sec: WinterJS native 150175.14; Bun 117418.44; Node 74615.22; workerd 39522.93; WinterJS on Wasmer (WASIX) 12519.78; wrangler 1930.96. README headline: 'up to 100,000 reqs/s in a single laptop'. Native WinterJS about 3.8x workerd and 2.0x Node, the WASIX build about 0.32x workerd (derived from page data) |
| **Workload** | simple.js, a Service Worker fetch handler that responds 'hello' to every request (Node and Bun run equivalent hello-world servers), loaded with wrk -t12 -c400 -d10s against localhost; one run per system. |
| **Metric** | throughput (requests per second) |
| **Hardware** | MacBook Pro M3 Max, 64 GB RAM |
| **OS** | macOS |
| **Toolchain** | cargo run --release on the pinned Rust 1.76 toolchain (rust-toolchain file); SpiderMonkey built from source through mozjs |
| **Measured** | 2024-02-28 |
| **Last commit** | 2026-03-17 |
| **Platforms** | Native builds on Linux and macOS; wasm32-wasix under Wasmer and Wasmer Edge |
| **Install** | wasmer run wasmer/winterjs, or build from source after setting up a SpiderMonkey build |
| **Links** | [repository](https://github.com/wasmerio/winterjs) · [benchmark](https://github.com/wasmerio/winterjs/blob/fece1bb64f9d0fd8e50ea9ff7171491fd55c397e/benchmark/README.md) |

## Verdict

In the repository's February 2024 wrk run on an M3 Max laptop, native WinterJS served 150,175 req/s against workerd's 39,523 and Node's 74,615, about 3.8x and 2x (derived from page data), and beat Bun's 117,418. But it is one 10-second run of a handler that returns 'hello', WinterJS spreads requests over up to 16 JavaScript worker threads by default while the Node baseline is a single process, its own run logged 29 timeouts and a 1.52 s maximum latency, and the WASIX build that Wasmer Edge actually deploys managed 12,520 req/s, below both workerd and Node. The project has since been deprecated in favour of Edge.js.

**Why tier C:** First-party: the scripts, commands and wrk invocation are in the repository and the laptop and workerd/wrangler versions are stated, but each system gets a single 10-second run, Node and Bun versions are not given, and the runtimes are not configured for comparable parallelism.

## Use it when

- Existing deployments of WinterCG-style fetch handlers on Wasmer that have not yet moved to Edge.js

## Skip it when

- New projects: the README marks WinterJS deprecated in favour of Edge.js
- You deploy to Wasmer Edge, which runs the WASIX build that measured 12,520 req/s, slower than workerd and Node in the same table
- Your handlers do real work or need Node APIs; the benchmark only returns a constant string

## How it is fast

The HTTP side is hyper on Tokio, and requests are dispatched to a pool of SpiderMonkey contexts on separate worker threads (16 by default), so a CPU-trivial handler scales across cores where a single Node process or a single workerd isolate uses one. There is no Node compatibility layer in the request path, only the WinterCG Service Worker APIs.

## What it costs

- Builds SpiderMonkey from source, which makes building WinterJS itself slow and involved
- Only the WinterCG/Service Worker API surface, not Node's module system or built-ins

## Problems with the evidence

- Single 10-second wrk runs on a laptop, client and server on the same machine; every run reports 155 connect errors, and WinterJS's own run 29 timeouts and a 1.52 s maximum latency
- WinterJS uses up to 16 JavaScript threads by default, while node-simple.js is one single-threaded Node process; neither Node cluster mode nor multiple workerd processes were tried
- Node and Bun ran different but equivalent scripts because they lack the Service Worker API
- The README headline says 'up to 100,000 reqs/s' while the benchmark table shows 150,175
- Measured in February 2024 against workerd from October 2023; none of the runtimes have been re-measured since

## Evidence

<details>
<summary>21 quotes from the sources, checked 2026-12-09</summary>

> This benchmarks are done in a MacBook Pro M3 Max laptop with 64 GB of RAM, on Feb 28th, 2024.
>
> — [github.com/wasmerio/winterjs/blob/fece1bb64f9d0fd8e50ea9ff7171491fd…](https://github.com/wasmerio/winterjs/blob/fece1bb64f9d0fd8e50ea9ff7171491fd55c397e/benchmark/README.md)

> $ wrk -t12 -c400 -d10s http://127.0.0.1:8080
>
> — [github.com/wasmerio/winterjs/blob/fece1bb64f9d0fd8e50ea9ff7171491fd…](https://github.com/wasmerio/winterjs/blob/fece1bb64f9d0fd8e50ea9ff7171491fd55c397e/benchmark/README.md)

> Using latest release binary: https://github.com/cloudflare/workerd/releases/tag/v1.20231030.0
>
> — [github.com/wasmerio/winterjs/blob/fece1bb64f9d0fd8e50ea9ff7171491fd…](https://github.com/wasmerio/winterjs/blob/fece1bb64f9d0fd8e50ea9ff7171491fd55c397e/benchmark/README.md)

> Socket errors: connect 155, read 110, write 0, timeout 0 Requests/sec:  39522.93
>
> — [github.com/wasmerio/winterjs/blob/fece1bb64f9d0fd8e50ea9ff7171491fd…](https://github.com/wasmerio/winterjs/blob/fece1bb64f9d0fd8e50ea9ff7171491fd55c397e/benchmark/README.md)

> $ cargo run --release -- ./simple.js
>
> — [github.com/wasmerio/winterjs/blob/fece1bb64f9d0fd8e50ea9ff7171491fd…](https://github.com/wasmerio/winterjs/blob/fece1bb64f9d0fd8e50ea9ff7171491fd55c397e/benchmark/README.md)

> Latency    11.70ms   89.98ms   1.52s    98.29%
>
> — [github.com/wasmerio/winterjs/blob/fece1bb64f9d0fd8e50ea9ff7171491fd…](https://github.com/wasmerio/winterjs/blob/fece1bb64f9d0fd8e50ea9ff7171491fd55c397e/benchmark/README.md)

> Socket errors: connect 155, read 108, write 0, timeout 29 Requests/sec: 150175.14
>
> — [github.com/wasmerio/winterjs/blob/fece1bb64f9d0fd8e50ea9ff7171491fd…](https://github.com/wasmerio/winterjs/blob/fece1bb64f9d0fd8e50ea9ff7171491fd55c397e/benchmark/README.md)

> Socket errors: connect 155, read 57, write 0, timeout 0 Requests/sec: 117418.44
>
> — [github.com/wasmerio/winterjs/blob/fece1bb64f9d0fd8e50ea9ff7171491fd…](https://github.com/wasmerio/winterjs/blob/fece1bb64f9d0fd8e50ea9ff7171491fd55c397e/benchmark/README.md)

> Socket errors: connect 155, read 306, write 0, timeout 0 Requests/sec:  74615.22
>
> — [github.com/wasmerio/winterjs/blob/fece1bb64f9d0fd8e50ea9ff7171491fd…](https://github.com/wasmerio/winterjs/blob/fece1bb64f9d0fd8e50ea9ff7171491fd55c397e/benchmark/README.md)

> $ wasmer run wasmer/winterjs --mapdir=/app:. --net -- /app/simple.js
>
> — [github.com/wasmerio/winterjs/blob/fece1bb64f9d0fd8e50ea9ff7171491fd…](https://github.com/wasmerio/winterjs/blob/fece1bb64f9d0fd8e50ea9ff7171491fd55c397e/benchmark/README.md)

> Socket errors: connect 155, read 271, write 0, timeout 0 Requests/sec:  12519.78
>
> — [github.com/wasmerio/winterjs/blob/fece1bb64f9d0fd8e50ea9ff7171491fd…](https://github.com/wasmerio/winterjs/blob/fece1bb64f9d0fd8e50ea9ff7171491fd55c397e/benchmark/README.md)

> $ npx wrangler@3.15.0 dev ./simple.js
>
> — [github.com/wasmerio/winterjs/blob/fece1bb64f9d0fd8e50ea9ff7171491fd…](https://github.com/wasmerio/winterjs/blob/fece1bb64f9d0fd8e50ea9ff7171491fd55c397e/benchmark/README.md)

> Socket errors: connect 155, read 259, write 1, timeout 0 Requests/sec:   1930.96
>
> — [github.com/wasmerio/winterjs/blob/fece1bb64f9d0fd8e50ea9ff7171491fd…](https://github.com/wasmerio/winterjs/blob/fece1bb64f9d0fd8e50ea9ff7171491fd55c397e/benchmark/README.md)

> > Note: Node does run another equivalent script to `simple.js` (`node-simple.js`), since Node does not support WinterCG natively.
>
> — [github.com/wasmerio/winterjs/blob/fece1bb64f9d0fd8e50ea9ff7171491fd…](https://github.com/wasmerio/winterjs/blob/fece1bb64f9d0fd8e50ea9ff7171491fd55c397e/benchmark/README.md)

> req.respondWith(new Response('hello'));
>
> — [github.com/wasmerio/winterjs/blob/fece1bb64f9d0fd8e50ea9ff7171491fd…](https://github.com/wasmerio/winterjs/blob/fece1bb64f9d0fd8e50ea9ff7171491fd55c397e/benchmark/simple.js)

> const server = http.createServer((req, res) => {
>
> — [github.com/wasmerio/winterjs/blob/fece1bb64f9d0fd8e50ea9ff7171491fd…](https://github.com/wasmerio/winterjs/blob/fece1bb64f9d0fd8e50ea9ff7171491fd55c397e/benchmark/node-simple.js)

> /// Maximum amount of Javascript worker threads to spawn.     #[clap(long, default_value = "16", env = "WINTERJS_MAX_JS_THREADS")]
>
> — [github.com/wasmerio/winterjs/blob/fece1bb64f9d0fd8e50ea9ff7171491fd…](https://github.com/wasmerio/winterjs/blob/fece1bb64f9d0fd8e50ea9ff7171491fd55c397e/src/main.rs)

> This project is now deprecated in favor of the [Edge.js JS runtime](https://edgejs.org/)
>
> — [github.com/wasmerio/winterjs/blob/fece1bb64f9d0fd8e50ea9ff7171491fd…](https://github.com/wasmerio/winterjs/blob/fece1bb64f9d0fd8e50ea9ff7171491fd55c397e/README.md)

> **WinterJS is able to handle up to 100,000 reqs/s in a single laptop** (see Benchmark).
>
> — [github.com/wasmerio/winterjs/blob/fece1bb64f9d0fd8e50ea9ff7171491fd…](https://github.com/wasmerio/winterjs/blob/fece1bb64f9d0fd8e50ea9ff7171491fd55c397e/README.md)

> WinterJS needs to build SpiderMonkey from source as part of its own build process.
>
> — [github.com/wasmerio/winterjs/blob/fece1bb64f9d0fd8e50ea9ff7171491fd…](https://github.com/wasmerio/winterjs/blob/fece1bb64f9d0fd8e50ea9ff7171491fd55c397e/README.md)

> 1.76
>
> — [github.com/wasmerio/winterjs/blob/fece1bb64f9d0fd8e50ea9ff7171491fd…](https://github.com/wasmerio/winterjs/blob/fece1bb64f9d0fd8e50ea9ff7171491fd55c397e/rust-toolchain)

</details>
