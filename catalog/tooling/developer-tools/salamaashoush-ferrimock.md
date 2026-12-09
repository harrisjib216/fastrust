# Ferrimock (Rust HTTP mocking engine with an MSW-compatible API for Node.js and Bun, against MSW)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> An MSW-compatible HTTP mocking engine with a Rust matcher: 1.4x to 1.7x cheaper per mocked fetch than MSW on Node, 1.1x to 1.5x on Bun.

| | |
|---|---|
| **Beats** | MSW 2.13.2 (Mock Service Worker's setupServer in Node.js, the standard JavaScript HTTP mocking library) |
| **Claimed result** | node 22.22.2, msw 2.13.2, one mocked fetch(): static JSON 36.9us against 55.2us (1.49x), path params 38.6us against 53.6us (1.39x), handler with fake data 38.2us against 65.8us (1.72x); bun 1.4.0: 1.17x, 1.13x and 1.47x |
| **Workload** | Cost of one intercepted fetch() through setupServer in-process (no sockets), for a static JSON response, a path-parameter route and a handler generating fake data |
| **Metric** | time per mocked fetch (lower is better) |
| **Hardware** | not stated |
| **Toolchain** | Node.js 22.22.2 and Bun 1.4.0; msw 2.13.2; napi-rs addon |
| **Measured** | 2026-08-13 |
| **Last commit** | 2026-12-03 |
| **Platforms** | Node.js and Bun via a napi-rs addon; standalone server CLI |
| **Install** | bun add ferrimock |
| **Links** | [repository](https://github.com/salamaashoush/ferrimock) · [documentation](https://www.npmjs.com/package/ferrimock) · [benchmark](https://github.com/salamaashoush/ferrimock/blob/d7369edba550b5c7d1bbb166894e5f2eeb3cbbc8/README.md) |

## Verdict

The headline is already modest and matches the tables: one mocked fetch() costs 36.9us against MSW's 55.2us on Node 22.22.2 (1.49x), 1.39x to 1.72x across three scenarios, and only 1.13x to 1.47x on Bun. The README explains how a naive harness could manufacture any result (two interceptors in one process penalise the second by up to 8x) and measures each library in its own process.

**Why tier C:** First-party with the harness committed (benchmarks/fair.mjs) and runtime and MSW versions stated, but no hardware and the per-call times are single figures.

## Use it when

- Your test suites make many mocked HTTP calls with MSW and you want them a little cheaper
- You want declarative YAML/JSON/HAR mocks or a standalone mock server

## Skip it when

- A mocked call's cost is not your bottleneck: the saving is roughly 15-30 microseconds per call
- You need MSW's browser service-worker mode

## How it is fast

Route matching and response building run in a Rust engine behind a napi-rs addon, with handler callbacks invoked through persistent NAPI function references, while the interception layer still patches fetch, XMLHttpRequest and http.ClientRequest in JavaScript; Bun's cheaper interception narrows the gap.

## What it costs

- A native addon per platform

## Problems with the evidence

- No hardware stated
- In-process per-call figures only; the server mode is not comparable with MSW, which has no server
- First-party benchmarks

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> High-performance HTTP mocking engine for Node.js, powered by Rust. Drop-in replacement for MSW, 1.1-1.7x faster on the interception path
>
> — [github.com/salamaashoush/ferrimock/blob/d7369edba550b5c7d1bbb166894…](https://github.com/salamaashoush/ferrimock/blob/d7369edba550b5c7d1bbb166894e5f2eeb3cbbc8/README.md)

> Cost of one mocked `fetch()`, `setupServer` against `setupServer` — the drop-in path, in-process, no sockets on either side. Lower is better.
>
> — [github.com/salamaashoush/ferrimock/blob/d7369edba550b5c7d1bbb166894…](https://github.com/salamaashoush/ferrimock/blob/d7369edba550b5c7d1bbb166894e5f2eeb3cbbc8/README.md)

> **node 22.22.2**, msw 2.13.2:
>
> — [github.com/salamaashoush/ferrimock/blob/d7369edba550b5c7d1bbb166894…](https://github.com/salamaashoush/ferrimock/blob/d7369edba550b5c7d1bbb166894e5f2eeb3cbbc8/README.md)

> | Static JSON | 36.9us | 55.2us | **1.49x** | | Path params | 38.6us | 53.6us | **1.39x** | | Handler + fake data (`fake.*` vs faker.js) | 38.2us | 65.8us | **1.72x** |
>
> — [github.com/salamaashoush/ferrimock/blob/d7369edba550b5c7d1bbb166894…](https://github.com/salamaashoush/ferrimock/blob/d7369edba550b5c7d1bbb166894e5f2eeb3cbbc8/README.md)

> **bun 1.4.0**, msw 2.13.2
>
> — [github.com/salamaashoush/ferrimock/blob/d7369edba550b5c7d1bbb166894…](https://github.com/salamaashoush/ferrimock/blob/d7369edba550b5c7d1bbb166894e5f2eeb3cbbc8/README.md)

> | Static JSON | 24.8us | 29.0us | **1.17x** | | Path params | 26.5us | 30.0us | **1.13x** | | Handler + fake data | 25.9us | 38.0us | **1.47x** |
>
> — [github.com/salamaashoush/ferrimock/blob/d7369edba550b5c7d1bbb166894…](https://github.com/salamaashoush/ferrimock/blob/d7369edba550b5c7d1bbb166894e5f2eeb3cbbc8/README.md)

> Each library is measured in its own process, alternating which runs first — loading two fetch interceptors into one process penalises whichever runs second by up to 8x, which is enough on its own to manufacture any result you like.
>
> — [github.com/salamaashoush/ferrimock/blob/d7369edba550b5c7d1bbb166894…](https://github.com/salamaashoush/ferrimock/blob/d7369edba550b5c7d1bbb166894e5f2eeb3cbbc8/README.md)

> Rust matching engine + NAPI FunctionRef optimization
>
> — [github.com/salamaashoush/ferrimock/blob/d7369edba550b5c7d1bbb166894…](https://github.com/salamaashoush/ferrimock/blob/d7369edba550b5c7d1bbb166894e5f2eeb3cbbc8/README.md)

> license = "MIT OR Apache-2.0"
>
> — [github.com/salamaashoush/ferrimock/blob/d7369edba550b5c7d1bbb166894…](https://github.com/salamaashoush/ferrimock/blob/d7369edba550b5c7d1bbb166894e5f2eeb3cbbc8/Cargo.toml)

</details>
