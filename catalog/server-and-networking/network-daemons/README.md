# DNS, time and routing daemons

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md)</sub>

**The default:** BIND or Unbound for DNS; chrony for NTP; BIRD or FRRouting for BGP.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**rDNS (rdns-server, caching DNS resolver and authoritative server)**](zerosandonesllc-rdns.md) | Rust DNS server whose own benchmark puts it level with multi-threaded Unbound on cached queries, not faster, with Unbound ahead on latency. | C | ✅ Holds up |
| [**rsntp (multi-threaded NTP server front end)**](mlichvar-rsntp.md) | Experimental multi-threaded NTP server front end that, in a chart from chrony's own maintainer, keeps answering at higher request rates than chronyd before dropping packets. | D | ✅ Holds up |
| [**RustyBGP (multi-threaded BGP daemon)**](osrg-rustybgp.md) | Multi-threaded Rust BGP daemon that converged full tables from 100 neighbors over 5x faster than BIRD or FRRouting in an independent 2021 test, but lost in that tester's smaller or earlier runs. | B | 🟡 Holds up in part |
