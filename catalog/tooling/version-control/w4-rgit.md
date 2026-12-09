# rgit (gitweb/cgit-style repository browser)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Version control](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust (Axum, gitoxide, Askama, RocksDB)` · `WTFPL` · 🟢 active

> Self-hosted cgit-like git web frontend that indexes repository metadata into RocksDB, claimed up to 97% faster page loads on large repositories with no numbers behind it.

| | |
|---|---|
| **Beats** | cgit or gitweb, which read repository metadata from git on each request (implied; the README names no baseline) |
| **Claimed result** | 'up to 97% faster load times for large repositories' (no measurements or named baseline) |
| **Workload** | Browsing commit logs, branches and tags of large repositories through the web UI |
| **Metric** | page load time |
| **Measured** | 2022-07 |
| **Last commit** | 2025-05-25 |
| **Platforms** | Linux (also Docker and NixOS module) |
| **Install** | cargo install --git https://github.com/w4/rgit (or the Docker image) |
| **Links** | [repository](https://github.com/w4/rgit) · [benchmark](https://github.com/w4/rgit/blob/9224aa1a006acb6af6da8cfbee82278612bd05d0/README.md) |

## Verdict

The README's 'up to 97% faster load times for large repositories' comes from serving commit, branch and tag metadata out of a RocksDB index that is rebuilt every 5 minutes by default; no benchmark, repository, baseline or measurement is published, and the speed is bought with pages that can be up to one reindex interval stale.

**Why tier D:** A single first-party percentage with no measurements, setup or comparison target.

## Use it when

- Hosting a read-only web view of large repositories where log pages are slow in cgit or gitweb

## Skip it when

- Pages must reflect pushes immediately: metadata lags by up to the reindex interval (5 minutes by default)
- You need cgit's features (plugins, snapshots, filters) or a hardened, widely deployed frontend

## How it is fast

Precomputes commit, branch and tag metadata into RocksDB on a reindex interval instead of walking history on every request, and reads files, trees and diffs with gitoxide on demand with a small in-memory cache.

## What it costs

- Extra disk for the RocksDB index and periodic reindexing work
- Stale metadata between reindexes

## Problems with the evidence

- No benchmark, repository size or baseline behind the 97% figure
- Claim written in July 2022; cgit and the codebase have changed since

## Evidence

<details>
<summary>2 quotes from the sources, checked 2026-12-09</summary>

> [RocksDB][] is used to store all metadata about a repository, including commits, branches, and tags. Metadata is reindexed, and the reindex interval is configurable (default: every 5 minutes), resulting in up to 97% faster load times for large repositories.
>
> — [github.com/w4/rgit/blob/9224aa1a006acb6af6da8cfbee82278612bd05d0/RE…](https://github.com/w4/rgit/blob/9224aa1a006acb6af6da8cfbee82278612bd05d0/README.md)

> A gitweb/cgit-like interface for the modern age. Written in Rust using Axum, gitoxide, Askama and RocksDB.
>
> — [github.com/w4/rgit/blob/9224aa1a006acb6af6da8cfbee82278612bd05d0/RE…](https://github.com/w4/rgit/blob/9224aa1a006acb6af6da8cfbee82278612bd05d0/README.md)

</details>
