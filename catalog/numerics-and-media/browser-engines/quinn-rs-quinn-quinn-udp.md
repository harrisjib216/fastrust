# quinn-udp (Firefox's QUIC UDP I/O)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Browser engine components](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Quinn's UDP I/O crate, which replaced NSPR for Firefox's HTTP/3 traffic in 2025; Mozilla reports CPU-bound throughput rising from under 1 to 4 Gbit/s in extreme cases, with no details.

| | |
|---|---|
| **Beats** | NSPR (Netscape Portable Runtime, C), whose PR_SendTo and PR_RecvFrom wrappers around sendto and recvfrom carried Firefox's HTTP/3 UDP traffic before quinn-udp |
| **Claimed result** | "In extreme cases, on purely CPU bound benchmarks", QUIC throughput in Firefox went from < 1Gbit/s to 4 Gbit/s; no other numbers. About 50% of QUIC connections on Nightly can now use ECN outbound, which NSPR's API could not offer |
| **Workload** | HTTP/3 (QUIC over UDP) transfers in Firefox, CPU-bound; the benchmark itself is not described. |
| **Metric** | throughput (Gbit/s) |
| **Measured** | 2025-09 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux (sendmmsg/recvmmsg, GSO and GRO), Windows (WSASendMsg/WSARecvMsg with optional USO/URO), macOS and other BSDs (sendmsg/recvmsg, plus undocumented sendmsg_x/recvmsg_x behind the off-by-default fast-apple-datapath feature), Android; Rust 1.88+ |
| **Install** | cargo add quinn-udp |
| **Links** | [repository](https://github.com/quinn-rs/quinn) · [documentation](https://docs.rs/quinn-udp) · [benchmark](https://max-inden.de/post/fast-udp-io-in-firefox/) |

## Verdict

The only number Mozilla published is one sentence: CPU-bound HTTP/3 benchmarks jumped from under 1 Gbit/s to 4 Gbit/s "in extreme cases", with no setup, platform or repeat count. That gain also comes partly from batching changes in Firefox's QUIC stack and in-place encryption, not only the switch from NSPR. On Windows and macOS, Firefox still sends and receives one datagram per system call, as NSPR did, so the large win applies mainly on Linux.

**Why tier D:** A single first-party sentence from the Mozilla engineer who led the project. No benchmark, hardware, OS or methodology is given, and Mozilla's bug tracker only says the change improves upload and download speed.

## Use it when

- You run a QUIC or other high-rate UDP stack in Rust and are CPU-bound on per-datagram system calls, particularly on Linux where GSO and GRO are available.
- You need ECN or other ancillary data on UDP sockets portably across Linux, Windows, macOS and Android.

## Skip it when

- You expect batching gains on Windows or macOS: Firefox keeps URO and USO off on Windows because of driver and Windows-on-ARM bugs, and does not ship the undocumented macOS batching calls.
- Your application uses many sockets with few datagrams each; GSO and GRO only coalesce datagrams on the same 4-tuple.

## How it is fast

Instead of one sendto or recvfrom system call per datagram, quinn-udp passes batches of datagrams to the OS: on Linux a single large segmented datagram through GSO and GRO (preferred over sendmmsg/recvmmsg), and USO/URO on Windows where they work. It also reads and writes per-datagram metadata such as ECN bits, which NSPR's API cannot express.

## What it costs

- Segmentation offload exposes OS and driver bugs: Firefox saw page-load failures with URO on Windows on ARM with WSL enabled, more packet loss with USO, and a network-driver crash report.
- Platform-specific code paths (socketcall on 32-bit x86 Android, EINVAL retries for ECN on old Android) that NSPR hid behind one API.

## Problems with the evidence

- The 4 Gbit/s figure is described only as an extreme case on purely CPU-bound benchmarks; the benchmark, machine and OS are not given, and no typical-case or user-facing numbers were published.
- The throughput change bundles quinn-udp with a rewrite of Firefox's QUIC (neqo) datagram pipeline for batching and in-place encryption and decryption, so it is not a measurement of quinn-udp against NSPR alone.
- The Mozilla Hacks URL for the same write-up returns a 404; the post is on the author's site and republished by APNIC.

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-08</summary>

> Performance benchmark results are promising. In extreme cases, on purely CPU bound benchmarks, we’re seeing a jump from < 1Gbit/s to 4 Gbit/s .
>
> — [max-inden.de/post/fast-udp-io-in-firefox/](https://max-inden.de/post/fast-udp-io-in-firefox/)

> Firefox uses NSPR for most of its network I/O. When it comes to UDP I/O, NSPR only offers a limited set of dated APIs, most relevant here PR_SendTo and PR_RecvFrom , wrappers around POSIX’s sendto and recvfrom .
>
> — [max-inden.de/post/fast-udp-io-in-firefox/](https://max-inden.de/post/fast-udp-io-in-firefox/)

> Next we rewrote the UDP datagram processing pipeline in the Mozilla QUIC implementation to send and receive batches of datagrams.
>
> — [max-inden.de/post/fast-udp-io-in-firefox/](https://max-inden.de/post/fast-udp-io-in-firefox/)

> We added this along with various other I/O improvements, e.g. Lars added in-place en-/decryption .
>
> — [max-inden.de/post/fast-udp-io-in-firefox/](https://max-inden.de/post/fast-udp-io-in-firefox/)

> Thereby we are keeping URO on Windows disabled in Firefox for now. After URO we started using WSASendMsg USO , i.e. sending a single large segmented datagram per system call. But this too we rolled back quickly, seeing increased packet loss on Firefox Windows installations .
>
> — [max-inden.de/post/fast-udp-io-in-firefox/](https://max-inden.de/post/fast-udp-io-in-firefox/)

> Unfortunately MacOS does not offer UDP segmentation offloading, neither on the send, nor on the receive side.
>
> — [max-inden.de/post/fast-udp-io-in-firefox/](https://max-inden.de/post/fast-udp-io-in-firefox/)

> we decided to not ship it to users , not knowing how MacOS would behave, in case Apple ever decides to remove it, but with Firefox still calling it.
>
> — [max-inden.de/post/fast-udp-io-in-firefox/](https://max-inden.de/post/fast-udp-io-in-firefox/)

> replacing Firefox’s QUIC UDP I/O stack on Linux has been without issues, now enjoying all the benefits of segmentation offloading.
>
> — [max-inden.de/post/fast-udp-io-in-firefox/](https://max-inden.de/post/fast-udp-io-in-firefox/)

> Firefox Nightly telemetry shows around 50% of all QUIC connections running on ECN outbound capable paths .
>
> — [max-inden.de/post/fast-udp-io-in-firefox/](https://max-inden.de/post/fast-udp-io-in-firefox/)

> GSO (and GRO ) can only segment (and coalesce) datagrams from the same 4-tuple (src IP, src port, dst IP, dst port)
>
> — [max-inden.de/post/fast-udp-io-in-firefox/](https://max-inden.de/post/fast-udp-io-in-firefox/)

> As a result Firefox can now make use of various system specific UDP IO optimizations, improving upload and download speed.
>
> — [bugzilla.mozilla.org/show_bug.cgi?id=1987114](https://bugzilla.mozilla.org/show_bug.cgi?id=1987114)

> This has been rolled out on Desktop as part of Bug 1901292. This Bug enables it on Android as well.
>
> — [bugzilla.mozilla.org/show_bug.cgi?id=1987114](https://bugzilla.mozilla.org/show_bug.cgi?id=1987114)

> rust-version = "1.88.0"
>
> — [github.com/quinn-rs/quinn/blob/63bec6e62522f7f6356cf2a59ae74bb9b5f3…](https://github.com/quinn-rs/quinn/blob/63bec6e62522f7f6356cf2a59ae74bb9b5f346e1/Cargo.toml)

> fast-apple-datapath = []
>
> — [github.com/quinn-rs/quinn/blob/63bec6e62522f7f6356cf2a59ae74bb9b5f3…](https://github.com/quinn-rs/quinn/blob/63bec6e62522f7f6356cf2a59ae74bb9b5f346e1/quinn-udp/Cargo.toml)

</details>
