# Firenook (Firebase Local Emulator Suite replacement)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (Functions run in Node workers)` · `Apache-2.0` · 🟢 active

> Rust reimplementation of the Firebase emulators on their usual ports: 40x faster Firestore writes, 10x less memory and sub-second restarts with data on one real application, against the Java emulator.

| | |
|---|---|
| **Beats** | The official Firebase Local Emulator Suite (firebase-tools 15.22.0 on Java 26, default settings) |
| **Claimed result** | Two hours of application traffic, median / 99th percentile ms, official vs Firenook: write acknowledged 208.2 / 279.8 vs 5.1 / 50.6 (40× faster); listener update 209 / 258 vs 11 / 60 (19×); filtered query under load 33.1 / 44.1 vs 6.6 / 31.0 (5.0×); Firestore-triggered function 3.80 / 8.02 vs 3.11 / 4.49 (1.2×); Storage cycle 17.8 / 26.8 vs 8.6 / 11.8 (2.0×). Peak emulator memory 22.57 GiB vs 2.11 GiB. Restart with data 30.7–31.7 s vs 0.59–0.60 s; first start importing 56.7 s vs 28.3 s. Storage downloads 2.30 / 5.01 ms vs 2.12 / 4.31 ms for the official emulator. |
| **Workload** | A production web application (API, Functions codebase, cache worker) on a copy of its data, 211,205 Firestore documents and 33,352 Storage objects (6.7 GB), driven for two hours per emulator with writes, listeners, periodic queries, a Firestore trigger and Storage operations (5,280 writes and 60,000 listener updates each); then each emulator alone for starts, stops and 26 query shapes. |
| **Metric** | operation latency (ms, median and p99); peak memory; start/stop time |
| **Hardware** | AMD Ryzen 5 3600 (6 cores, 12 threads), 64 GiB, NVMe |
| **OS** | Ubuntu 24.04 |
| **Toolchain** | Node 24.20.0 (rustc: stable channel, version not stated) |
| **Measured** | 2026-10-22 |
| **Last commit** | 2026-11-24 |
| **Platforms** | Distributed through npm; uses the official emulator ports and firebase.json |
| **Install** | npm install --save-dev firenook, then firenook emulators:start in place of firebase emulators:start |
| **Links** | [repository](https://github.com/firenook-dev/firenook) · [documentation](https://firenook.dev/) · [benchmark](https://github.com/firenook-dev/firenook/blob/abacf10d26b29a96051932ac07da84a26d071f09/docs/benchmarks.md) |

## Verdict

Over two hours of one real application's traffic, Firenook acknowledged writes in a median 5.1 ms against 208.2 ms, delivered listener updates 19x sooner, answered queries 4.5-5x faster and peaked at 2.11 GiB against 22.57 GiB, with both stacks completing the same operations and ending with identical data. Smaller gains elsewhere (1.2x for triggered functions, Storage downloads slightly slower) are reported too. It is a single first-party run on a private application.

**Why tier C:** First-party, with the machine, OS, both versions, the method and raw JSON results published, but the application and data are private, it is one recorded run, and no rustc version is given.

## Use it when

- Your local or CI Firebase emulator runs are slow, memory-hungry or spend minutes exporting and importing data
- You use Firestore, Auth, Storage, Functions, Pub/Sub, Cloud Tasks or Eventarc emulators and want to keep firebase.json, ports and SDK settings

## Skip it when

- You need Realtime Database, Hosting, App Hosting or Data Connect emulation, which Firenook skips with a warning
- You need exact parity with Google's emulator behaviour in every edge case: the project says it isn't yet a universal replacement

## How it is fast

The official Firestore emulator is a Java process that keeps every document in its heap (which kept growing for the whole run) and exports and re-imports data on each stop and start. Firenook's services are native Rust with the data on disk behind a write-ahead log and a read cache, so writes are acknowledged without heap churn and a restart reopens the store instead of importing it.

## What it costs

- A third-party reimplementation that has to track firebase-tools and the SDKs
- Data persists on disk by default, which differs from the official emulator's in-memory model

## Problems with the evidence

- One recorded run on one private application; the data and app can't be rerun by others
- Function execution and Storage gains are small, and Storage downloads were slightly slower
- The official emulator's memory growth and swapping during the run inflate its latency and memory numbers

## Evidence

<details>
<summary>17 quotes from the sources, checked 2026-12-08</summary>

> | Median / 99th percentile, ms | Official | Firenook | Median |
>
> — [github.com/firenook-dev/firenook/blob/abacf10d26b29a96051932ac07da8…](https://github.com/firenook-dev/firenook/blob/abacf10d26b29a96051932ac07da84a26d071f09/docs/benchmarks.md)

> | Write, acknowledged | 208.2 / 279.8 | 5.1 / 50.6 | 40× faster |
>
> — [github.com/firenook-dev/firenook/blob/abacf10d26b29a96051932ac07da8…](https://github.com/firenook-dev/firenook/blob/abacf10d26b29a96051932ac07da84a26d071f09/docs/benchmarks.md)

> | Listener update after a write | 209 / 258 | 11 / 60 | 19× faster |
>
> — [github.com/firenook-dev/firenook/blob/abacf10d26b29a96051932ac07da8…](https://github.com/firenook-dev/firenook/blob/abacf10d26b29a96051932ac07da84a26d071f09/docs/benchmarks.md)

> | Filtered query under load | 33.1 / 44.1 | 6.6 / 31.0 | 5.0× faster |
>
> — [github.com/firenook-dev/firenook/blob/abacf10d26b29a96051932ac07da8…](https://github.com/firenook-dev/firenook/blob/abacf10d26b29a96051932ac07da84a26d071f09/docs/benchmarks.md)

> | Firestore-triggered function | 3.80 / 8.02 | 3.11 / 4.49 | 1.2× faster |
>
> — [github.com/firenook-dev/firenook/blob/abacf10d26b29a96051932ac07da8…](https://github.com/firenook-dev/firenook/blob/abacf10d26b29a96051932ac07da84a26d071f09/docs/benchmarks.md)

> | Storage upload, metadata, download, delete | 17.8 / 26.8 | 8.6 / 11.8 | 2.0× faster |
>
> — [github.com/firenook-dev/firenook/blob/abacf10d26b29a96051932ac07da8…](https://github.com/firenook-dev/firenook/blob/abacf10d26b29a96051932ac07da84a26d071f09/docs/benchmarks.md)

> | Emulator memory, peak (PSS) | 22.57 GiB (Java) | **2.11 GiB** |
>
> — [github.com/firenook-dev/firenook/blob/abacf10d26b29a96051932ac07da8…](https://github.com/firenook-dev/firenook/blob/abacf10d26b29a96051932ac07da84a26d071f09/docs/benchmarks.md)

> | Start again with the data | 30.7–31.7 s | **0.59–0.60 s** |
>
> — [github.com/firenook-dev/firenook/blob/abacf10d26b29a96051932ac07da8…](https://github.com/firenook-dev/firenook/blob/abacf10d26b29a96051932ac07da84a26d071f09/docs/benchmarks.md)

> | First start, importing the data | 56.7 s | 28.3 s |
>
> — [github.com/firenook-dev/firenook/blob/abacf10d26b29a96051932ac07da8…](https://github.com/firenook-dev/firenook/blob/abacf10d26b29a96051932ac07da84a26d071f09/docs/benchmarks.md)

> Within the Storage cycle, downloads were the one step where it was not: 2.30 / 5.01 ms against 2.12 / 4.31 ms.
>
> — [github.com/firenook-dev/firenook/blob/abacf10d26b29a96051932ac07da8…](https://github.com/firenook-dev/firenook/blob/abacf10d26b29a96051932ac07da84a26d071f09/docs/benchmarks.md)

> Firenook 0.2.0 against the official Firebase emulator (firebase-tools 15.22.0 on Java 26 with its default settings), measured on 21–22 October 2026.
>
> — [github.com/firenook-dev/firenook/blob/abacf10d26b29a96051932ac07da8…](https://github.com/firenook-dev/firenook/blob/abacf10d26b29a96051932ac07da84a26d071f09/docs/benchmarks.md)

> an AMD Ryzen 5 3600 (6 cores, 12 threads) with 64 GiB of memory and NVMe storage, Ubuntu 24.04, Node 24.20.0.
>
> — [github.com/firenook-dev/firenook/blob/abacf10d26b29a96051932ac07da8…](https://github.com/firenook-dev/firenook/blob/abacf10d26b29a96051932ac07da84a26d071f09/docs/benchmarks.md)

> 211,205 Firestore documents, 33,352 Storage objects (6.7 GB)
>
> — [github.com/firenook-dev/firenook/blob/abacf10d26b29a96051932ac07da8…](https://github.com/firenook-dev/firenook/blob/abacf10d26b29a96051932ac07da84a26d071f09/docs/benchmarks.md)

> 5,280 writes and 60,000 listener updates per emulator, every one delivered.
>
> — [github.com/firenook-dev/firenook/blob/abacf10d26b29a96051932ac07da8…](https://github.com/firenook-dev/firenook/blob/abacf10d26b29a96051932ac07da84a26d071f09/docs/benchmarks.md)

> The official emulator keeps all data in its Java heap and kept growing for the whole run; Firenook keeps data on disk and caches what it reads.
>
> — [github.com/firenook-dev/firenook/blob/abacf10d26b29a96051932ac07da8…](https://github.com/firenook-dev/firenook/blob/abacf10d26b29a96051932ac07da84a26d071f09/docs/benchmarks.md)

> Firenook is not yet a universal Firebase Emulator Suite replacement.
>
> — [github.com/firenook-dev/firenook/blob/abacf10d26b29a96051932ac07da8…](https://github.com/firenook-dev/firenook/blob/abacf10d26b29a96051932ac07da84a26d071f09/COMPATIBILITY.md)

> Realtime Database, Hosting, App Hosting, Data Connect and universal extensions
>
> — [github.com/firenook-dev/firenook/blob/abacf10d26b29a96051932ac07da8…](https://github.com/firenook-dev/firenook/blob/abacf10d26b29a96051932ac07da84a26d071f09/COMPATIBILITY.md)

</details>
