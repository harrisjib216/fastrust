# rsntp (multi-threaded NTP server front end)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [DNS, time and routing daemons](README.md)</sub>

**Tier D** (directional only) · ✅ Holds up · Open source · `Rust` · `GPL-2.0-or-later` · 🟡 stale

> Experimental multi-threaded NTP server front end that, in a chart from chrony's own maintainer, keeps answering at higher request rates than chronyd before dropping packets.

| | |
|---|---|
| **Beats** | chronyd 4.1 serving NTP itself, run as one to four instances sharing the server port because chronyd's server is single-threaded |
| **Claimed result** | Directional, from a chart: rsntp "starts dropping packets at a higher rate than chronyd" at equal thread or instance counts, and "4 threads/instances are needed" by both to saturate a 1 Gb/s link ("about 1100k per second" NTP requests and responses), with rsntp at 3 threads "very close to it" |
| **Workload** | ntpperf sending NTP client requests at increasing rates over a 1 Gb/s link to rsntp with 1-4 IPv4 threads (mirroring a local chronyd) or to 1-4 chronyd instances sharing the server port; response rate plotted against request rate. |
| **Metric** | NTP responses per second (kpps) at a given request rate, and the rate at which packets start to drop |
| **Hardware** | Intel E3-1220 v6 (4 cores), Intel I350 1 Gb/s NIC |
| **OS** | Linux (version not stated) |
| **Toolchain** | chronyd 4.1; ntpperf; Rust version not stated |
| **Measured** | 2021-08 |
| **Last commit** | 2026-09-23 |
| **Platforms** | Linux and other Unix-like systems with a local chronyd or ntpd to mirror |
| **Install** | Build from source with cargo build --release (not on crates.io; the crates.io package named rsntp is an unrelated SNTP client library), then point a local chronyd at 127.0.0.1:11123 |
| **Links** | [repository](https://github.com/mlichvar/rsntp) · [documentation](https://github.com/mlichvar/rsntp/blob/94aa33348707f44bd668b13b9f98d6afce4eb339/README.adoc) · [benchmark](https://github.com/mlichvar/rsntp/blob/94aa33348707f44bd668b13b9f98d6afce4eb339/README.adoc) |

## Verdict

The README says rsntp keeps answering at higher request rates than chronyd before it drops packets, and that its throughput stays steadier as load rises. The ntpperf chart supports this. Read off the chart, one rsntp thread levels off near 600 kpps while one chronyd instance swings between about 200 and 400 kpps. With two, rsntp keeps pace up to about 800 kpps, and chronyd falls back in steps from about 500 kpps. Both need four threads or instances to reach the 1 Gb/s line rate of about 1100k packets per second, with rsntp close at three. The measurement is first-party, but its author also maintains chrony, so the baseline was set up with care. The numbers are chart readings from a single 2021 run.

**Why tier D:** First-party, chart only: the CPU, NIC, chronyd version and the ntpperf tool are stated, but the README gives no response rates in text, no kernel, Rust version or ntpperf command line, and no raw data.

## Use it when

- You run a public or very busy NTP server where request rate, not clock quality, is the limit, and chronyd is dropping packets
- You want one process to use every core instead of running several chronyd instances on the same port

## Skip it when

- Your server answers ordinary request rates: chronyd alone is far below its limit and is the full, maintained daemon
- You need NTS, symmetric-key authentication, interleaved mode or hardware timestamping on the served packets: rsntp's 500-line server has none of these
- You want a standalone NTP daemon: rsntp has no clock discipline of its own and needs chronyd or ntpd behind it

## How it is fast

rsntp only answers client requests. It periodically copies the time state from a real NTP daemon on localhost, then serves timestamps from several threads, each with its own socket, so one server spreads across all cores. chronyd answers from a single thread, so using more cores means running several chronyd instances that share the port.

## What it costs

- Adds a second daemon and a localhost NTP hop between chronyd and clients
- Served time can lag the real daemon's state by up to its update interval

## Problems with the evidence

- The comparison is a chart from August 2021 against chronyd 4.1. No rates are given in text, and the figures in the verdict are read off the image
- On this 4-core machine both servers reached the 1 Gb/s line rate with four threads or instances, so the gain is at the per-core level, not in peak throughput
- First-party, though by the person who also maintains chrony, the baseline
- The project is labelled experimental and has had few changes since 2022

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-08</summary>

> +rsntp+ is an experimental high-performance NTP server written in Rust. It does not implement a full NTP client and relies on another NTP client and server to be running on the system instead.
>
> — [github.com/mlichvar/rsntp/blob/94aa33348707f44bd668b13b9f98d6afce4e…](https://github.com/mlichvar/rsntp/blob/94aa33348707f44bd668b13b9f98d6afce4eb339/README.adoc)

> It periodically updates its state to mirror the real NTP client/server and uses multiple threads to serve the current system time.
>
> — [github.com/mlichvar/rsntp/blob/94aa33348707f44bd668b13b9f98d6afce4e…](https://github.com/mlichvar/rsntp/blob/94aa33348707f44bd668b13b9f98d6afce4eb339/README.adoc)

> The following graphs compare the +rsntp+ performance with +chronyd+ (version 4.1), as measured by https://github.com/mlichvar/ntpperf[+ntpperf+]. The tests ran on a Linux machine with an Intel E3-1220 v6 CPU (4 cores) and a 1Gb/s Intel I350 network card. The maximum rate of NTP requests and responses at the 1Gb/s speed is about 1100k per second.
>
> — [github.com/mlichvar/rsntp/blob/94aa33348707f44bd668b13b9f98d6afce4e…](https://github.com/mlichvar/rsntp/blob/94aa33348707f44bd668b13b9f98d6afce4eb339/README.adoc)

> The graphs show that with +rsntp+ the server starts dropping packets at a higher rate than +chronyd+ and its performance is more stable as the rate of requests is increasing.
>
> — [github.com/mlichvar/rsntp/blob/94aa33348707f44bd668b13b9f98d6afce4e…](https://github.com/mlichvar/rsntp/blob/94aa33348707f44bd668b13b9f98d6afce4eb339/README.adoc)

> +chronyd+ does not use multiple threads as a server. It needs to be started in multiple instances sharing the server port in order to utilize multiple CPU cores. It starts dropping packets at a lower rate and the response rate is jumping up and down as the request rate is changing.
>
> — [github.com/mlichvar/rsntp/blob/94aa33348707f44bd668b13b9f98d6afce4e…](https://github.com/mlichvar/rsntp/blob/94aa33348707f44bd668b13b9f98d6afce4eb339/README.adoc)

> With both implementations 4 threads/instances are needed on this system to fully saturate the 1Gb/s link without any packets dropped, but +rsntp+ with 3 threads is very close to it.
>
> — [github.com/mlichvar/rsntp/blob/94aa33348707f44bd668b13b9f98d6afce4e…](https://github.com/mlichvar/rsntp/blob/94aa33348707f44bd668b13b9f98d6afce4eb339/README.adoc)

> By default, +rsntp+ uses one thread for IPv4 and another for IPv6. In order to get the best performance, it's necessary to increase the number of threads using the +--ipv4-threads+ and +--ipv6-threads+ options to correspond to the number of CPU cores available on the system.
>
> — [github.com/mlichvar/rsntp/blob/94aa33348707f44bd668b13b9f98d6afce4e…](https://github.com/mlichvar/rsntp/blob/94aa33348707f44bd668b13b9f98d6afce4eb339/README.adoc)

</details>
