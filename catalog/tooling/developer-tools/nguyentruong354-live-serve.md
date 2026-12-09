# live-serve (live-reload static dev server)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Single-binary Rust replacement for VS Code's Live Server; folder listings 24x faster, 44 ms first response vs 1.4 s and 11 MB vs 229 MB, static files about equal.

| | |
|---|---|
| **Beats** | live-server 2.2.0, the Node.js package behind VS Code's Live Server extension 5.7.10 |
| **Claimed result** | live-serve 0.4.0 vs live-server, median of six rounds: folder listing of 1,200 entries 1.98 ms vs 47.7 ms (~24×), 7 entries 0.55 ms vs 2.9 ms, HTML page with reload script 0.50 ms vs 1.46 ms; 5 MB JavaScript file 7.45 ms vs 14.3 ms ('about the same at best'); first response after start 44 ms vs ~1,360 ms; memory 10.6 MB vs ~229 MB |
| **Workload** | HTTP requests from one keep-alive Node client against a generated static site (folder listings, an HTML page with the reload script injected, a 5 MB JavaScript file, a small stylesheet), 300 requests per path after 20 warm-ups, six alternating rounds |
| **Metric** | median request latency (ms), time to first response, resident memory |
| **Hardware** | Intel Core i9-13900H (20 threads), 32 GB RAM |
| **OS** | Windows 11 Pro |
| **Toolchain** | cargo build --release (rustc version not stated); Node.js 24.21 for live-server and the client |
| **Measured** | 2026-10 |
| **Last commit** | 2026-10-20 |
| **Platforms** | Windows, macOS and Linux; VS Code and Zed tasks |
| **Install** | cargo install live-serve (also Homebrew and Scoop) |
| **Links** | [repository](https://github.com/NguyenTruong354/live-serve) · [documentation](https://docs.rs/live-serve) · [benchmark](https://github.com/NguyenTruong354/live-serve/blob/43d2a314d2287f3a06c45bcc8db0dc8eddbd874b/BENCHMARKS.md) |

## Verdict

The published gaps are on the work around files, and the write-up says so: a 1,200-entry folder listing in 1.98 ms vs 47.7 ms, first response after start 44 ms vs about 1.36 s, 10.6 MB vs about 229 MB of memory, while static files and small stylesheets cost about the same. The method (one keep-alive client, alternating rounds, medians of six) is fair to the Node server.

**Why tier C:** First-party. The benchmark scripts are in the repository and the machine and build are stated, but there is no rustc version and it ran on a partly busy Windows laptop.

## Use it when

- Previewing static sites where you open large folders or restart the server often
- Machines or containers where a Node.js toolchain and 230 MB per server are unwelcome

## Skip it when

- Projects already using a bundler dev server (Vite and similar) with hot module replacement

## How it is fast

A native binary has no Node.js start-up or module loading, renders directory listings and injects the reload script without the middleware chain live-server runs per request, and keeps a small resident footprint; file serving itself is bound by disk and loopback for both.

## What it costs

- Fewer options and plugins than the live-server ecosystem

## Problems with the evidence

- live-server's timings swung widely between rounds (45.6-98.1 ms on the large listing) and the machine had 12-25% background CPU
- Inside VS Code live-server runs in the extension host, so its memory there is harder to separate
- Measured by the author on one Windows laptop

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-08</summary>

> live-serve 0.4.0 compared with [`live-server`](https://www.npmjs.com/package/live-server), the package VS Code's Live Server extension runs (the copy bundled with Live Server 5.7.10, `live-server` 2.2.0).
>
> — [github.com/NguyenTruong354/live-serve/blob/43d2a314d2287f3a06c45bcc…](https://github.com/NguyenTruong354/live-serve/blob/43d2a314d2287f3a06c45bcc8db0dc8eddbd874b/BENCHMARKS.md)

> Median of six rounds, each round taking the median (p50) of 300 requests per path (60 for the 5 MB file) after 20 warm-up requests.
>
> — [github.com/NguyenTruong354/live-serve/blob/43d2a314d2287f3a06c45bcc…](https://github.com/NguyenTruong354/live-serve/blob/43d2a314d2287f3a06c45bcc8db0dc8eddbd874b/BENCHMARKS.md)

> | Folder listing, 1,200 entries | **1.98 ms** (1.87–2.20) | 47.7 ms (45.6–98.1) | ~24× faster | | Folder listing, 7 entries | **0.55 ms** (0.52–0.69) | 2.9 ms (1.4–3.6) | 2.5–5× faster | | HTML page (reload script injected) | **0.50 ms** (0.44–0.64) | 1.46 ms (0.71–1.76) | 1.4–2.9× faster | | 5 MB JavaScript file | 7.45 ms (7.15–7.61) | 14.3 ms (8.8–20.5) | about the same at best |
>
> — [github.com/NguyenTruong354/live-serve/blob/43d2a314d2287f3a06c45bcc…](https://github.com/NguyenTruong354/live-serve/blob/43d2a314d2287f3a06c45bcc8db0dc8eddbd874b/BENCHMARKS.md)

> | First response after start (the 1,200-entry listing) | **44 ms** | ~1,360 ms | | | Memory after the run | **10.6 MB** | ~229 MB | ~22× less |
>
> — [github.com/NguyenTruong354/live-serve/blob/43d2a314d2287f3a06c45bcc…](https://github.com/NguyenTruong354/live-serve/blob/43d2a314d2287f3a06c45bcc8db0dc8eddbd874b/BENCHMARKS.md)

> - Windows 11 Pro on an Intel Core i9-13900H (20 threads) with 32 GB RAM. - Node.js 24.21 runs both the client and live-server. - live-serve is the release build (`cargo build --release`).
>
> — [github.com/NguyenTruong354/live-serve/blob/43d2a314d2287f3a06c45bcc…](https://github.com/NguyenTruong354/live-serve/blob/43d2a314d2287f3a06c45bcc8db0dc8eddbd874b/BENCHMARKS.md)

</details>
