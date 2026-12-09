# Gnirehtet relay server (Rust rewrite of the Java reverse-tethering relay)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [VPNs and tunnels](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (relay server); Java Android client` · `Apache-2.0` · 🔴 abandoned

> Genymobile's reverse-tethering relay rewritten from Java to Rust: same throughput with 4x less CPU time and under 3 MB of memory instead of 86 MB.

| | |
|---|---|
| **Beats** | Gnirehtet's original relay server in Java (Java 8 runtime) |
| **Claimed result** | perf stat over the same download: Java relay 11805,458302 task-clock (msec), Rust relay 2707,479968 task-clock (msec), elapsed 133,975117164 vs 133,766035253 seconds; "the rust version consumes 4× less cpu-time". Memory with one TCP connection: Java "(86mb)" vs Rust "(less than 3mb)" |
| **Workload** | Relaying a 500 MB file download over HTTP from Apache on the laptop to Firefox on an Android device through the reverse-tethering relay, from relay start to stop |
| **Metric** | CPU time and resident memory |
| **Hardware** | The author's laptop (not specified) |
| **OS** | Linux |
| **Toolchain** | Rust release build with lto = true (2017 rustc) vs Java 8 (OpenJDK 1.8) |
| **Measured** | 2017-09 |
| **Last commit** | 2023-07-09 |
| **Platforms** | Linux, Windows and macOS hosts; Android 5.0+ devices |
| **Install** | Download the gnirehtet-rust release zip for your OS (or cargo build --release in relay-rust) |
| **Links** | [repository](https://github.com/Genymobile/gnirehtet) · [benchmark](https://blog.rom1v.com/2017/09/gnirehtet-rewritten-in-rust/) |

## Verdict

On a 500 MB download relayed to an Android device, the Rust relay used 2,707 ms of CPU time against the Java relay's 11,805 ms (the author's "4× less cpu-time") for the same 134-second transfer, and held under 3 MB resident memory against 86 MB. Throughput was the same; the gain is CPU and memory, and the Java figure includes JVM startup and JIT warm-up.

**Why tier C:** The author's own single perf stat run, with commands and output shown and both implementations in the public repository; no hardware details or repeated runs.

## Use it when

- Reverse tethering an Android device over adb, where the README itself recommends the Rust relay

## Skip it when

- You need an actively maintained tool: the project only fixes major blockers now

## How it is fast

The Rust relay is a mio (0.6) event loop over the device's packet stream and the host's TCP/UDP sockets that allocates nothing per packet once a connection is set up, built with LTO; the Java version (Java NIO selector) allocated many small objects per packet and paid JVM startup and GC.

## What it costs

- Per-platform native binaries instead of one JAR

## Problems with the evidence

- One run per implementation on an unspecified laptop, in 2017
- CPU time for the Java run includes JVM startup and warm-up, which inflates the ratio on a two-minute transfer

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-09</summary>

> a 500Mb file is hosted by Apache on my laptop, I start the relay server through perf stat , then I download the file from Firefox on Android
>
> — [blog.rom1v.com/2017/09/gnirehtet-rewritten-in-rust/](https://blog.rom1v.com/2017/09/gnirehtet-rewritten-in-rust/)

> 11805,458302 task-clock:u (msec)
>
> — [blog.rom1v.com/2017/09/gnirehtet-rewritten-in-rust/](https://blog.rom1v.com/2017/09/gnirehtet-rewritten-in-rust/)

> 2707,479968 task-clock:u (msec)
>
> — [blog.rom1v.com/2017/09/gnirehtet-rewritten-in-rust/](https://blog.rom1v.com/2017/09/gnirehtet-rewritten-in-rust/)

> 133,975117164 seconds time elapsed
>
> — [blog.rom1v.com/2017/09/gnirehtet-rewritten-in-rust/](https://blog.rom1v.com/2017/09/gnirehtet-rewritten-in-rust/)

> 133,766035253 seconds time elapsed
>
> — [blog.rom1v.com/2017/09/gnirehtet-rewritten-in-rust/](https://blog.rom1v.com/2017/09/gnirehtet-rewritten-in-rust/)

> the Rust version consumes 4× less CPU-time
>
> — [blog.rom1v.com/2017/09/gnirehtet-rewritten-in-rust/](https://blog.rom1v.com/2017/09/gnirehtet-rewritten-in-rust/)

> As expected, the Java version consumes more memory (86Mb) than the Rust one (less than 3Mb)
>
> — [blog.rom1v.com/2017/09/gnirehtet-rewritten-in-rust/](https://blog.rom1v.com/2017/09/gnirehtet-rewritten-in-rust/)

> once the connection is created, there are no memory allocations at all
>
> — [blog.rom1v.com/2017/09/gnirehtet-rewritten-in-rust/](https://blog.rom1v.com/2017/09/gnirehtet-rewritten-in-rust/)

> Gnirehtet rewritten in Rust 21 Sep 2017
>
> — [blog.rom1v.com/2017/09/gnirehtet-rewritten-in-rust/](https://blog.rom1v.com/2017/09/gnirehtet-rewritten-in-rust/)

> Use the **Rust** implementation. The native binary consumes less CPU and memory, and does not require a _Java_ runtime environment.
>
> — [github.com/Genymobile/gnirehtet/blob/1eb2e58bc91e268dba62561d11e3be…](https://github.com/Genymobile/gnirehtet/blob/1eb2e58bc91e268dba62561d11e3bebd9b100883/README.md)

> _**This project is not actively maintained anymore, only major blockers (like build issues) are fixed. It should still work, though.**_
>
> — [github.com/Genymobile/gnirehtet/blob/1eb2e58bc91e268dba62561d11e3be…](https://github.com/Genymobile/gnirehtet/blob/1eb2e58bc91e268dba62561d11e3bebd9b100883/README.md)

> mio = "0.6"       # for async I/O
>
> — [github.com/Genymobile/gnirehtet/blob/1eb2e58bc91e268dba62561d11e3be…](https://github.com/Genymobile/gnirehtet/blob/1eb2e58bc91e268dba62561d11e3bebd9b100883/relay-rust/Cargo.toml)

> lto = true     # link-time optimization
>
> — [github.com/Genymobile/gnirehtet/blob/1eb2e58bc91e268dba62561d11e3be…](https://github.com/Genymobile/gnirehtet/blob/1eb2e58bc91e268dba62561d11e3bebd9b100883/relay-rust/Cargo.toml)

</details>
