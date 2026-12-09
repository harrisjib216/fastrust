# copia (pure-Rust rsync-style delta sync library and CLI)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🟢 active

> Pure-Rust rsync-style delta engine; its old 800x-faster-than-rsync claim times rsync's ~40 ms process start-up against an in-process call.

| | |
|---|---|
| **Beats** | rsync --no-whole-file, run as a subprocess on one local file |
| **Claimed result** | copia 0.1.0 README (rsync ms vs copia ms): 1KB identical 43.39 vs 0.05 ('792x faster'); 1KB modified 43.39 vs 0.12 (353x); 1MB modified 43.32 vs 4.54 (9x); 10MB identical 55.75 vs 3.21 (17x); 10MB modified 43.62 vs 40.74 (1.1x); 10MB completely different 43.51 vs 41.83 (1.0x parity); 'Overall: copia is 4.3x FASTER than rsync' |
| **Workload** | Single-file delta sync of 1 KB to 10 MB files (identical, modified or completely different), rsync launched as a process against copia's sync_files in-process |
| **Metric** | Mean milliseconds per sync |
| **Last commit** | 2026-12-09 |
| **Platforms** | Linux and other Unix-likes (SSH push/pull for remote trees) |
| **Install** | cargo add copia (library), or cargo install copia |
| **Links** | [repository](https://github.com/paiml/copia) · [documentation](https://docs.rs/copia) · [benchmark](https://docs.rs/crate/copia/0.1.0/source/README.md) |

## Verdict

The 0.1.0 README's 'up to 800x faster than rsync' compares an in-process library call against launching the rsync binary: rsync takes 41.81 to 55.75 ms in every row, including 1 KB files, which is process start-up, while copia's 1 KB sync takes 0.05 ms. The project's own benchmark prints that rsync times include about 40 ms of spawn overhead and points to the criterion benches for a fair comparison of the algorithm, and when the files differ entirely the two take 43.51 and 41.83 ms (1.0x). The current README no longer makes a speed claim.

**Why tier D:** First-party table from a harness in the repository, with no machine, rsync version or OS stated, and a method that measures process start-up rather than synchronization.

## Use it when

- You want rsync's delta algorithm inside a Rust program without shelling out to rsync or linking librsync

## Skip it when

- You need rsync's wire protocol or interoperability with rsync daemons
- You are choosing a command-line tool on speed: no like-for-like comparison of the CLIs is published

## How it is fast

It implements rsync's rolling weak checksum with BLAKE3 strong hashes and async I/O, but the headline gaps come from not launching a process: called as a library, a 1 KB sync costs microseconds while starting rsync costs tens of milliseconds.

## What it costs

- A young project whose scope moved from a delta library to a distributed sync tool

## Problems with the evidence

- rsync's times are roughly constant at 42-56 ms across 1 KB to 10 MB, i.e. dominated by start-up
- When the files differ entirely, copia and rsync are at parity (43.51 vs 41.83 ms)
- No machine, rsync version or date given; the current README dropped the claim

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> **Pure Rust rsync-style file synchronization - up to 800x faster than rsync**
>
> — [docs.rs/crate/copia/0.1.0/source/README.md](https://docs.rs/crate/copia/0.1.0/source/README.md)

> │ 1KB identical              │      43.39 │       0.05 │   ⚡ 792x faster │ │ 1KB modified               │      43.39 │       0.12 │   ⚡ 353x faster │ │ 100KB identical            │      41.81 │       0.16 │   ⚡ 258x faster │
>
> — [docs.rs/crate/copia/0.1.0/source/README.md](https://docs.rs/crate/copia/0.1.0/source/README.md)

> │ 1MB modified               │      43.32 │       4.54 │     ⚡ 9x faster │ │ 10MB identical             │      55.75 │       3.21 │    ⚡ 17x faster │ │ 10MB modified              │      43.62 │      40.74 │     ✓ 1.1x faster│ │ 10MB completely different  │      43.51 │      41.83 │     ✓ 1.0x parity│
>
> — [docs.rs/crate/copia/0.1.0/source/README.md](https://docs.rs/crate/copia/0.1.0/source/README.md)

> ★ Overall: copia is 4.3x FASTER than rsync ★
>
> — [docs.rs/crate/copia/0.1.0/source/README.md](https://docs.rs/crate/copia/0.1.0/source/README.md)

> let _ = Command::new("rsync")                 .arg("--no-whole-file")
>
> — [github.com/paiml/copia/blob/291e698fe1a9ac8827d9a6d356310e0ea95f23a…](https://github.com/paiml/copia/blob/291e698fe1a9ac8827d9a6d356310e0ea95f23af/benches/rsync_comparison.rs)

> println!("Note: rsync times include process spawn overhead (~40ms on this system).");
>
> — [github.com/paiml/copia/blob/291e698fe1a9ac8827d9a6d356310e0ea95f23a…](https://github.com/paiml/copia/blob/291e698fe1a9ac8827d9a6d356310e0ea95f23af/benches/rsync_comparison.rs)

> "      For a more fair comparison of the algorithm itself, see the criterion benches."
>
> — [github.com/paiml/copia/blob/291e698fe1a9ac8827d9a6d356310e0ea95f23a…](https://github.com/paiml/copia/blob/291e698fe1a9ac8827d9a6d356310e0ea95f23af/benches/rsync_comparison.rs)

> A sovereign, pure-Rust rsync replacement and distributed file-sync tool
>
> — [github.com/paiml/copia/blob/291e698fe1a9ac8827d9a6d356310e0ea95f23a…](https://github.com/paiml/copia/blob/291e698fe1a9ac8827d9a6d356310e0ea95f23af/README.md)

</details>
