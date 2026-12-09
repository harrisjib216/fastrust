# oha (HTTP load generator)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [HTTP load testing](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust replacement for hey with a live TUI; independently measured at 1.6x hey's request rate on a tiny page but about 80% of wrk's.

| | |
|---|---|
| **Beats** | hey (rakyll/hey, the Go load generator oha copies its options from), with wrk 4.2.0 as the throughput reference |
| **Claimed result** | Former README (v1.4.7): oha --no-tui 10.8 ms ± 1.8 ms vs hey 14.3 ms ± 4.6 ms per default run, "approximately 1.32 ± 0.48 times faster". Independent (vastar BENCHMARK.md, 500 connections, 10 s, keep-alive): plaintext (13 B) oha 196,454 req/s vs hey 122,936 vs wrk 247,053 vs vegeta 88,529 vs k6 77,302; JSON 1 KB oha 162,663 vs hey 110,256 vs wrk 195,362; JSON 100 KB oha 50,278 vs hey 48,396 vs wrk 59,064; oha at "80 – 85 %" of wrk; ratios oha/hey 1.60x plaintext, 1.48x at 1 KB, 1.04x at 100 KB, and oha/wrk 0.80x plaintext (derived from page data) |
| **Workload** | vastar's static-payload matrix: nginx:alpine in Docker serving a 13-byte plaintext page and 27 B to 100 KB JSON files, each generator run for 10 seconds at 500 concurrent keep-alive connections over loopback (wrk with 8 threads); also a chunked-streaming Go server at 50 KB to 2 MB. oha's own former benchmark: hyperfine timing 'oha --no-tui' and 'hey' with default settings (200 requests, 50 connections) against a Node.js hello-world server. |
| **Metric** | throughput (requests per second from one generator) |
| **Hardware** | 16 cores, 31 GB RAM (CPU model not stated) for the vastar runs; not stated for oha's README run |
| **OS** | Linux 6.8.0 |
| **Toolchain** | oha 1.14.0 built from its development branch, hey latest upstream, wrk 4.2.0, wrk2 4.0.0, vegeta 12.12.0, k6 0.57.0 |
| **Measured** | 2026-04-19 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Linux, macOS and Windows |
| **Install** | cargo install oha, brew install oha, winget install hatoo.oha, or a distribution package |
| **Links** | [repository](https://github.com/hatoo/oha) · [documentation](https://docs.rs/crate/oha/latest) · [benchmark](https://github.com/Vastar-AI/vastar/blob/8315bb857f3faeabc401f197096ff1b8e5d98a90/BENCHMARK.md) |

## Verdict

oha does generate more load than hey, k6 and vegeta, but not more than wrk. Its own claim, '1.32 ± 0.48 times faster' than hey in the 1.4 to 1.5 READMEs, timed whole runs of the default 200 requests (10.8 ms vs 14.3 ms), which mostly measures start-up, and was removed by 1.6.0. An independent April 2026 loopback benchmark by the vastar authors had oha 1.14 at 196,454 req/s on a plaintext page against hey's 122,936 (1.60x), shrinking to 1.04x on 100 KB bodies, while wrk reached 247,053, so oha ran at 80 to 85% of wrk.

**Why tier B:** Independent of oha's authors (the vastar team, who make a competing tool and rank it behind both wrk and oha), with versions, commands and the target servers published; the CPU model is not stated, everything ran over loopback with nginx in Docker, and each figure is a representative value from 2 to 3 runs.

## Use it when

- You use hey or ab for quick checks and want more load from the same machine, a live view, HTTP/2 or HTTP/3, and JSON or CSV output
- You need rate-limited runs with latency correction for coordinated omission (-q with --latency-correction)

## Skip it when

- You need the most requests per second one machine can produce: wrk was 1.2 to 1.25x faster in the same runs
- You need scripted multi-step scenarios; oha sends one request pattern

## How it is fast

oha drives hyper 1.x connections directly from Tokio's multi-threaded runtime, with rustls by default, and with --no-tui (and no rate limit) it switches to a path that skips gathering data for the live display. hey runs a goroutine per worker over Go's net/http, which costs more CPU per request on small responses; wrk's C event loop and HTTP parser cost less still. With large bodies all three spend most of their time moving bytes and the gap to hey closes.

## What it costs

- The live TUI costs throughput; use --no-tui for maximum load
- Default options follow hey (200 requests, 50 connections, keep-alive), which the author says are not realistic for stress tests

## Problems with the evidence

- The only independent numbers come from the makers of vastar, a competing generator; they ranked oha above their own tool, which argues against bias, but it is one machine, loopback only, with nginx in Docker
- oha 1.14.0 was built from its development branch; vastar says a crates.io binary would be about 10% slower on its streaming workloads
- vastar describes oha as using reqwest; its Cargo.toml uses hyper directly
- oha's own 1.32x figure was a hyperfine timing of 200-request runs lasting about 10 to 15 ms, dominated by process start-up and connection setup; it was dropped from the README by 1.6.0
- Results depend heavily on connection count and thread settings; the comparison held concurrency at 500 for every tool

## Evidence

<details>
<summary>17 quotes from the sources, checked 2026-12-08</summary>

> In this benchmark, `oha --no-tui http://localhost:3000` was found to be faster, running approximately 1.32 ± 0.48 times faster than `hey http://localhost:3000`.
>
> — [github.com/hatoo/oha/blob/c1872df190035cfb1ad3903dffaad5e812c0ec4d/…](https://github.com/hatoo/oha/blob/c1872df190035cfb1ad3903dffaad5e812c0ec4d/README.md)

> Benchmark 1: oha --no-tui http://localhost:3000 - Time (mean ± σ): 10.8 ms ± 1.8 ms [User: 5.7 ms, System: 11.7 ms]
>
> — [github.com/hatoo/oha/blob/c1872df190035cfb1ad3903dffaad5e812c0ec4d/…](https://github.com/hatoo/oha/blob/c1872df190035cfb1ad3903dffaad5e812c0ec4d/README.md)

> Benchmark 2: hey http://localhost:3000 - Time (mean ± σ): 14.3 ms ± 4.6 ms [User: 12.2 ms, System: 19.4 ms]
>
> — [github.com/hatoo/oha/blob/c1872df190035cfb1ad3903dffaad5e812c0ec4d/…](https://github.com/hatoo/oha/blob/c1872df190035cfb1ad3903dffaad5e812c0ec4d/README.md)

> Number of requests to run. [default: 200]
>
> — [github.com/hatoo/oha/blob/c1872df190035cfb1ad3903dffaad5e812c0ec4d/…](https://github.com/hatoo/oha/blob/c1872df190035cfb1ad3903dffaad5e812c0ec4d/README.md)

> `oha` uses faster implementation when `--no-tui` option is set and both `-q` and `--burst-delay` are not set because it can avoid overhead to gather data realtime.
>
> — [github.com/hatoo/oha/blob/a72574384d613ca9452aecb2b166e8d147614808/…](https://github.com/hatoo/oha/blob/a72574384d613ca9452aecb2b166e8d147614808/README.md)

> **Date:** 2026-04-19 **Machine:** 16 cores, 31 GB RAM, Linux 6.8.0
>
> — [github.com/Vastar-AI/vastar/blob/8315bb857f3faeabc401f197096ff1b8e5…](https://github.com/Vastar-AI/vastar/blob/8315bb857f3faeabc401f197096ff1b8e5d98a90/BENCHMARK.md)

> Duration 10 s, concurrency 500, keep-alive on.
>
> — [github.com/Vastar-AI/vastar/blob/8315bb857f3faeabc401f197096ff1b8e5…](https://github.com/Vastar-AI/vastar/blob/8315bb857f3faeabc401f197096ff1b8e5d98a90/BENCHMARK.md)

> | Payload          | wrk       | wrk2 (rate-matched) | oha     | vastar  | hey     | vegeta | k6     |
>
> — [github.com/Vastar-AI/vastar/blob/8315bb857f3faeabc401f197096ff1b8e5…](https://github.com/Vastar-AI/vastar/blob/8315bb857f3faeabc401f197096ff1b8e5d98a90/BENCHMARK.md)

> | Plaintext (13 B) | **247,053** | 244,848 | 196,454 | 156,206 | 122,936 | 88,529 | 77,302 |
>
> — [github.com/Vastar-AI/vastar/blob/8315bb857f3faeabc401f197096ff1b8e5…](https://github.com/Vastar-AI/vastar/blob/8315bb857f3faeabc401f197096ff1b8e5d98a90/BENCHMARK.md)

> | JSON 1 KB        | **195,362** | 194,062 | 162,663 | 126,884 | 110,256 | — | — |
>
> — [github.com/Vastar-AI/vastar/blob/8315bb857f3faeabc401f197096ff1b8e5…](https://github.com/Vastar-AI/vastar/blob/8315bb857f3faeabc401f197096ff1b8e5d98a90/BENCHMARK.md)

> | JSON 100 KB      | **59,064**  | 59,825  | 50,278  | 42,216  | 48,396  | — | — |
>
> — [github.com/Vastar-AI/vastar/blob/8315bb857f3faeabc401f197096ff1b8e5…](https://github.com/Vastar-AI/vastar/blob/8315bb857f3faeabc401f197096ff1b8e5d98a90/BENCHMARK.md)

> - `oha` is consistently the second-fastest tool in our runs (80 – 85 %   of `wrk`).
>
> — [github.com/Vastar-AI/vastar/blob/8315bb857f3faeabc401f197096ff1b8e5…](https://github.com/Vastar-AI/vastar/blob/8315bb857f3faeabc401f197096ff1b8e5d98a90/BENCHMARK.md)

> - `oha` 1.14.0 (Rust + `reqwest`/`hyper`), built from the project's   upstream development branch
>
> — [github.com/Vastar-AI/vastar/blob/8315bb857f3faeabc401f197096ff1b8e5…](https://github.com/Vastar-AI/vastar/blob/8315bb857f3faeabc401f197096ff1b8e5d98a90/BENCHMARK.md)

> - `wrk` uses 8 threads (`-t 8`) on the 16-core host.
>
> — [github.com/Vastar-AI/vastar/blob/8315bb857f3faeabc401f197096ff1b8e5…](https://github.com/Vastar-AI/vastar/blob/8315bb857f3faeabc401f197096ff1b8e5d98a90/BENCHMARK.md)

> All tools re-run 2–3 times; representative value reported.
>
> — [github.com/Vastar-AI/vastar/blob/8315bb857f3faeabc401f197096ff1b8e5…](https://github.com/Vastar-AI/vastar/blob/8315bb857f3faeabc401f197096ff1b8e5d98a90/BENCHMARK.md)

> Every comparison bench is local loopback.
>
> — [github.com/Vastar-AI/vastar/blob/8315bb857f3faeabc401f197096ff1b8e5…](https://github.com/Vastar-AI/vastar/blob/8315bb857f3faeabc401f197096ff1b8e5d98a90/BENCHMARK.md)

> A crates.io–frozen binary would under-represent `oha`'s current performance by roughly 10 % on these workloads.
>
> — [github.com/Vastar-AI/vastar/blob/8315bb857f3faeabc401f197096ff1b8e5…](https://github.com/Vastar-AI/vastar/blob/8315bb857f3faeabc401f197096ff1b8e5d98a90/BENCHMARK.md)

</details>
