# Reliable UDP transports (RakNet, KCP, ENet)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md)</sub>

**The default:** TCP through Tokio, or QUIC (quinn); the C KCP library for game traffic.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**rust-raknet (RakNet reliable UDP for Tokio, against TCP, C KCP and quic-go)**](b23r0-rust-raknet.md) | RakNet reliable UDP in Rust: far ahead of TCP and quic-go under packet loss and ahead of C KCP on one link, but TCP wins clean many-connection runs. | C | 🟡 Holds up in part |
| [**shoop (scp-like file transfer over UDT)**](mcginty-shoop.md) | scp-style transfer tool that bootstraps over SSH and moves data over UDT; one README run is about 1.7x faster than scp. | D | 🟡 Holds up in part |
