# VPNs and tunnels

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md)</sub>

**The default:** Kernel WireGuard (wireguard-go where kernel modules can't be loaded) for VPNs, frp for reverse tunnels.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Gnirehtet relay server (Rust rewrite of the Java reverse-tethering relay)**](genymobile-gnirehtet.md) | Genymobile's reverse-tethering relay rewritten from Java to Rust: same throughput with 4x less CPU time and under 3 MB of memory instead of 86 MB. | C | ✅ Holds up |
| [**Phantun (UDP over fake-TCP obfuscator)**](dndx-phantun.md) | Rust UDP-over-fake-TCP obfuscator that delivered 1.7-3.1x udp2raw's throughput in its author's 2022 AWS test, using more cores to do it. | C | ✅ Holds up |
| [**Rusty Penguin (TCP/UDP tunnel over WebSocket)**](myzhang1029-penguin-rs.md) | Rust rewrite of the chisel WebSocket tunnel that pushed 29.2 Gbit/s over loopback against chisel's 6.07 (15.4 vs 5.00 with TLS) in the author's iperf3 test. | C | ✅ Holds up |
| [**slipstream-rust (QUIC-over-DNS tunnel, Rust rewrite)**](mygod-slipstream-rust.md) | Rust rewrite of the slipstream QUIC-over-DNS tunnel; on loopback it moved 10 MiB upstream 1.6x faster than the C original and 5x faster than dnstt, before being deprecated. | C | ✅ Holds up |
| [**tun-rs (TUN/TAP interfaces)**](tun-rs-tun-rs.md) | Cross-platform TUN/TAP library with Linux GSO/GRO offload; 1.04x to 1.51x faster than a matched Go forwarder; the 2.3x pits its dual-threaded mode against single-threaded Go. | A | 🟡 Holds up in part |
| [**rathole (NAT-traversal reverse tunnel)**](rathole-org-rathole.md) | Rust frp alternative for exposing services behind NAT; its 2021 loopback test beat frp 0.38 4.4x on TCP, a 2025 third-party run 1.8x, both CPU-bound. | B | 🟡 Holds up in part |
| [**BoringTun (Cloudflare's userspace WireGuard)**](cloudflare-boringtun.md) | Cloudflare's Rust userspace WireGuard; it never published speed numbers, and the one independent iperf3 test put it at half of wireguard-go's throughput. | B | ❌ Doesn't hold up |
