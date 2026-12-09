# Packet parsing, capture and eBPF

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md)</sub>

**The default:** pnet_packet for packet headers, libpcap through the pcap crate for capture, libbpf (C or libbpf-rs) for eBPF.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**dpdk-stdlib-udp (DPDK kernel-bypass drop-in for std::net::UdpSocket)**](gspivey-dpdk-stdlib-rust.md) | std::net-compatible UdpSocket over DPDK kernel bypass: about 2x the kernel socket's receive rate at 700K PPS on an AWS c5n with near-zero drops at 350K. | C | ✅ Holds up |
| [**RBFRT (Rust Barefoot Runtime control-plane library for Intel Tofino)**](uni-tue-kn-rbfrt.md) | Rust control-plane library for Intel Tofino P4 switches; 21-52% faster single-entry table inserts than the SDE's Python library, much more with its batch API. | C | ✅ Holds up |
| [**packet_parser (Ethernet-to-application packet parser)**](akmot9-packet-parser.md) | Zero-copy parser from Ethernet up to the application layer; far faster than etherparse's PacketHeaders, but pnet_packet's views still decode layers 2-4 in about half the time. | A | 🟡 Holds up in part |
| [**Sniffnet (PCAP import)**](gyulyvgc-sniffnet.md) | A Rust network-monitoring GUI that imported a 1.6 GB PCAP in about 25 s against Wireshark's 55 s in one run on an old MacBook Air. | C | 🟡 Holds up in part |
| [**syncookied (netmap SYN-cookie responder)**](ltd-beget-syncookied.md) | Kernel-bypass (netmap) box that answers SYN floods with the protected server's own SYN cookies; 12.65 Mpps on 12 cores in 2016, about twice the cited kernel rate, now unmaintained. | D | 🟡 Holds up in part |
| [**Aya (pure-Rust eBPF library)**](aya-rs-aya.md) | Pure-Rust eBPF library with no libbpf or C toolchain; an independent study found it at parity with libbpf at best, not faster. | B | ❌ Doesn't hold up |
