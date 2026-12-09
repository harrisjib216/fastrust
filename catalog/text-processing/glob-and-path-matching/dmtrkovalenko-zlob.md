# zlob (SIMD glob and file walker, Zig with Rust bindings)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Glob and path matching](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Zig (C ABI), with a Rust binding crate` · `MIT` · 🟢 active

> Zig glob and file-walking library with a Rust crate; 2.0x to 3.4x faster than the glob crate on a Linux kernel tree and 3.3x faster than walkdir for a plain walk.

| | |
|---|---|
| **Beats** | The glob crate (glob::glob on the file system), with globset over a walkdir traversal alongside; walkdir and ignore for plain walks |
| **Claimed result** | Median wall time on a Linux kernel tree, zlob / glob crate / globset + walkdir: fs/*.c 9.84 µs / 31.9 µs (3.2×) / 40.3 ms; */Makefile 11.4 µs / 39.1 µs (3.4×) / 40.4 ms; [fk]*/*.c 25.0 µs / 81.8 µs (3.3×) / 41.6 ms; drivers/*/*.c 700 µs / 1.70 ms (2.4×) / 40.9 ms; drivers/**/*.c 8.23 ms / 16.4 ms (2.0×) / 41.4 ms; net/**/*.c 230 µs / 597 µs (2.6×) / 40.2 ms; **/*.c 24.2 ms / 49.2 ms (2.0×) / 43.8 ms (1.8×). Walking a 185,737-entry repository: 27.4 ms vs walkdir 90.9 ms; gitignore walk 2.4 ms vs ignore 8.0 ms (parallel 0.64 ms vs 4.9 ms); with size and mtime 24.3 ms vs walkdir + metadata() 226 ms. |
| **Workload** | Resolve eight glob patterns against a Linux kernel checkout (93,638 files, 6,157 directories) from the file system; separately, walk a real 185k-entry repository with and without gitignore and metadata, warm cache, best of 5 |
| **Metric** | time (median wall time per glob) |
| **Hardware** | Intel Core i7-14700K (14 cores, 28 threads) |
| **OS** | Linux x86_64 |
| **Toolchain** | zig 0.16.0, ReleaseFast static build; cargo bench with criterion; rustc not stated |
| **Measured** | 2026-06 |
| **Last commit** | 2026-11-30 |
| **Platforms** | Linux, macOS and Windows |
| **Install** | cargo add zlob (links a prebuilt static library by default; disable the prebuilt feature to build from Zig source) |
| **Links** | [repository](https://github.com/dmtrKovalenko/zlob) · [documentation](https://docs.rs/zlob) · [benchmark](https://github.com/dmtrKovalenko/zlob/blob/b7baa581fff190f8790d86a3dfc375bc1ad9e52c/README.md) |

## Verdict

Resolving globs against a Linux kernel checkout, zlob took 9.84 µs to 24.2 ms against 31.9 µs to 49.2 ms for the glob crate, 2.0x to 3.4x faster, and it walked a 185k-entry tree in 27.4 ms against walkdir's 90.9 ms. The much larger globset ratios (up to ~4,100x) only show that the globset harness walks the whole tree for every pattern while zlob prunes to the literal directory prefix.

**Why tier C:** First-party. The criterion harness, fixture (a Linux kernel checkout) and reproduce script are public and the CPU and Zig version are stated, but the rustc version used for the Rust competitors is not, and the walk table is from a private 185k-entry repository.

## Use it when

- Resolving globs, especially ones with a literal directory prefix, against large trees
- Walking big repositories with gitignore rules or file metadata, where its native directory listing beat walkdir and ignore by 3x to 9x

## Skip it when

- You want a pure-Rust dependency tree: the default build links a prebuilt Zig static library, and the alternative is building with a Zig toolchain
- You already match paths in memory with globset; the README publishes no in-memory comparison even though the harness has one

## How it is fast

It parses the pattern first and walks only the directories its literal prefix allows (drivers/**/*.c starts in drivers), lists directories with raw getdents64 on Linux, getattrlistbulk on macOS and ntdll on Windows, and compiles common leaf patterns such as *.{c,rs,zig} into SIMD suffix masks.

## What it costs

- A native Zig library in your build, with unsafe FFI underneath the Rust API

## Problems with the evidence

- The globset + walkdir column times a full tree walk per pattern with no pruning, so its 58x to ~4,100x ratios measure the harness, not globset's matcher
- The in-memory path_match benchmark against glob::Pattern and globset is in the harness but its results are not published
- The glibc comparison ('generally 1.2-1.7x faster') has no numbers on the page
- First-party, one machine; the walk table uses a repository that isn't public

