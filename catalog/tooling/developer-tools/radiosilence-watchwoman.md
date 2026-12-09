# watchwoman (file watcher daemon, against Watchman)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Wire-compatible Watchman replacement with bounded memory; its 27x query speedup comes from not doing Watchman's cookie sync, and scans are 2.5-4.2x faster.

| | |
|---|---|
| **Beats** | Facebook/Meta Watchman 2026.03.30.00, the file-watching daemon used by Jest, Metro, Sapling, Buck2 and git fsmonitor |
| **Claimed result** | macOS arm64 vs watchman 2026.03.30.00: cold scan (vite/next/rn) ~26 ms vs ~112 ms (4.2×); query, 10-iteration median, 3.7 ms vs 100.0 ms (27×); 10k-file stress dir scan 48 ms vs 120 ms (2.5×); RSS with 3 roots 9.6 MB vs 26.5 MB, after the stress 16 MB vs 29 MB |
| **Workload** | Watching freshly scaffolded create-vite, create-next-app and create-expo-app projects (node_modules excluded) and a 10,000-file stress directory; queries over the watched roots |
| **Metric** | wall time (median of 10 queries), resident memory |
| **Hardware** | Unnamed Mac (Apple silicon) |
| **OS** | macOS |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux (amd64, arm64; glibc and musl) and macOS on Apple silicon |
| **Install** | cargo install watchwoman |
| **Links** | [repository](https://github.com/radiosilence/watchwoman) · [documentation](https://docs.rs/watchwoman) · [benchmark](https://github.com/radiosilence/watchwoman/blob/d47a97b3bda8b70192a55ecdf0d044ef4618a2a3/README.md) |

## Verdict

The 27x query win (3.7 ms vs 100.0 ms) comes, by the README's own account, from skipping Watchman's cookie synchronisation, and the parity notes say sync_timeout and settle options are accepted but ignored; a Watchman query waits so that changes made just before it are included, so the two are not doing the same work. Cold scans were 2.5x-4.2x faster and memory 1.8x-2.8x smaller, but these are rounded hand measurements on one Mac and the benchmark script is not published.

**Why tier C:** First-party, macOS arm64 only, approximate figures, and the README says the script will be added 'once I split it out of the battle-test hack'.

## Use it when

- Watchman's memory growth or log noise is a problem on long-running developer machines
- Jujutsu (jj) repositories, where it indexes events without a full crawl

## Skip it when

- Tools rely on Watchman's synchronised queries to see changes made just before the query, such as source-control status checks right after a write
- You need Watchman features its parity list still marks as unimplemented

## How it is fast

It keeps one in-memory map of live files per root instead of Watchman's append-only history, uses one recursive OS watch per root (FSEvents, or a single registration on Linux) and batches events every 5 ms. Queries answer from that map immediately rather than writing a cookie file and waiting to see it come back through the event stream, which is where Watchman's ~100 ms goes.

## What it costs

- No on-disk state, so every daemon start re-crawls (trigger persistence is opt-in)

## Problems with the evidence

- Query results can miss changes newer than the last 5 ms event batch; Watchman's cookie sync exists to prevent that
- Figures are approximate and from one Mac; no published script
- Linux numbers are not given

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> Measured against real watchman `2026.03.30.00` on macOS arm64, both daemons on isolated unix sockets, same `.watchmanconfig` on each root so `node_modules` is excluded identically.
>
> — [github.com/radiosilence/watchwoman/blob/d47a97b3bda8b70192a55ecdf0d…](https://github.com/radiosilence/watchwoman/blob/d47a97b3bda8b70192a55ecdf0d044ef4618a2a3/README.md)

> Full matrix and script in `bench/` once I split it out of the battle-test hack.
>
> — [github.com/radiosilence/watchwoman/blob/d47a97b3bda8b70192a55ecdf0d…](https://github.com/radiosilence/watchwoman/blob/d47a97b3bda8b70192a55ecdf0d044ef4618a2a3/README.md)

> | cold scan (vite/next/rn)   |    ~26 ms  |    ~112 ms   | **4.2× faster**  | | query, 10-iter median      |    3.7 ms  |    100.0 ms  | **27× faster**   | | scan 10 k-file stress dir  |     48 ms  |     120 ms   | **2.5× faster**  | | RSS (3 roots watched)      |   9.6 MB   |    26.5 MB   | **2.8× smaller** | | RSS (after 10 k stress)    |   16 MB    |    29 MB     | **1.8× smaller** |
>
> — [github.com/radiosilence/watchwoman/blob/d47a97b3bda8b70192a55ecdf0d…](https://github.com/radiosilence/watchwoman/blob/d47a97b3bda8b70192a55ecdf0d044ef4618a2a3/README.md)

> query time is dominated by a fixed ~100 ms cookie-based synchronisation overhead. Watchwoman batches events at 5 ms instead and has no cookie round-trip, hence the 27× query win.
>
> — [github.com/radiosilence/watchwoman/blob/d47a97b3bda8b70192a55ecdf0d…](https://github.com/radiosilence/watchwoman/blob/d47a97b3bda8b70192a55ecdf0d044ef4618a2a3/README.md)

> `sync_timeout`, `lock_timeout`, `settle_period`, `settle_timeout` — accepted, but we always settle immediately.
>
> — [github.com/radiosilence/watchwoman/blob/d47a97b3bda8b70192a55ecdf0d…](https://github.com/radiosilence/watchwoman/blob/d47a97b3bda8b70192a55ecdf0d044ef4618a2a3/docs/PARITY.md)

</details>
