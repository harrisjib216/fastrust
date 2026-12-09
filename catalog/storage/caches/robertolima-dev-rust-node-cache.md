# rust-node-cache (off-heap LRU/TTL cache for Node.js in Rust via napi-rs)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [In-memory caches](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> An off-heap Rust cache for Node that is about 3-8x slower per operation than lru-cache but takes 102 MB off the V8 heap and cuts a full GC from 26 ms to 1 ms.

| | |
|---|---|
| **Beats** | lru-cache 11 (the standard in-process JavaScript LRU cache) |
| **Claimed result** | 200,000 entries, Apple M2, Node.js 24: set (5-field object) 1.6 M vs lru-cache 12 M ops/s; get 1.9 M vs 13 M; get (string) 3.9 M vs 13 M. 500,000 objects: V8 heap growth 0 MB vs 102 MB, full GC 1 ms vs 26 ms |
| **Workload** | set/get of 5-field objects and strings with 200,000 entries; memory and GC with 500,000 objects |
| **Metric** | operations per second; heap growth; full GC time |
| **Hardware** | Apple M2 |
| **OS** | macOS |
| **Toolchain** | Node.js 24; napi-rs |
| **Last commit** | 2026-10-21 |
| **Platforms** | Prebuilt napi-rs binaries; Node.js 18+ |
| **Install** | npm install rust-node-cache |
| **Links** | [repository](https://github.com/robertolima-dev/rust-node-cache) · [documentation](https://www.npmjs.com/package/rust-node-cache) · [benchmark](https://github.com/robertolima-dev/rust-node-cache/blob/da309d6f9086a217db4ae257c292aa5059a03f8b/README.md) |

## Verdict

It does not claim to be faster, and its table shows it is not. lru-cache does 12-13M operations per second on objects against rust-node-cache's 1.6-1.9M, about 7x faster, because every call crosses N-API and values go through JSON. What it does deliver is its stated goal. With 500,000 objects cached, V8 heap growth is 0 MB against 102 MB, and a full GC takes 1 ms against 26 ms. This is a GC-pause tool, not a speed tool.

**Why tier C:** First-party figures with hardware (Apple M2) and Node.js 24 stated; rounded numbers, no run counts.

## Use it when

- You cache hundreds of thousands of JSON-able entries and GC pauses or heap limits hurt latency

## Skip it when

- You need raw cache throughput or to store live objects (Dates, class instances): use lru-cache

## How it is fast

It is not faster per call. Entries live in a Rust LruCache behind a mutex, serialized as JSON, so the V8 garbage collector has nothing to trace, which shortens GC pauses for large caches.

## What it costs

- Every get/set pays N-API crossing and JSON (de)serialization

## Problems with the evidence

- Rounded first-party numbers
- Values must be JSON-serializable

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> cache is **slower than a pure-JavaScript cache** that just keeps references to your objects.
>
> — [github.com/robertolima-dev/rust-node-cache/blob/da309d6f9086a217db4…](https://github.com/robertolima-dev/rust-node-cache/blob/da309d6f9086a217db4ae257c292aa5059a03f8b/README.md)

> 200,000 entries, Apple M2, Node.js 24 (operations per second, higher is better):
>
> — [github.com/robertolima-dev/rust-node-cache/blob/da309d6f9086a217db4…](https://github.com/robertolima-dev/rust-node-cache/blob/da309d6f9086a217db4ae257c292aa5059a03f8b/README.md)

> | `set` (5-field object)            | 1.6 M               | 0.4 M               | 12 M         | | `get` (5-field object)            | 1.9 M               | 0.5 M               | 13 M         |
>
> — [github.com/robertolima-dev/rust-node-cache/blob/da309d6f9086a217db4…](https://github.com/robertolima-dev/rust-node-cache/blob/da309d6f9086a217db4ae257c292aa5059a03f8b/README.md)

> | `get` (string)                    | 3.9 M               | 3.0 M               | 13 M         |
>
> — [github.com/robertolima-dev/rust-node-cache/blob/da309d6f9086a217db4…](https://github.com/robertolima-dev/rust-node-cache/blob/da309d6f9086a217db4ae257c292aa5059a03f8b/README.md)

> | V8 heap growth           | 0 MB            | 102 MB    | | Full GC (`global.gc()`)  | 1 ms            | 26 ms     |
>
> — [github.com/robertolima-dev/rust-node-cache/blob/da309d6f9086a217db4…](https://github.com/robertolima-dev/rust-node-cache/blob/da309d6f9086a217db4ae257c292aa5059a03f8b/README.md)

> Memory with 500,000 of those objects stored:
>
> — [github.com/robertolima-dev/rust-node-cache/blob/da309d6f9086a217db4…](https://github.com/robertolima-dev/rust-node-cache/blob/da309d6f9086a217db4ae257c292aa5059a03f8b/README.md)

> "license": "MIT"
>
> — [github.com/robertolima-dev/rust-node-cache/blob/da309d6f9086a217db4…](https://github.com/robertolima-dev/rust-node-cache/blob/da309d6f9086a217db4ae257c292aa5059a03f8b/package.json)

</details>
