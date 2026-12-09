# std fs::DirEntry::metadata relative to the open directory, fstatat instead of lstat (Rust 1.28)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Files and directories](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Ships with Rust · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Since Rust 1.28, DirEntry::metadata stats the entry relative to the open directory instead of by full path: about 1.3-1.6x faster on a warm cache in its PR.

| | |
|---|---|
| **Beats** | DirEntry::metadata before Rust 1.28 on Linux, which joined the directory path and the entry name and called lstat on the full path |
| **Claimed result** | read_dir plus metadata() on 1,014,099 entries, warm cache: Duration { secs: 1, nanos: 581662953 } vs Duration { secs: 2, nanos: 65832118 } (1.5 to 1.6 seconds usually, vs between 2.1 and 2.9 seconds); cold cache: secs: 388 vs secs: 391. Release notes: up to a 40% speed increase. |
| **Workload** | One process iterating fs::read_dir over /nix/store/.links (1,014,099 entries in a single directory) and calling entry.metadata() on each, summing st_size; warm and cold page cache. |
| **Metric** | wall time for the whole walk |
| **Hardware** | not stated |
| **OS** | Linux x86_64 (kernel and filesystem not stated) |
| **Toolchain** | Rust nightly vs the PR build (May 2018) |
| **Measured** | 2018-05 |
| **Platforms** | Originally Linux, Android and Emscripten; current std uses the directory handle on most Unix targets |
| **Install** | built into std since 1.28 |
| **Links** | [documentation](https://doc.rust-lang.org/std/fs/struct.DirEntry.html#method.metadata) · [benchmark](https://github.com/rust-lang/rust/pull/51050) |

## Verdict

On a warm cache the PR's test read the metadata of 1,014,099 directory entries in about 1.58 s instead of about 2.07 s (2.1-2.9 s usually before, 1.5-1.6 s after), which its author and the release notes round to up to 40% faster. On a cold cache the walk took 388 s instead of 392 s, so the saving is CPU time spent resolving paths, not I/O. Today's std still stats entries relative to the open directory's file descriptor (statx or fstatat), so walkers built on read_dir keep this by default.

**Why tier C:** A single program run on one machine by the change's author, with the code in the PR but no hardware, kernel or filesystem stated; the 40% headline is a rounded reading of a range.

## Use it when

- Directory walkers and tools that call DirEntry::metadata (or file_type when d_type is unknown) on many entries; it is automatic
- Deep directory trees, where the per-call path walk the old code repeated is longest

## Skip it when

- Cold-cache or network filesystem scans, where I/O dominates: the PR's cold-cache run gained under 1%

## How it is fast

lstat on a full path makes the kernel walk and look up every component of the path again for each entry. fstatat (and now statx) with the directory's file descriptor from read_dir and just the entry name skips that walk, so each call does one name lookup in an already-open directory. It also avoids building a PathBuf per entry.

## What it costs

- Depends on the directory stream's file descriptor, so the old path-based lstat remains for targets without dirfd support

## Problems with the evidence

- One run of one program in one flat directory on an unstated machine and filesystem in 2018
- The headline 'up to 40%' is a rounded reading: the single printed runs are 2.07 s and 1.58 s, about 1.3x (derived from page data), while the stated typical ranges give more
- Calling fs::metadata(entry.path()) yourself bypasses this and does the full path lookup again

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-08</summary>

> querying metadata for a resulting DirEntry is done by building the whole path and then lstating it, which requires the kernel to resolve the whole path.
>
> — [github.com/rust-lang/rust/pull/51050](https://github.com/rust-lang/rust/pull/51050)

> for entry in fs::read_dir("/nix/store/.links")? {
>
> — [github.com/rust-lang/rust/pull/51050](https://github.com/rust-lang/rust/pull/51050)

> 1014099 files, size 76895290022, time Duration { secs: 2, nanos: 65832118 }
>
> — [github.com/rust-lang/rust/pull/51050](https://github.com/rust-lang/rust/pull/51050)

> (between 2.1 and 2.9 seconds usually)
>
> — [github.com/rust-lang/rust/pull/51050](https://github.com/rust-lang/rust/pull/51050)

> 1014099 files, size 76895290022, time Duration { secs: 1, nanos: 581662953 }
>
> — [github.com/rust-lang/rust/pull/51050](https://github.com/rust-lang/rust/pull/51050)

> (1.5 to 1.6 seconds usually).
>
> — [github.com/rust-lang/rust/pull/51050](https://github.com/rust-lang/rust/pull/51050)

> approximately 40% faster
>
> — [github.com/rust-lang/rust/pull/51050](https://github.com/rust-lang/rust/pull/51050)

> On cold cache there is not much to gain because path lookup (which we spare) would have been a cache hit:
>
> — [github.com/rust-lang/rust/pull/51050](https://github.com/rust-lang/rust/pull/51050)

> 1014099 files, size 76895290022, time Duration { secs: 391, nanos: 739874992 }
>
> — [github.com/rust-lang/rust/pull/51050](https://github.com/rust-lang/rust/pull/51050)

> 1014099 files, size 76895290022, time Duration { secs: 388, nanos: 431567396 }
>
> — [github.com/rust-lang/rust/pull/51050](https://github.com/rust-lang/rust/pull/51050)

> [`DirEntry::metadata` now uses `fstatat` instead of `lstat` when   possible.][51050] This can provide up to a 40% speed increase.
>
> — [github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2…](https://github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2e0e4/RELEASES.md)

> pub fn metadata(&self) -> io::Result<FileAttr> {         lstat(&self.path())     }
>
> — [github.com/rust-lang/rust/blob/3eda71b00ad48d7bf4eef4c443e7f611fd06…](https://github.com/rust-lang/rust/blob/3eda71b00ad48d7bf4eef4c443e7f611fd061418/src/libstd/sys/unix/fs.rs)

> dir_handle.metadata_c(&self.name, /* symlink_nofollow */ true)
>
> — [github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2…](https://github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2e0e4/library/std/src/sys/fs/unix.rs)

> cvt(unsafe { fstatat64(fd, path.as_ptr(), &mut stat, flag) })?;
>
> — [github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2…](https://github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2e0e4/library/std/src/sys/fs/unix/dir.rs)

</details>
