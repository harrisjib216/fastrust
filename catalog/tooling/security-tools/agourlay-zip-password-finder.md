# zip-password-finder (ZIP and 7z password recovery)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Security scanning and forensics](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> A multi-threaded Rust ZIP/7z password cracker; in its author's own test hashcat on a laptop iGPU found the password twice as fast, at about 10x the hash rate.

| | |
|---|---|
| **Beats** | hashcat 6.2.5 (mode 13600, WinZip AES) running on the same laptop's Intel UHD integrated GPU, with the hash extracted by John the Ripper's zip2john |
| **Claimed result** | April 2023, AES ZIP with the password 'ab12', charset [a-zA-Z0-9] on an Intel Core i7-10610U laptop: zip-password-finder (4 workers) real 0m54,262s; hashcat 6.2.5 on the Intel UHD iGPU real 0m23,617s, 'two times faster than zip-password-finder', peaking at 49139 H/s, 'roughly 10 times faster than zip-password-finder'. zip-password-finder's own history on the same task: 62.317 s mean for 0.1 down to 51.619 s for 0.6. hashcat about 2.3x faster by wall time (derived from page data) |
| **Workload** | Recovering the password of a small AES-encrypted ZIP (one 13-byte file, password 'ab12') by generating every candidate of length 1 to 4 from lowercase, uppercase and digits; zip-password-finder runs PBKDF2-HMAC-SHA1 (1000 rounds) per candidate on 4 CPU workers, hashcat runs its WinZip kernel on the integrated GPU. |
| **Metric** | time to find the password; hashes per second |
| **Hardware** | Intel Core i7-10610U laptop (4 cores, 8 threads, no SHA extensions) with Intel UHD Graphics |
| **OS** | Linux |
| **Toolchain** | zip-password-finder 0.6 release build; hashcat 6.2.5 with OpenCL |
| **Measured** | 2023-04-03 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Linux, macOS, Windows (CPU only) |
| **Install** | cargo install zip-password-finder (or release binaries, or the AUR package) |
| **Links** | [repository](https://github.com/agourlay/zip-password-finder) · [documentation](https://agourlay.github.io/brute-forcing-protected-zip-rust/) · [benchmark](https://agourlay.github.io/follow-up-cracking-zip-rust/) |

## Verdict

In its author's own comparison the default tool wins: hashcat found the same 4-character AES password in 23 s against about 54 s for zip-password-finder, and peaked at 49139 H/s, which the author puts at roughly 10x zip-password-finder's rate, on a laptop iGPU that hashcat said it couldn't fully use. zip-password-finder's advantage is ease of setup (one binary, no hash extraction, no OpenCL), not speed; the comparison has not been repeated since 2023.

**Why tier C:** First-party blog post with commands, versions and CPU stated, but each tool timed in a single run on a 4-character password, so hashcat's startup weighs heavily.

## Use it when

- You want to recover a ZIP or 7z password without setting up OpenCL drivers or extracting hashes with zip2john
- You only have a CPU and the password space is small (short passwords, known masks, a dictionary)

## Skip it when

- You have a GPU, or the password is longer than a few characters: hashcat was already 2x faster on a laptop iGPU and the author expects the gap to grow
- You need maximum throughput on ZipCrypto or 7z, where hashcat and John the Ripper have tuned kernels

## How it is fast

Candidates are generated and fed over a channel to one worker per physical core; each worker derives the AES key with PBKDF2-HMAC-SHA1, checks the 2-byte password verifier and only decrypts the archive on a match. SHA-1 dominates (up to 90% of CPU time per the post), so CPUs with SHA extensions and native builds help; there is no GPU path, which is where hashcat pulls ahead.

## What it costs

- CPU only
- Easier to use than hashcat: one command on the archive, no hash extraction

## Problems with the evidence

- One run per tool on a 4-character password: hashcat's 23 s includes several seconds of startup per length step, so the 2x understates its steady-state rate
- hashcat warned it could not use the full parallel power of the device; a discrete GPU would widen the gap
- The laptop CPU lacks SHA extensions, so zip-password-finder ran the software SHA-1 path
- Measured in April 2023 with version 0.6; the tool has gained 7z support and other changes since, without a new comparison

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-08</summary>

> 3 April 2023
>
> — [agourlay.github.io/follow-up-cracking-zip-rust/](https://agourlay.github.io/follow-up-cracking-zip-rust/)

> time ./zip-password-finder-0.2 -i ~/Workspace/blog-data/find-password-zip/secret.zip -c medium Using 4 workers to test passwords
>
> — [agourlay.github.io/follow-up-cracking-zip-rust/](https://agourlay.github.io/follow-up-cracking-zip-rust/)

> Password found 'ab12' real 0m54,262s
>
> — [agourlay.github.io/follow-up-cracking-zip-rust/](https://agourlay.github.io/follow-up-cracking-zip-rust/)

> 0.162.317 ± 0.22462.15962.4751.21 ± 0.01
>
> — [agourlay.github.io/follow-up-cracking-zip-rust/](https://agourlay.github.io/follow-up-cracking-zip-rust/)

> 0.651.619 ± 0.41251.32751.9111.00
>
> — [agourlay.github.io/follow-up-cracking-zip-rust/](https://agourlay.github.io/follow-up-cracking-zip-rust/)

> Model name: Intel(R) Core(TM) i7-10610U CPU @ 1.80GHz
>
> — [agourlay.github.io/follow-up-cracking-zip-rust/](https://agourlay.github.io/follow-up-cracking-zip-rust/)

> hashcat (v6.2.5) starting
>
> — [agourlay.github.io/follow-up-cracking-zip-rust/](https://agourlay.github.io/follow-up-cracking-zip-rust/)

> Device #1: Intel(R) UHD Graphics [0x9b41], 12640/25384 MB (2047 MB allocatable), 24MCU
>
> — [agourlay.github.io/follow-up-cracking-zip-rust/](https://agourlay.github.io/follow-up-cracking-zip-rust/)

> Speed.#1.........: 49139 H/s (101.71ms) @ Accel:16 Loops:999 Thr:16 Vec:1
>
> — [agourlay.github.io/follow-up-cracking-zip-rust/](https://agourlay.github.io/follow-up-cracking-zip-rust/)

> real 0m23,617s
>
> — [agourlay.github.io/follow-up-cracking-zip-rust/](https://agourlay.github.io/follow-up-cracking-zip-rust/)

> In any case, it found the password in 23 seconds, two times faster than zip-password-finder! At peak speed, it processed 49139 H/s which is roughly 10 times faster than zip-password-finder on my configuration.
>
> — [agourlay.github.io/follow-up-cracking-zip-rust/](https://agourlay.github.io/follow-up-cracking-zip-rust/)

> For this reason, I expect the difference between the two tools to be much larger with a larger password.
>
> — [agourlay.github.io/follow-up-cracking-zip-rust/](https://agourlay.github.io/follow-up-cracking-zip-rust/)

> Hashcat is a fantastic tool with great performance; it was however not easy to set up, so it may be reserved for advanced users.
>
> — [agourlay.github.io/follow-up-cracking-zip-rust/](https://agourlay.github.io/follow-up-cracking-zip-rust/)

> Computing the SHA1 for each candidate takes up to 90% of the total CPU time
>
> — [agourlay.github.io/follow-up-cracking-zip-rust/](https://agourlay.github.io/follow-up-cracking-zip-rust/)

> This means that hashcat cannot use the full parallel power of your device(s).
>
> — [agourlay.github.io/follow-up-cracking-zip-rust/](https://agourlay.github.io/follow-up-cracking-zip-rust/)

> `zip-password-finder` is a tool to find the password of protected ZIP and 7z archives.
>
> — [github.com/agourlay/zip-password-finder/blob/3498847b5e72e1fafce6ab…](https://github.com/agourlay/zip-password-finder/blob/3498847b5e72e1fafce6ab2bc50ee65a9efa9ff6/README.md)

</details>
