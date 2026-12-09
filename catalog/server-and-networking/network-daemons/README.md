# DNS, time and routing daemons

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md)</sub>

**The default:** BIND or Unbound for DNS; chrony for NTP; BIRD or FRRouting for BGP.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**rDNS (rdns-server, caching DNS resolver and authoritative server)**](zerosandonesllc-rdns.md) | Rust DNS server whose own benchmark puts it level with multi-threaded Unbound on cached queries, not faster, with Unbound ahead on latency. | C | ✅ Holds up |
| [**Rustyfin (Jellyfin-compatible media server)**](mensonones-rustyfin.md) | Rust media server speaking the Jellyfin API; starts in 0.6 s vs 6.0 s and idles at 11 MiB vs 391 MiB against Jellyfin 12.4 in the same container. | C | ✅ Holds up |
| [**rsntp (multi-threaded NTP server front end)**](mlichvar-rsntp.md) | Experimental multi-threaded NTP server front end that, in a chart from chrony's own maintainer, keeps answering at higher request rates than chronyd before dropping packets. | D | ✅ Holds up |
| [**RustyBGP (multi-threaded BGP daemon)**](osrg-rustybgp.md) | Multi-threaded Rust BGP daemon that converged full tables from 100 neighbors over 5x faster than BIRD or FRRouting in an independent 2021 test, but lost in that tester's smaller or earlier runs. | B | 🟡 Holds up in part |
| [**Numa (recursive DNS resolver)**](razvandimescu-numa.md) | A single-binary DNS resolver with ad blocking, local names, DoH/DoT and recursive DNSSEC; on its author's cold benchmark it beats Unbound's p99 (538 vs 748 ms) but loses the median by about 4%. | C | 🟡 Holds up in part |
