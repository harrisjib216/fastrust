# tokio-splice (splice(2) bidirectional copy)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Proxies, load balancers and web servers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🔴 abandoned

> Linux splice(2)-based replacement for tokio::io::copy_bidirectional that pushed 2.0 GB/s vs 1.2 GB/s through a test proxy, now superseded by tokio-splice2.

| | |
|---|---|
| **Beats** | tokio::io::copy_bidirectional (user-space buffer copies) in the same Tokio TCP proxy |
| **Claimed result** | k6, 10 VUs for 10 s through the proxy: zero_copy_bidirectional 21 GB received at 2.0 GB/s, 208 requests (20.300179/s), avg http_req_duration 487.26ms vs tokio::io::copy_bidirectional 13 GB at 1.2 GB/s, 128 requests (12.272712/s), 803.62ms |
| **Workload** | An HTTP proxy built on each copy function, 10 k6 virtual users downloading a 100 MB file through it for 10 seconds |
| **Metric** | data received per second, requests per second and request duration (k6) |
| **Hardware** | 16 CPUs (model not stated) |
| **OS** | Linux 6.2.13-arch1-1 (Arch Linux) |
| **Measured** | 2023-05-03 |
| **Last commit** | 2025-08-17 |
| **Platforms** | Linux only (splice(2)) |
| **Install** | cargo add tokio-splice (unmaintained; the author recommends tokio-splice2) |
| **Links** | [repository](https://github.com/Hanaasagi/tokio-splice) · [documentation](https://docs.rs/tokio-splice) · [benchmark](https://github.com/Hanaasagi/tokio-splice/blob/69d2341afd94d4a106862277bf53dad12fb7c594/README.md) |

## Verdict

The single k6 run shows the splice-based proxy moving 2.0 GB/s against 1.2 GB/s for copy_bidirectional (20.3 vs 12.3 requests/s), but the author has since marked the crate unmaintained and points to tokio-splice2, and the run gives no upstream server, CPU model or repetition.

**Why tier C:** First-party k6 output with kernel and core count; the proxy example is in the repository but the k6 script and upstream server are not.

## Use it when

- A Linux TCP proxy or tunnel that forwards bytes without inspecting them

## Skip it when

- You start something new: use the maintained tokio-splice2 the README points to
- Traffic must be inspected, TLS-terminated or rewritten in user space
- Non-Linux targets

## How it is fast

Data moves socket to pipe to socket inside the kernel with splice(2), so the proxy never copies payload bytes into a user-space buffer.

## What it costs

- Linux-only and needs a pipe pair per direction

## Problems with the evidence

- One run, no CPU model, and no description of where the 100 MB file was served from
- May 2023 measurement on Linux 6.2 and the Tokio of that time
- The crate is unmaintained by its author's own notice

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> ## IMPORTANT: This repository is no longer maintained. For an alternative, please use https://github.com/hanyu-dev/tokio-splice2.
>
> — [github.com/Hanaasagi/tokio-splice/blob/69d2341afd94d4a106862277bf53…](https://github.com/Hanaasagi/tokio-splice/blob/69d2341afd94d4a106862277bf53dad12fb7c594/README.md)

> 10 VUs, 10 seconds, work as a http proxy to download 100Mb file.
>
> — [github.com/Hanaasagi/tokio-splice/blob/69d2341afd94d4a106862277bf53…](https://github.com/Hanaasagi/tokio-splice/blob/69d2341afd94d4a106862277bf53dad12fb7c594/README.md)

> data_received..................: 13 GB 1.2 GB/s
>
> — [github.com/Hanaasagi/tokio-splice/blob/69d2341afd94d4a106862277bf53…](https://github.com/Hanaasagi/tokio-splice/blob/69d2341afd94d4a106862277bf53dad12fb7c594/README.md)

> http_req_duration..............: avg=803.62ms
>
> — [github.com/Hanaasagi/tokio-splice/blob/69d2341afd94d4a106862277bf53…](https://github.com/Hanaasagi/tokio-splice/blob/69d2341afd94d4a106862277bf53dad12fb7c594/README.md)

> http_reqs......................: 128   12.272712/s
>
> — [github.com/Hanaasagi/tokio-splice/blob/69d2341afd94d4a106862277bf53…](https://github.com/Hanaasagi/tokio-splice/blob/69d2341afd94d4a106862277bf53dad12fb7c594/README.md)

> data_received..................: 21 GB 2.0 GB/s
>
> — [github.com/Hanaasagi/tokio-splice/blob/69d2341afd94d4a106862277bf53…](https://github.com/Hanaasagi/tokio-splice/blob/69d2341afd94d4a106862277bf53dad12fb7c594/README.md)

> http_req_duration..............: avg=487.26ms
>
> — [github.com/Hanaasagi/tokio-splice/blob/69d2341afd94d4a106862277bf53…](https://github.com/Hanaasagi/tokio-splice/blob/69d2341afd94d4a106862277bf53dad12fb7c594/README.md)

> http_reqs......................: 208   20.300179/s
>
> — [github.com/Hanaasagi/tokio-splice/blob/69d2341afd94d4a106862277bf53…](https://github.com/Hanaasagi/tokio-splice/blob/69d2341afd94d4a106862277bf53dad12fb7c594/README.md)

> Linux 6.2.13-arch1-1 (misaka) 05/03/2023 _x86_64_ (16 CPU)
>
> — [github.com/Hanaasagi/tokio-splice/blob/69d2341afd94d4a106862277bf53…](https://github.com/Hanaasagi/tokio-splice/blob/69d2341afd94d4a106862277bf53dad12fb7c594/README.md)

</details>