## Evidence

<details>
<summary>23 quotes from the sources, checked 2026-12-08</summary>

> Numbers below come from the criterion harness in `rust/benches/glob_comparison.rs`, comparing the `zlob` crate against the `glob` crate and the `globset` crate (paired with `walkdir` where it needs to walk the FS). The fixture is a Linux kernel checkout: **93,638 files / 6,157 directories / 36,685 `.c` files / 99 symlinks**.
>
> — [github.com/dmtrKovalenko/zlob/blob/b7baa581fff190f8790d86a3dfc375bc…](https://github.com/dmtrKovalenko/zlob/blob/b7baa581fff190f8790d86a3dfc375bc1ad9e52c/README.md)

> | `fs/*.c` (73)             | **9.84 µs** | 31.9 µs
>
> — [github.com/dmtrKovalenko/zlob/blob/b7baa581fff190f8790d86a3dfc375bc…](https://github.com/dmtrKovalenko/zlob/blob/b7baa581fff190f8790d86a3dfc375bc1ad9e52c/README.md)

> (3.2×)   | 40.3 ms
>
> — [github.com/dmtrKovalenko/zlob/blob/b7baa581fff190f8790d86a3dfc375bc…](https://github.com/dmtrKovalenko/zlob/blob/b7baa581fff190f8790d86a3dfc375bc1ad9e52c/README.md)

> (~4 100×) | | `*/Makefile` (21)         | **11.4 µs** | 39.1 µs
>
> — [github.com/dmtrKovalenko/zlob/blob/b7baa581fff190f8790d86a3dfc375bc…](https://github.com/dmtrKovalenko/zlob/blob/b7baa581fff190f8790d86a3dfc375bc1ad9e52c/README.md)

> (3.4×)   | 40.4 ms
>
> — [github.com/dmtrKovalenko/zlob/blob/b7baa581fff190f8790d86a3dfc375bc…](https://github.com/dmtrKovalenko/zlob/blob/b7baa581fff190f8790d86a3dfc375bc1ad9e52c/README.md)

> (~3 550×) | | `[fk]*/*.c` (179)         | **25.0 µs** | 81.8 µs
>
> — [github.com/dmtrKovalenko/zlob/blob/b7baa581fff190f8790d86a3dfc375bc…](https://github.com/dmtrKovalenko/zlob/blob/b7baa581fff190f8790d86a3dfc375bc1ad9e52c/README.md)

> (3.3×)   | 41.6 ms
>
> — [github.com/dmtrKovalenko/zlob/blob/b7baa581fff190f8790d86a3dfc375bc…](https://github.com/dmtrKovalenko/zlob/blob/b7baa581fff190f8790d86a3dfc375bc1ad9e52c/README.md)

> (~1 660×) | | `drivers/*/*.c` (4 314)   | **700 µs**  | 1.70 ms
>
> — [github.com/dmtrKovalenko/zlob/blob/b7baa581fff190f8790d86a3dfc375bc…](https://github.com/dmtrKovalenko/zlob/blob/b7baa581fff190f8790d86a3dfc375bc1ad9e52c/README.md)

> (2.4×)   | 40.9 ms
>
> — [github.com/dmtrKovalenko/zlob/blob/b7baa581fff190f8790d86a3dfc375bc…](https://github.com/dmtrKovalenko/zlob/blob/b7baa581fff190f8790d86a3dfc375bc1ad9e52c/README.md)

> (58×)     | | `drivers/**/*.c` (22 107) | **8.23 ms** | 16.4 ms
>
> — [github.com/dmtrKovalenko/zlob/blob/b7baa581fff190f8790d86a3dfc375bc…](https://github.com/dmtrKovalenko/zlob/blob/b7baa581fff190f8790d86a3dfc375bc1ad9e52c/README.md)

> (2.0×)   | 41.4 ms
>
> — [github.com/dmtrKovalenko/zlob/blob/b7baa581fff190f8790d86a3dfc375bc…](https://github.com/dmtrKovalenko/zlob/blob/b7baa581fff190f8790d86a3dfc375bc1ad9e52c/README.md)

> (5.0×)    | | `net/**/*.c` (1 475)      | **230 µs**  | 597 µs
>
> — [github.com/dmtrKovalenko/zlob/blob/b7baa581fff190f8790d86a3dfc375bc…](https://github.com/dmtrKovalenko/zlob/blob/b7baa581fff190f8790d86a3dfc375bc1ad9e52c/README.md)

> (2.6×)    | 40.2 ms
>
> — [github.com/dmtrKovalenko/zlob/blob/b7baa581fff190f8790d86a3dfc375bc…](https://github.com/dmtrKovalenko/zlob/blob/b7baa581fff190f8790d86a3dfc375bc1ad9e52c/README.md)

> (175×)    | | `net/**/*.{c,h}` (1 747)  | **266 µs**  | n/a (no brace support)  | 40.3 ms
>
> — [github.com/dmtrKovalenko/zlob/blob/b7baa581fff190f8790d86a3dfc375bc…](https://github.com/dmtrKovalenko/zlob/blob/b7baa581fff190f8790d86a3dfc375bc1ad9e52c/README.md)

> (151×)    | | `**/*.c` (36 685)         | **24.2 ms** | 49.2 ms
>
> — [github.com/dmtrKovalenko/zlob/blob/b7baa581fff190f8790d86a3dfc375bc…](https://github.com/dmtrKovalenko/zlob/blob/b7baa581fff190f8790d86a3dfc375bc1ad9e52c/README.md)

> (2.0×)   | 43.8 ms
>
> — [github.com/dmtrKovalenko/zlob/blob/b7baa581fff190f8790d86a3dfc375bc…](https://github.com/dmtrKovalenko/zlob/blob/b7baa581fff190f8790d86a3dfc375bc1ad9e52c/README.md)

> (1.8×)    |
>
> — [github.com/dmtrKovalenko/zlob/blob/b7baa581fff190f8790d86a3dfc375bc…](https://github.com/dmtrKovalenko/zlob/blob/b7baa581fff190f8790d86a3dfc375bc1ad9e52c/README.md)

> > Hardware / config: Linux x86_64 Intel(R) Core(TM) i7-14700K, 14 cores (28vcpu), ReleaseFast static build via `zig 0.16.0` & `cargo bench` via criterion
>
> — [github.com/dmtrKovalenko/zlob/blob/b7baa581fff190f8790d86a3dfc375bc…](https://github.com/dmtrKovalenko/zlob/blob/b7baa581fff190f8790d86a3dfc375bc1ad9e52c/README.md)

> Measured on a real 185k-entry repository (warm cache, i7-14700K, best of 5, `cargo bench --bench walk_comparison -- "medium/"`):
>
> — [github.com/dmtrKovalenko/zlob/blob/b7baa581fff190f8790d86a3dfc375bc…](https://github.com/dmtrKovalenko/zlob/blob/b7baa581fff190f8790d86a3dfc375bc1ad9e52c/README.md)

> | plain walk (185,737 entries) | **27.4 ms** | walkdir 90.9 ms | | gitignore walk, serial (5,884 entries) | **2.4 ms** | ignore 8.0 ms | | gitignore walk, parallel | **0.64 ms** | ignore parallel 4.9 ms | | walk + size/mtime metadata | **24.3 ms** | walkdir + `metadata()` 226 ms |
>
> — [github.com/dmtrKovalenko/zlob/blob/b7baa581fff190f8790d86a3dfc375bc…](https://github.com/dmtrKovalenko/zlob/blob/b7baa581fff190f8790d86a3dfc375bc1ad9e52c/README.md)

> Faster than glibc up to 10x in specific cases and generally 1.2-1.7x faster.
>
> — [github.com/dmtrKovalenko/zlob/blob/b7baa581fff190f8790d86a3dfc375bc…](https://github.com/dmtrKovalenko/zlob/blob/b7baa581fff190f8790d86a3dfc375bc1ad9e52c/README.md)

> //! 2. `path_match` - filter the in-memory list of every path in the repo. //!    - zlob:    `zlob_match_paths(pattern, &paths, ...)` //!    - glob:    `glob::Pattern::matches` over the slice //!    - globset: `globset::GlobMatcher::is_match` over the slice
>
> — [github.com/dmtrKovalenko/zlob/blob/b7baa581fff190f8790d86a3dfc375bc…](https://github.com/dmtrKovalenko/zlob/blob/b7baa581fff190f8790d86a3dfc375bc1ad9e52c/rust/benches/glob_comparison.rs)

> //!    - globset: `walkdir + globset::GlobSet::is_match`
>
> — [github.com/dmtrKovalenko/zlob/blob/b7baa581fff190f8790d86a3dfc375bc…](https://github.com/dmtrKovalenko/zlob/blob/b7baa581fff190f8790d86a3dfc375bc1ad9e52c/rust/benches/glob_comparison.rs)

</details>
