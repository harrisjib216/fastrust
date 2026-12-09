# gst-plugin-threadshare (thread-sharing GStreamer elements)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Multimedia pipeline elements (GStreamer)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MPL-2.0` · 🟢 active

> Drop-in thread-sharing replacements for GStreamer sources, queues and proxies (ts-udpsrc and friends); in 2018 ts-udpsrc used about a third of udpsrc's CPU for 1000-2000 UDP streams.

| | |
|---|---|
| **Beats** | GStreamer's stock udpsrc element, which runs one OS streaming thread per source |
| **Claimed result** | Receiving 1000 UDP streams (one packet every 20ms each) into fakesink: 13% CPU with ts-udpsrc (one thread, one context, 20ms wait) vs 44% with udpsrc's 1000 threads; 2000 streams: 29% vs 95%; 3000 streams: 36% with ts-udpsrc, udpsrc not measured. The post summarises CPU usage as down by about 65-75%, allowing 3-4x more streams |
| **Workload** | udpsrc-benchmark example: N UDP sources each receiving one packet every 20ms from a separate sender process, linked straight to fakesink |
| **Metric** | CPU usage (% as shown by top) |
| **Hardware** | Intel Core i7-4790K |
| **Toolchain** | Rust 1.25, GStreamer 1.14, cargo build --release |
| **Measured** | 2018-04 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Platforms GStreamer runs on (Linux, macOS, Windows) |
| **Install** | Built as the gstthreadshare plugin from gst-plugins-rs (generic/threadshare), or cargo add gst-plugin-threadshare |
| **Links** | [repository](https://gitlab.freedesktop.org/gstreamer/gst-plugins-rs) · [documentation](https://docs.rs/gst-plugin-threadshare) · [benchmark](https://coaxion.net/blog/2018/04/improving-gstreamer-performance-on-a-high-number-of-network-streams-by-sharing-threads-between-elements-with-rusts-tokio-crate/) |

## Verdict

The April 2018 benchmark showed ts-udpsrc using 13% CPU for 1000 streams against 44% for udpsrc and 29% against 95% at 2000 streams, about a third of the CPU, but the author calls it a minimal, unrealistic benchmark, the full-pipeline numbers were left to a follow-up post, and the Tokio-based runtime that was measured has since been replaced by a custom smol-based executor that has no published comparison.

**Why tier C:** First-party; benchmark code was public and the CPU, Rust and GStreamer versions are stated, but the result is a CPU percentage read from top for one configuration, on code that has since been rewritten.

## Use it when

- One process receives or sends hundreds to thousands of low-rate live streams (for example RTP audio over UDP) and thread count and context switching dominate CPU use
- You control the whole pipeline and can keep downstream elements from blocking the shared threads

## Skip it when

- A pipeline has a handful of streams: one thread per source costs little there
- Downstream elements may block for long periods, which would stall every element sharing the context
- You need an element that has no ts- counterpart

## How it is fast

Elements in the same named context share a fixed number of threads and poll their sockets from one event loop instead of each source blocking in its own OS thread, and an optional context-wait batches all events that arrive within a few milliseconds, cutting wake-ups and context switches; back-pressure is handled with futures rather than blocking.

## What it costs

- Pipelines must be designed around contexts and non-blocking downstream elements
- context-wait trades added latency (up to the wait time) for fewer wake-ups

## Problems with the evidence

- Measured in April 2018 on the original Tokio-based implementation; the runtime has since been rewritten around a custom smol-based executor and no newer comparison is published
- The author calls the benchmark minimal and not very realistic, and says to take the numbers with caution
- CPU percentages from top for a single run, with no latency or packet-loss figures
- udpsrc was not measured at 3000 streams because starting that many threads took too long

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> The short version is that CPU usage decreased by about 65-75%, i.e. allowing 3-4x more streams with the same CPU usage.
>
> — [coaxion.net/blog/2018/04/improving-gstreamer-performance-on-a-high-…](https://coaxion.net/blog/2018/04/improving-gstreamer-performance-on-a-high-number-of-network-streams-by-sharing-threads-between-elements-with-rusts-tokio-crate/)

> Testing was done on an Intel i7-4790K, with Rust 1.25 and GStreamer 1.14. One packet is sent every 20ms for each stream.
>
> — [coaxion.net/blog/2018/04/improving-gstreamer-performance-on-a-high-…](https://coaxion.net/blog/2018/04/improving-gstreamer-performance-on-a-high-number-of-network-streams-by-sharing-threads-between-elements-with-rusts-tokio-crate/)

> udpsrc 1000 1000 x x 44% ts-udpsrc 1000 -1 1 0 18% ts-udpsrc 1000 -1 1 20 13%
>
> — [coaxion.net/blog/2018/04/improving-gstreamer-performance-on-a-high-…](https://coaxion.net/blog/2018/04/improving-gstreamer-performance-on-a-high-number-of-network-streams-by-sharing-threads-between-elements-with-rusts-tokio-crate/)

> udpsrc 2000 2000 x x 95% ts-udpsrc 2000 -1 1 20 29%
>
> — [coaxion.net/blog/2018/04/improving-gstreamer-performance-on-a-high-…](https://coaxion.net/blog/2018/04/improving-gstreamer-performance-on-a-high-number-of-network-streams-by-sharing-threads-between-elements-with-rusts-tokio-crate/)

> ts-udpsrc 3000 -1 1 20 36%
>
> — [coaxion.net/blog/2018/04/improving-gstreamer-performance-on-a-high-…](https://coaxion.net/blog/2018/04/improving-gstreamer-performance-on-a-high-number-of-network-streams-by-sharing-threads-between-elements-with-rusts-tokio-crate/)

> Results for 3000 streams for the old udpsrc are not included as starting up that many threads needs too long.
>
> — [coaxion.net/blog/2018/04/improving-gstreamer-performance-on-a-high-…](https://coaxion.net/blog/2018/04/improving-gstreamer-performance-on-a-high-number-of-network-streams-by-sharing-threads-between-elements-with-rusts-tokio-crate/)

> As such, this is really the most basic benchmark and not very realistic but nonetheless it shows the same performance improvement as the real application.
>
> — [coaxion.net/blog/2018/04/improving-gstreamer-performance-on-a-high-…](https://coaxion.net/blog/2018/04/improving-gstreamer-performance-on-a-high-number-of-network-streams-by-sharing-threads-between-elements-with-rusts-tokio-crate/)

> Take these numbers with caution
>
> — [coaxion.net/blog/2018/04/improving-gstreamer-performance-on-a-high-…](https://coaxion.net/blog/2018/04/improving-gstreamer-performance-on-a-high-number-of-network-streams-by-sharing-threads-between-elements-with-rusts-tokio-crate/)

> This repository has moved to [freedesktop.org GitLab]
>
> — [github.com/sdroege/gst-plugin-threadshare/blob/2e93a8374f8cd99664e7…](https://github.com/sdroege/gst-plugin-threadshare/blob/2e93a8374f8cd99664e799e8057cd671404643fa/README.md)

> Current implementation uses a custom executor mostly based on the [`smol`] ecosystem.
>
> — [gitlab.freedesktop.org/gstreamer/gst-plugins-rs/-/raw/e3179375206f6…](https://gitlab.freedesktop.org/gstreamer/gst-plugins-rs/-/raw/e3179375206f682f2184ec9fa81b0d3f46a9837b/generic/threadshare/src/runtime/mod.rs)

</details>
