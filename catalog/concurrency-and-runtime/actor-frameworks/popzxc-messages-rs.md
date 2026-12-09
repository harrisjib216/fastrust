# messages (runtime-agnostic async actors)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Actor frameworks](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Runtime-agnostic async actor library; beats actix only when actix handlers return boxed futures (1.18x), and stock synchronous actix is 1.84x faster on the same ring benchmark.

| | |
|---|---|
| **Beats** | actix, measured with its ring benchmark |
| **Claimed result** | Ring benchmark, 2,000 actors x 2,000 messages: messages 0.940551 s vs actix async handlers 1.108587 s vs actix sync handlers 0.510156 s, so about 1.18x faster than async actix and 1.84x slower than sync actix (derived from page data); README: the sync version is by 80% faster |
| **Workload** | actix's ring example (messages passed around a ring of actors) with 2000 2000 arguments, plus a port to messages |
| **Metric** | Total time and messages per second |
| **Hardware** | 2020 MacBook Pro (M1, 8 GB RAM) |
| **OS** | macOS (implied by the machine) |
| **Toolchain** | cargo run --release (rustc version not stated) |
| **Last commit** | 2023-06-13 |
| **Platforms** | Tokio or async-std runtimes |
| **Install** | cargo add messages |
| **Links** | [repository](https://github.com/popzxc/messages-rs) · [documentation](https://docs.rs/messages) · [benchmark](https://github.com/popzxc/messages-rs/blob/d3f61ca42a2e63e56e447b1e4cb0ea32098e5b2e/BENCHES.md) |

## Verdict

The README says messages performs better than actix for asynchronous message handling. BENCHES.md bears that out only against a version of actix's ring example rewritten so every handler returns a boxed future: 0.940551 s against 1.108587 s for 2,000 x 2,000 messages, about 1.18x. Stock actix with ordinary synchronous handlers finished the same ring in 0.510156 s, about 1.84x faster than messages, which the README acknowledges as 80% faster. So the claim holds only for boxed-future handlers, and the crate has been idle since 2023.

**Why tier C:** First-party runs of actix's own example and the crate's port on a named machine; no rustc or actix version.

## Use it when

- You want actors on Tokio or async-std without adopting the actix runtime
- Handlers are inherently async

## Skip it when

- Handlers are synchronous: actix's sync path was 1.84x faster in the same benchmark
- You need an actively maintained actor framework (ractor, kameo, actix)

## How it is fast

Each actor is a task draining a futures channel, with no actix-style context machinery, so per-message overhead is close to a raw channel send (the operations benchmark puts send at 19.992 us per batch against 19.632 us for a raw channel).

## What it costs

- Fewer features than actix (supervision, registry, sync actors)

## Problems with the evidence

- The win is only against actix with every handler rewritten to return a boxed future
- Single run per configuration on one M1 laptop; no versions given
- Unmaintained since 2023

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> All the results are presented for 2020 MacBook Pro (M1 / 8gb ram).
>
> — [github.com/popzxc/messages-rs/blob/d3f61ca42a2e63e56e447b1e4cb0ea32…](https://github.com/popzxc/messages-rs/blob/d3f61ca42a2e63e56e447b1e4cb0ea32098e5b2e/BENCHES.md)

> ### `actix`, sync version  `cargo run --release --example ring -- 2000 2000` Time taken: 0.510156 seconds (7840738 msg/second)
>
> — [github.com/popzxc/messages-rs/blob/d3f61ca42a2e63e56e447b1e4cb0ea32…](https://github.com/popzxc/messages-rs/blob/d3f61ca42a2e63e56e447b1e4cb0ea32098e5b2e/BENCHES.md)

> ### `actix`, async version  `cargo run --release --example ring -- 2000 2000` Time taken: 1.108587 seconds (3608196 msg/second)
>
> — [github.com/popzxc/messages-rs/blob/d3f61ca42a2e63e56e447b1e4cb0ea32…](https://github.com/popzxc/messages-rs/blob/d3f61ca42a2e63e56e447b1e4cb0ea32098e5b2e/BENCHES.md)

> `cargo run --release --example 04_ring -- 2000 2000` Time taken: 0.940551 seconds (4252826 msg/second)
>
> — [github.com/popzxc/messages-rs/blob/d3f61ca42a2e63e56e447b1e4cb0ea32…](https://github.com/popzxc/messages-rs/blob/d3f61ca42a2e63e56e447b1e4cb0ea32098e5b2e/BENCHES.md)

> type Result = ResponseFuture<()>;
>
> — [github.com/popzxc/messages-rs/blob/d3f61ca42a2e63e56e447b1e4cb0ea32…](https://github.com/popzxc/messages-rs/blob/d3f61ca42a2e63e56e447b1e4cb0ea32098e5b2e/BENCHES.md)

> sync context. For instance, the sync version of the ring benchmark is by 80% faster than this library.
>
> — [github.com/popzxc/messages-rs/blob/d3f61ca42a2e63e56e447b1e4cb0ea32…](https://github.com/popzxc/messages-rs/blob/d3f61ca42a2e63e56e447b1e4cb0ea32098e5b2e/README.md)

> time:   [19.788 us **19.992 us** 20.255 us]
>
> — [github.com/popzxc/messages-rs/blob/d3f61ca42a2e63e56e447b1e4cb0ea32…](https://github.com/popzxc/messages-rs/blob/d3f61ca42a2e63e56e447b1e4cb0ea32098e5b2e/BENCHES.md)

> time:   [19.540 us **19.632 us** 19.738 us]
>
> — [github.com/popzxc/messages-rs/blob/d3f61ca42a2e63e56e447b1e4cb0ea32…](https://github.com/popzxc/messages-rs/blob/d3f61ca42a2e63e56e447b1e4cb0ea32098e5b2e/BENCHES.md)

</details>
