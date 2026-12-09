# fts

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Files and directories](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (bindings to libc fts)` · `MIT OR Apache-2.0` · 🟡 stale

> A directory walker over libc's fts(3); its 2016 README measured it 2.2x faster than walkdir 0.1.5 when walking /usr.

| | |
|---|---|
| **Beats** | walkdir::WalkDir (0.1.5 at the time) and a recursive std::fs::read_dir |
| **Claimed result** | Counting files under /usr: fts_walkdir 315,114,126 ns/iter vs walkdir 688,884,058 and recursive read_dir 575,856,224 ns/iter; with metadata: 480,089,245 vs 904,379,691 (walkdir) and 790,838,218 (read_dir). About 2.2x faster than walkdir without metadata and 1.9x with it (derived from page data). |
| **Workload** | Walking /usr recursively and counting regular files, optionally summing their sizes through metadata() |
| **Metric** | time per walk (ns/iter) |
| **OS** | Unix (libc fts); exact OS not stated |
| **Toolchain** | Rust nightly (#![feature(test)]); version not stated |
| **Measured** | 2016-03 |
| **Last commit** | 2023-12-12 |
| **Platforms** | Unix-like systems with fts(3) in libc; not Windows |
| **Install** | cargo add fts |
| **Links** | [repository](https://github.com/dalance/fts-rs) · [documentation](https://docs.rs/fts) · [benchmark](https://github.com/dalance/fts-rs/blob/0d072eb9d9d1765479078090deb59611e4d580b6/README.md) |

## Verdict

The README's only numbers date from the crate's first commit in March 2016 and compare against walkdir 0.1.5; walkdir has been rewritten since (the repository's own bench now uses walkdir 2) and the README was never re-measured, so the 2.2x gap is unconfirmed for current versions.

**Why tier C:** First-party README with libtest output and public benchmark code; the CPU, disk, OS and compiler are not stated.

## Use it when

- Unix-only tools that walk very large trees and where you have benchmarked fts against current walkdir or jwalk on your file system

## Skip it when

- You need Windows support
- You want parallel traversal; jwalk or ignore's parallel walker scale across cores
- You rely on walkdir's filtering, sorting and symlink-loop handling

## How it is fast

It hands the traversal to the C library's fts_open/fts_read instead of opening each directory by full path from Rust, and with no_metadata() passes FTS_NOSTAT so fts can skip the per-entry stat call.

## What it costs

- unsafe FFI to libc; Unix only
- A smaller API than walkdir

## Problems with the evidence

- The numbers were added in the crate's first commit (2016-03-16) against walkdir 0.1.5 and have not been updated; the current bench file uses walkdir 2
- One directory (/usr) on an unstated machine and file system; results depend heavily on the page cache
- The read_dir baseline is a hand-written recursive function in the bench, not a library

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> `fts_walkdir` is this library, `readdir` is `std::fs:read_dir`, `walkdir` is [walkdir::WalkDir](https://github.com/BurntSushi/walkdir).
>
> — [github.com/dalance/fts-rs/blob/0d072eb9d9d1765479078090deb59611e4d5…](https://github.com/dalance/fts-rs/blob/0d072eb9d9d1765479078090deb59611e4d580b6/README.md)

> test fts_walkdir          ... bench: 315,114,126 ns/iter (+/- 8,478,709) test fts_walkdir_metadata ... bench: 480,089,245 ns/iter (+/- 11,478,335) test readdir              ... bench: 575,856,224 ns/iter (+/- 15,021,486) test readdir_metadata     ... bench: 790,838,218 ns/iter (+/- 12,780,010) test walkdir              ... bench: 688,884,058 ns/iter (+/- 8,023,838) test walkdir_metadata     ... be…
>
> — [github.com/dalance/fts-rs/blob/0d072eb9d9d1765479078090deb59611e4d5…](https://github.com/dalance/fts-rs/blob/0d072eb9d9d1765479078090deb59611e4d580b6/README.md)

> walkdir        = "0.1.5"
>
> — [github.com/dalance/fts-rs/blob/ec63c414ee15e499dba68664d772d34d77bf…](https://github.com/dalance/fts-rs/blob/ec63c414ee15e499dba68664d772d34d77bf23cd/Cargo.toml)

> fts::walkdir::WalkDir::new(fts::walkdir::WalkDirConf::new("/usr").no_metadata())
>
> — [github.com/dalance/fts-rs/blob/0d072eb9d9d1765479078090deb59611e4d5…](https://github.com/dalance/fts-rs/blob/0d072eb9d9d1765479078090deb59611e4d580b6/benches/fts.rs)

> walkdir        = "2"
>
> — [github.com/dalance/fts-rs/blob/0d072eb9d9d1765479078090deb59611e4d5…](https://github.com/dalance/fts-rs/blob/0d072eb9d9d1765479078090deb59611e4d580b6/Cargo.toml)

</details>
