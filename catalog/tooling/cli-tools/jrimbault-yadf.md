# yadf (yet another dupes finder)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Parallel duplicate-file finder; on the author's 27.6 GB NVMe corpus it runs about 9.6x faster than jdupes with a cold cache and slightly ahead of fclones.

| | |
|---|---|
| **Beats** | jdupes 1.31.2 (C, built from the upstream release by the harness), plus the Rust finders fclones 0.35.0, fddf 1.7.0, ddh 0.13.0 and dupe-krill 1.5.0 |
| **Claimed result** | Cold cache: jdupes 14.218 ± 0.041 s, fclones 1.552 ± 0.098 s, fddf 2.577 ± 0.024 s vs yadf 1.476 ± 0.021 s; warm cache: jdupes 3.205 ± 0.019 s, fclones 0.499 ± 0.063 s vs yadf 0.332 ± 0.004 s. About 9.6x faster than jdupes cold, 9.7x warm, and 1.05x/1.5x faster than fclones (derived from page data) |
| **Workload** | Find duplicate groups in a synthetic corpus of 150,001 files (27.6 GB, 6,453 duplicate groups) on an NVMe SSD, with a cold and a warm filesystem cache |
| **Metric** | Wall-clock time per run (hyperfine mean ± σ) and peak RSS |
| **Hardware** | AMD Ryzen 7 5800X (8 cores, 16 threads), 60 GiB RAM, Samsung SSD 980 PRO 1TB NVMe |
| **OS** | Ubuntu 26.04, kernel 7.0.0-34-generic |
| **Toolchain** | cargo build --release (rustc version not stated) |
| **Last commit** | 2026-10-16 |
| **Platforms** | Linux, macOS, Windows (the posix_fadvise read-ahead is Linux only) |
| **Install** | cargo install --locked yadf |
| **Links** | [repository](https://github.com/jRimbault/yadf) · [documentation](https://docs.rs/yadf) · [benchmark](https://github.com/jRimbault/yadf/blob/a3d768185e0c1f2f9a8d34d6ec2e9d0880a0610a/README.md) |

## Verdict

On a 150,001-file, 27.6 GB synthetic corpus the author's hyperfine table has jdupes at 14.218 s against yadf's 1.476 s with a cold page cache (about 9.6x) and 3.205 s against 0.332 s warm (about 9.7x). The harness, corpus generator and tool flags are all in the repository and each tool is told to include the same files. The lead over fclones, the tool the README itself recommends, is small: 1.552 s against 1.476 s cold and 0.499 s against 0.332 s warm. Part of the gap to jdupes is work yadf skips: jdupes confirms matches byte for byte, while yadf trusts a 64-bit AHash of the content.

**Why tier A:** Benchmark script, reproducible corpus generator, pinned tool versions and hardware are all published; first-party, and the rustc version is not stated.

## Use it when

- Deduplicating large trees on NVMe or other fast SSD storage
- You want fdupes-style output from a fast parallel finder

## Skip it when

- The data is on spinning disks: the README says yadf on HDDs is terrible
- You need byte-for-byte confirmation of matches (jdupes) or fclones's extra features and hardware heuristics

## How it is fast

Groups files by size first, then by the hash of their first bytes, last bytes and full content, opening a file only if another file shares its size. Directory walking uses the ignore crate's parallel walker, each stage runs on rayon, I/O-bound hashing gets its own larger thread pool, and on Linux helper threads posix_fadvise upcoming files to keep the SSD's queue full on a cold cache.

## What it costs

- Hash-only matching: a 64-bit hash collision would report non-identical files as duplicates
- Heavy parallel I/O is tuned for SSDs and hurts on HDDs

## Problems with the evidence

- First-party numbers on one machine; the README itself recommends fclones
- jdupes confirms duplicates byte for byte while yadf's default build relies on a 64-bit AHash of the contents, so the two do not do the same work
- The table is for yadf 1.5.1; the rustc version is not given and there is no date beyond the tool versions

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> | [`jdupes`][1]                   |  1.31.2 |    14.218 ± 0.041 |  14.133 |  14.310 |           39.7 |
>
> — [github.com/jRimbault/yadf/blob/a3d768185e0c1f2f9a8d34d6ec2e9d0880a0…](https://github.com/jRimbault/yadf/blob/a3d768185e0c1f2f9a8d34d6ec2e9d0880a0610a/README.md)

> | `yadf`                          |   1.5.1 | **1.476 ± 0.021** |   1.438 |   1.515 |           57.4 |
>
> — [github.com/jRimbault/yadf/blob/a3d768185e0c1f2f9a8d34d6ec2e9d0880a0…](https://github.com/jRimbault/yadf/blob/a3d768185e0c1f2f9a8d34d6ec2e9d0880a0610a/README.md)

> | [`fclones`][0]                  |  0.35.0 |     1.552 ± 0.098 |   1.515 |   1.880 |           54.4 |
>
> — [github.com/jRimbault/yadf/blob/a3d768185e0c1f2f9a8d34d6ec2e9d0880a0…](https://github.com/jRimbault/yadf/blob/a3d768185e0c1f2f9a8d34d6ec2e9d0880a0610a/README.md)

> | [`fddf`][5]                     |   1.7.0 |     2.577 ± 0.024 |   2.539 |   2.614 |           53.3 |
>
> — [github.com/jRimbault/yadf/blob/a3d768185e0c1f2f9a8d34d6ec2e9d0880a0…](https://github.com/jRimbault/yadf/blob/a3d768185e0c1f2f9a8d34d6ec2e9d0880a0610a/README.md)

> | [`jdupes`][1]                   |  1.31.2 |     3.205 ± 0.019 |   3.179 |   3.247 |           40.1 |
>
> — [github.com/jRimbault/yadf/blob/a3d768185e0c1f2f9a8d34d6ec2e9d0880a0…](https://github.com/jRimbault/yadf/blob/a3d768185e0c1f2f9a8d34d6ec2e9d0880a0610a/README.md)

> | [`fclones`][0]                  |  0.35.0 |     0.499 ± 0.063 |   0.480 |   0.932 |           56.4 |
>
> — [github.com/jRimbault/yadf/blob/a3d768185e0c1f2f9a8d34d6ec2e9d0880a0…](https://github.com/jRimbault/yadf/blob/a3d768185e0c1f2f9a8d34d6ec2e9d0880a0610a/README.md)

> | `yadf`                          |   1.5.1 | **0.332 ± 0.004** |   0.325 |   0.343 |           56.2 |
>
> — [github.com/jRimbault/yadf/blob/a3d768185e0c1f2f9a8d34d6ec2e9d0880a0…](https://github.com/jRimbault/yadf/blob/a3d768185e0c1f2f9a8d34d6ec2e9d0880a0610a/README.md)

> NVMe SSD. I recommend `fclones` as it has more hardware heuristics, and in general more features. `yadf` on HDDs is _terrible_.
>
> — [github.com/jRimbault/yadf/blob/a3d768185e0c1f2f9a8d34d6ec2e9d0880a0…](https://github.com/jRimbault/yadf/blob/a3d768185e0c1f2f9a8d34d6ec2e9d0880a0610a/README.md)

> - CPU: AMD Ryzen 7 5800X 8-Core Processor (16 threads)
>
> — [github.com/jRimbault/yadf/blob/a3d768185e0c1f2f9a8d34d6ec2e9d0880a0…](https://github.com/jRimbault/yadf/blob/a3d768185e0c1f2f9a8d34d6ec2e9d0880a0610a/README.md)

> Program("jdupes", ("-z", "-r")),
>
> — [github.com/jRimbault/yadf/blob/a3d768185e0c1f2f9a8d34d6ec2e9d0880a0…](https://github.com/jRimbault/yadf/blob/a3d768185e0c1f2f9a8d34d6ec2e9d0880a0610a/scripts/bench.py)

> write_output::<ahash::AHasher>(args, config.scan::<ahash::AHasher>())?
>
> — [github.com/jRimbault/yadf/blob/a3d768185e0c1f2f9a8d34d6ec2e9d0880a0…](https://github.com/jRimbault/yadf/blob/a3d768185e0c1f2f9a8d34d6ec2e9d0880a0610a/src/main.rs)

</details>
