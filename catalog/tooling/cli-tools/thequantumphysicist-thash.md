# thash (hashing CLI, against coreutils sha256sum and friends)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟡 stale

> One CLI for many hash algorithms; 4.4x faster than coreutils sha256sum on 1 GB, likely via SHA extensions, but slower than md5sum.

| | |
|---|---|
| **Beats** | GNU coreutils sha256sum, sha512sum, sha1sum and b2sum reading the same 1 GB file from a pipe |
| **Claimed result** | 1 GB file via cat pipe: sha256 670.7 ms vs 2.928 s; sha512 1.653 s vs 2.114 s; blake2b 970.0 ms vs 1.060 s; sha1 652.3 ms vs 1.247 s; md5 slower than md5sum (no figure) |
| **Workload** | Hashing a 1 GB file of random bytes read from stdin (cat random-file.bin \| tool) |
| **Metric** | mean wall time (hyperfine, 10 runs) |
| **OS** | Linux |
| **Last commit** | 2024-10-04 |
| **Platforms** | Linux, macOS, Windows |
| **Install** | cargo install thash |
| **Links** | [repository](https://github.com/TheQuantumPhysicist/thash) · [documentation](https://docs.rs/crate/thash) · [benchmark](https://github.com/TheQuantumPhysicist/thash/blob/043832b8969102f47f394f8fd55356546d1bc544/README.md) |

## Verdict

With hyperfine on a 1 GB random file piped through cat, thash beat the coreutils tools on every algorithm shown: SHA-256 670.7 ms vs 2.928 s (4.4x), SHA-1 652.3 ms vs 1.247 s (1.9x), SHA-512 1.653 s vs 2.114 s (1.3x) and BLAKE2b 970.0 ms vs 1.060 s (1.1x) (ratios derived from page data). The SHA-256 and SHA-1 gaps are far larger than SHA-512's, which fits the sha2/sha1 crates using the CPU's SHA extensions at run time while coreutils built without OpenSSL uses portable C; the author also reports thash slower than md5sum on Linux. Hardware and coreutils version are not given, and the tool has not been updated since October 2024.

**Why tier C:** First-party; full hyperfine commands and outputs are shown, but no CPU, OS version, coreutils version or rustc version.

## Use it when

- Hashing large files with SHA-256 or SHA-1 on CPUs with SHA extensions
- You want one tool for many algorithms and output formats

## Skip it when

- MD5, where the author found thash slower on Linux
- Your sha256sum already links OpenSSL

## How it is fast

Uses the RustCrypto sha1/sha2/blake2 crates, which select SHA-NI or ARMv8 SHA instructions at run time, and BLAKE3 with SIMD.

## What it costs

- Flags differ from the XXXsum tools beyond the defaults

## Problems with the evidence

- No hardware or coreutils version stated
- Input piped through cat
- Not updated since October 2024

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> `thash` beats all regular tools, like `sha256`, `b2sum`, etc, in performance. On Mac, the performance of `thash` is even better than shown below, and is faster for everything. However, `md5` is the only exception we found, where `thash` is slower on Linux.
>
> — [github.com/TheQuantumPhysicist/thash/blob/043832b8969102f47f394f8fd…](https://github.com/TheQuantumPhysicist/thash/blob/043832b8969102f47f394f8fd55356546d1bc544/README.md)

> dd if=/dev/random of=random-file.bin bs=1M count=1024
>
> — [github.com/TheQuantumPhysicist/thash/blob/043832b8969102f47f394f8fd…](https://github.com/TheQuantumPhysicist/thash/blob/043832b8969102f47f394f8fd55356546d1bc544/README.md)

> $ hyperfine "cat random-file.bin | thash -a sha256" Benchmark 1: cat random-file.bin | thash -a sha256   Time (mean ± σ):     670.7 ms ±   9.0 ms
>
> — [github.com/TheQuantumPhysicist/thash/blob/043832b8969102f47f394f8fd…](https://github.com/TheQuantumPhysicist/thash/blob/043832b8969102f47f394f8fd55356546d1bc544/README.md)

> $ hyperfine "cat random-file.bin | sha256sum" Benchmark 1: cat random-file.bin | sha256sum   Time (mean ± σ):      2.928 s ±  0.050 s
>
> — [github.com/TheQuantumPhysicist/thash/blob/043832b8969102f47f394f8fd…](https://github.com/TheQuantumPhysicist/thash/blob/043832b8969102f47f394f8fd55356546d1bc544/README.md)

> Benchmark 1: cat random-file.bin | thash -a sha512   Time (mean ± σ):      1.653 s ±  0.053 s
>
> — [github.com/TheQuantumPhysicist/thash/blob/043832b8969102f47f394f8fd…](https://github.com/TheQuantumPhysicist/thash/blob/043832b8969102f47f394f8fd55356546d1bc544/README.md)

> Benchmark 1: cat random-file.bin | sha512sum   Time (mean ± σ):      2.114 s ±  0.018 s
>
> — [github.com/TheQuantumPhysicist/thash/blob/043832b8969102f47f394f8fd…](https://github.com/TheQuantumPhysicist/thash/blob/043832b8969102f47f394f8fd55356546d1bc544/README.md)

> Benchmark 1: cat random-file.bin | thash -a blake2b   Time (mean ± σ):     970.0 ms ±  18.7 ms
>
> — [github.com/TheQuantumPhysicist/thash/blob/043832b8969102f47f394f8fd…](https://github.com/TheQuantumPhysicist/thash/blob/043832b8969102f47f394f8fd55356546d1bc544/README.md)

> Benchmark 1: cat random-file.bin | b2sum   Time (mean ± σ):      1.060 s ±  0.020 s
>
> — [github.com/TheQuantumPhysicist/thash/blob/043832b8969102f47f394f8fd…](https://github.com/TheQuantumPhysicist/thash/blob/043832b8969102f47f394f8fd55356546d1bc544/README.md)

> Benchmark 1: cat random-file.bin | thash -a sha1   Time (mean ± σ):     652.3 ms ±   7.3 ms
>
> — [github.com/TheQuantumPhysicist/thash/blob/043832b8969102f47f394f8fd…](https://github.com/TheQuantumPhysicist/thash/blob/043832b8969102f47f394f8fd55356546d1bc544/README.md)

> Benchmark 1: cat random-file.bin | sha1sum   Time (mean ± σ):      1.247 s ±  0.029 s
>
> — [github.com/TheQuantumPhysicist/thash/blob/043832b8969102f47f394f8fd…](https://github.com/TheQuantumPhysicist/thash/blob/043832b8969102f47f394f8fd55356546d1bc544/README.md)

> sha2 = "0.10"
>
> — [github.com/TheQuantumPhysicist/thash/blob/043832b8969102f47f394f8fd…](https://github.com/TheQuantumPhysicist/thash/blob/043832b8969102f47f394f8fd55356546d1bc544/Cargo.toml)

</details>
