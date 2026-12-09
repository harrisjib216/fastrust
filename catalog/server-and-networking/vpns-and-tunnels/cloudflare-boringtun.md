# BoringTun (Cloudflare's userspace WireGuard)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [VPNs and tunnels](README.md)</sub>

**Tier B** (independent measurement) · ❌ Doesn't hold up · Open source · `Rust` · `BSD-3-Clause` · 🟢 active

> Cloudflare's Rust userspace WireGuard; it never published speed numbers, and the one independent iperf3 test put it at half of wireguard-go's throughput.

| | |
|---|---|
| **Beats** | wireguard-go, the Go userspace WireGuard (and the Linux kernel module where it can be loaded) |
| **Claimed result** | Cloudflare (2019): "benchmarks quickly showed that wireguard-go falls very short of the performance offered by the kernel module", with no figures. Independent iperf3 test, Synology DS923+ to an Intel i5-9600K PC over 10GbE: Direct 9.42 Gbps, Boringtun v0.6.0 1.51 Gbps, Wireguard-go (git 12269c2) 2.92 Gbps. BoringTun reached 0.52x wireguard-go and 16% of the direct link (derived from page data). Tailscale, single-stream iperf3 on its bare-metal desktop pair: its wireguard-go 13.0 Gbits/sec vs in-kernel WireGuard 11.8 Gbits/sec |
| **Workload** | WireGuard tunnel throughput with iperf3 over a 10GbE link between a Synology DS923+ NAS (AMD Ryzen R1600) running the userspace implementation in a container and an Intel i5-9600K PC, compared with the bare link. Tailscale's context figure: single-stream TCP iperf3 with cubic between two i5-12400 hosts on 25Gb/s Mellanox NICs. |
| **Metric** | throughput (Gbps) |
| **Hardware** | Synology DS923+ (AMD Ryzen R1600) with a 10GbE module, and an Intel i5-9600K PC with a 10GbE card. Tailscale: two Intel i5-12400 hosts with Mellanox NICs at 25Gb/s |
| **OS** | Synology DSM, whose Linux 4.4 kernel has no WireGuard module (container runtime). Tailscale: Ubuntu 22.04 |
| **Toolchain** | BoringTun v0.6.0 vs wireguard-go git 12269c2 (2024); Tailscale used wireguard-go with its offload changes, iperf 3.9 |
| **Measured** | 2024-01-03 |
| **Last commit** | 2026-06-15 |
| **Platforms** | Library: Linux, macOS, Windows, iOS and Android; the boringtun-cli tunnel: Linux and macOS |
| **Install** | cargo add boringtun (protocol library), or cargo install boringtun-cli for the userspace tunnel |
| **Links** | [repository](https://github.com/cloudflare/boringtun) · [documentation](https://docs.rs/boringtun) · [benchmark](https://github.com/SoftwareRenderer/docker-wireguard-tiny/blob/be8ec0ff79be2603289959abe9b2178a1e098867/README.md) |

## Verdict

Cloudflare built BoringTun because "wireguard-go falls very short" of the kernel module, and the crate describes itself as designed for speed, but Cloudflare never published a number. The one published head-to-head found had BoringTun 0.6.0 at 1.51 Gbps against wireguard-go's 2.92 Gbps on a Synology NAS over 10GbE, 0.52x (derived from page data). Since then wireguard-go has gained segmentation offloads, and Tailscale measured it ahead of the in-kernel WireGuard on its 25Gb/s test machines.

**Why tier B:** The only measurement is independent of Cloudflare and of wireguard-go, names both versions and both machines, and uses iperf3, but it is a single result from a NAS setup README, with no command line, run count or kernel version. Cloudflare's own statement has no numbers.

## Use it when

- You want a memory-safe WireGuard protocol library to embed in a Rust or mobile app, as Cloudflare's WARP and Mullvad's GotaTun fork do
- Your app is already Rust and you want to avoid a Go runtime and an FFI boundary in the data path (Mullvad's stated reason for moving its Android app off wireguard-go)

## Skip it when

- You can load the kernel module: it is the default on Linux and avoids copying every packet to userspace
- You are picking a userspace tunnel for throughput: the only published comparison had wireguard-go about twice as fast, and wireguard-go now has segmentation and checksum offloads

## How it is fast

BoringTun implements the WireGuard protocol in Rust (ring and RustCrypto ChaCha20-Poly1305, x25519-dalek) as a library with no network stack, plus a CLI that runs it on a TUN device. Cloudflare's case was that Go suits servers but not raw packet processing; it describes no batching or segmentation-offload work, which is where wireguard-go later gained most of its speed.

## What it costs

- Userspace WireGuard copies every packet between the kernel and the process, which costs throughput and CPU against the kernel module
- The library leaves the network and tunnel stack to the embedding app

## Problems with the evidence

- The only BoringTun-vs-wireguard-go number is one iperf3 result in a NAS container setup's README, on a low-power AMD Ryzen R1600; other CPUs may rank them differently
- Cloudflare's 2019 blog compared wireguard-go only with the kernel module and published no figures for BoringTun
- Tailscale's 13.0 vs 11.8 Gbits/sec is Tailscale's own wireguard-go build on its 2023 test pair, not a BoringTun comparison, and it says the lead over the kernel holds "for now" on that hardware
- Mullvad reports fewer crashes after switching its Android app from wireguard-go to GotaTun, a BoringTun fork, but only anecdotal user reports of better speed

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-08</summary>

> However, benchmarks quickly showed that wireguard-go falls very short of the performance offered by the kernel module. This is because while the Go language is very good for writing servers, it is not so good for raw packet processing, which a VPN essentially does.
>
> — [blog.cloudflare.com/boringtun-userspace-wireguard-rust/](https://blog.cloudflare.com/boringtun-userspace-wireguard-rust/)

> "datePublished":"2019-03-27T13:43:27.000Z"
>
> — [blog.cloudflare.com/boringtun-userspace-wireguard-rust/](https://blog.cloudflare.com/boringtun-userspace-wireguard-rust/)

> description = "an implementation of the WireGuard® protocol designed for portability and speed"
>
> — [github.com/cloudflare/boringtun/blob/6dcc889a95ad82400932f785d87442…](https://github.com/cloudflare/boringtun/blob/6dcc889a95ad82400932f785d874421d70308195/boringtun/Cargo.toml)

> Boringtun is currently undergoing a restructuring. You should probably not rely on or link to  the master branch right now.
>
> — [github.com/cloudflare/boringtun/blob/6dcc889a95ad82400932f785d87442…](https://github.com/cloudflare/boringtun/blob/6dcc889a95ad82400932f785d874421d70308195/README.md)

> It implements the underlying WireGuard protocol, without the network or tunnel stacks, those can be implemented in a platform idiomatic way.
>
> — [github.com/cloudflare/boringtun/blob/6dcc889a95ad82400932f785d87442…](https://github.com/cloudflare/boringtun/blob/6dcc889a95ad82400932f785d874421d70308195/README.md)

> Tested using iperf3 with: - Synology DS923+ with 10GbE module - Intel i5-9600K PC with 10GbE network card
>
> — [github.com/SoftwareRenderer/docker-wireguard-tiny/blob/be8ec0ff79be…](https://github.com/SoftwareRenderer/docker-wireguard-tiny/blob/be8ec0ff79be2603289959abe9b2178a1e098867/README.md)

> | Direct | 9.42 | | Boringtun v0.6.0 | 1.51 | | Wireguard-go (git 12269c2) | 2.92 |
>
> — [github.com/SoftwareRenderer/docker-wireguard-tiny/blob/be8ec0ff79be…](https://github.com/SoftwareRenderer/docker-wireguard-tiny/blob/be8ec0ff79be2603289959abe9b2178a1e098867/README.md)

> uses wireguard-go instead of Boringtun, which has better performance on Synology NAS devices with AMD Ryzen R1600 CPUs
>
> — [github.com/SoftwareRenderer/docker-wireguard-tiny/blob/be8ec0ff79be…](https://github.com/SoftwareRenderer/docker-wireguard-tiny/blob/be8ec0ff79be2603289959abe9b2178a1e098867/README.md)

> As of 1/3/2024, Synology's DSM software use an ancient Linux Kernel (version 4.4) which does not include support for Wireguard.
>
> — [github.com/SoftwareRenderer/docker-wireguard-tiny/blob/be8ec0ff79be…](https://github.com/SoftwareRenderer/docker-wireguard-tiny/blob/be8ec0ff79be2603289959abe9b2178a1e098867/README.md)

> wireguard-go pushes past (for now) the in-kernel WireGuard implementation on that hardware
>
> — [tailscale.com/blog/more-throughput](https://tailscale.com/blog/more-throughput)

> 15.2 GBytes 13.0 Gbits/sec
>
> — [tailscale.com/blog/more-throughput](https://tailscale.com/blog/more-throughput)

> 13.7 GBytes 11.8 Gbits/sec
>
> — [tailscale.com/blog/more-throughput](https://tailscale.com/blog/more-throughput)

> Through UDP segmentation offload and checksum optimizations.
>
> — [tailscale.com/blog/more-throughput](https://tailscale.com/blog/more-throughput)

> GotaTun is a fork of the BoringTun project from Cloudflare.
>
> — [mullvad.net/en/blog/announcing-gotatun-the-future-of-wireguard-at-m…](https://mullvad.net/en/blog/announcing-gotatun-the-future-of-wireguard-at-mullvad-vpn)

> In the developer console we have seen that more than 85% of all crashes reported have stemmed from the wireguard-go.
>
> — [mullvad.net/en/blog/announcing-gotatun-the-future-of-wireguard-at-m…](https://mullvad.net/en/blog/announcing-gotatun-the-future-of-wireguard-at-mullvad-vpn)

> The feedback from users' have also been positive, with reports of better speeds and lower battery usage.
>
> — [mullvad.net/en/blog/announcing-gotatun-the-future-of-wireguard-at-m…](https://mullvad.net/en/blog/announcing-gotatun-the-future-of-wireguard-at-mullvad-vpn)

</details>
