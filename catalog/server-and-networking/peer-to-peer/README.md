# Peer-to-peer networking

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md)</sub>

**The default:** rust-libp2p.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**litep2p (libp2p-compatible networking library, Polkadot's network backend)**](paritytech-litep2p.md) | A libp2p-compatible P2P stack that runs Polkadot's networking on about half the CPU of rust-libp2p and warp-syncs a node about a third faster. | C | ✅ Holds up |
| [**TorrentNG (self-hosted BitTorrent manager with its own Rust engine)**](snapetech-org-torrentng.md) | Self-hosted torrent manager with a native Rust engine; its own seeding test shows it using 2x-3.7x the CPU per GiB of qBittorrent, Transmission and rTorrent. | C | ❌ Doesn't hold up |
