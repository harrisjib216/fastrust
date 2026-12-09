# TorrentNG (self-hosted BitTorrent manager with its own Rust engine)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Peer-to-peer networking](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `AGPL-3.0-or-later` · 🟢 active

> Self-hosted torrent manager with a native Rust engine; its own seeding test shows it using 2x-3.7x the CPU per GiB of qBittorrent, Transmission and rTorrent.

| | |
|---|---|
| **Beats** | qBittorrent 5.3.0 (libtorrent, C++), Transmission 4.1.3 and rTorrent 0.16.26 (C/C++), Deluge 2.2.0 |
| **Claimed result** | CPU seconds/GiB (whole window / active payload), peak cgroup anonymous MiB: TorrentNG 4.17 / 3.18 / 7.2; qBittorrent 5.3.0 2.04 / 2.33 / 6.4; Transmission 4.1.3 2.09 / 1.42 / 17.5; Deluge 2.2.0 3.22 / 3.22 / 82.8; rTorrent 0.16.26 1.12 / 0.85 / 3.1. |
| **Workload** | Local, hash-verified seeding transfers (15 in total) in three randomized rounds per client |
| **Metric** | CPU seconds per GiB transferred and peak cgroup anonymous memory (medians of 3 rounds) |
| **OS** | Linux |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux server and desktop app; MSRV 1.89 |
| **Install** | Release packages or Docker compose from the repository |
| **Links** | [repository](https://github.com/snapetech-org/torrentng) · [documentation](https://github.com/snapetech-org/torrentng/blob/e2ed2478d333f437a9f9beaaab860f803fca7412/README.md) · [benchmark](https://github.com/snapetech-org/torrentng/blob/e2ed2478d333f437a9f9beaaab860f803fca7412/README.md) |

## Verdict

Being written in Rust did not make its engine cheaper to run: in the project's own hash-verified seeding comparison TorrentNG used 4.17 CPU seconds per GiB over the whole window against 2.04 for qBittorrent, 2.09 for Transmission and 1.12 for rTorrent (about 2x-3.7x more), and 3.18 s/GiB of active-payload CPU against 0.85-2.33 for the C/C++ clients; memory (7.2 MiB anonymous) was near qBittorrent's 6.4 MiB and above rTorrent's 3.1 MiB. The README frames these as screening results on an I/O-pressured host and makes no speed claim; its appeal is the unified WebUI and API.

**Why tier C:** First-party; three randomized rounds with named client versions and hash-verified transfers, but on a host with sustained I/O pressure, with incomplete qBittorrent CPU data and no hardware stated.

## Use it when

- You want one WebUI and API over your existing qBittorrent, Transmission, Deluge or rTorrent, or a self-hosted all-in-one manager

## Skip it when

- CPU efficiency per transferred GiB matters, e.g. on a low-power seedbox: rTorrent, qBittorrent and Transmission used less

## How it is fast

Not a speed project: the engine is a new Rust implementation still being tuned; the C/C++ clients' mature I/O and hashing paths currently use less CPU.

## What it costs

- Pre-1.0: settings and APIs can change
- AGPL-3.0, with a separate commercial license

## Problems with the evidence

- Screening results on a host with sustained I/O pressure, per the README
- qBittorrent active-payload CPU was available in only two rounds
- The rTorrent row is from 0.16.26 while 0.16.28 is bundled

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> The latest comparison against qBittorrent, Transmission, Deluge, and rTorrent used three randomized rounds of local, hash-verified seeding. All 15 transfers passed.
>
> — [github.com/snapetech-org/torrentng/blob/e2ed2478d333f437a9f9beaaab8…](https://github.com/snapetech-org/torrentng/blob/e2ed2478d333f437a9f9beaaab860f803fca7412/README.md)

> | TorrentNG 304a45e (main-equivalent release defaults) | 4.17 | 3.18 | 7.2 | | [qBittorrent 5.3.0](https://www.qbittorrent.org/download) | 2.04 | 2.33* | 6.4 | | [Transmission 4.1.3](https://github.com/transmission/transmission/releases/) | 2.09 | 1.42 | 17.5 | | [Deluge 2.2.0](https://pypi.org/project/deluge/) | 3.22 | 3.22 | 82.8 | | [rTorrent 0.16.26](https://github.com/rakshasa/rtorrent/releas…
>
> — [github.com/snapetech-org/torrentng/blob/e2ed2478d333f437a9f9beaaab8…](https://github.com/snapetech-org/torrentng/blob/e2ed2478d333f437a9f9beaaab860f803fca7412/README.md)

> The host had sustained I/O pressure, so these are screening results, not a broad ranking or parity qualification.
>
> — [github.com/snapetech-org/torrentng/blob/e2ed2478d333f437a9f9beaaab8…](https://github.com/snapetech-org/torrentng/blob/e2ed2478d333f437a9f9beaaab860f803fca7412/README.md)

> TorrentNG is pre-1.0; settings and APIs can change.
>
> — [github.com/snapetech-org/torrentng/blob/e2ed2478d333f437a9f9beaaab8…](https://github.com/snapetech-org/torrentng/blob/e2ed2478d333f437a9f9beaaab860f803fca7412/README.md)

</details>
