# blake3-rb (Digest::Blake3 for Ruby on the blake3 crate)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Ruby gems](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (blake3 crate; Ruby extension through rb-sys)` · `MIT` · 🟢 active

> Shopify's Digest-compatible BLAKE3 for Ruby; hashes about 9x faster than Digest::SHA1/MD5 and 26x faster than Digest::SHA256, but that compares different algorithms.

| | |
|---|---|
| **Beats** | Ruby's digest standard library: Digest::SHA256, Digest::SHA1 and Digest::MD5 |
| **Claimed result** | x86_64-linux, i/s over the four inputs: Digest::Blake3 5698.2, Digest::SHA1 612.2 (9.31x slower), Digest::MD5 586.0 (9.72x slower), Digest::SHA256 215.3 (26.47x slower) |
| **Workload** | benchmark-ips: each iteration creates a digest object, feeds it 'hello world', a 56-byte string, a 45 KB string and 1 MiB of 'a', and takes the digest; same loop for SHA1, SHA256, MD5 and BLAKE3. |
| **Metric** | throughput |
| **Hardware** | x86_64 (CPU not stated) |
| **OS** | Linux |
| **Toolchain** | Ruby version not stated; blake3 crate 1.5 via rb-sys, release build |
| **Measured** | 2023-10-11 |
| **Last commit** | 2026-02-20 |
| **Platforms** | CRuby 3.2+; prebuilt binaries for common platforms |
| **Install** | gem 'blake3-rb' (require "digest/blake3"; Digest::Blake3.hexdigest(data)) |
| **Links** | [repository](https://github.com/Shopify/blake3-ruby) · [documentation](https://rubygems.org/gems/blake3-rb) · [benchmark](https://github.com/Shopify/blake3-ruby/blob/d8ebb1fa15aa3dd539920c4727df11e5888b7be9/README.md) |

## Verdict

The README's 9.31x to 26.47x is a comparison between different hash functions, not between two implementations of one: Digest::Blake3 hashes the benchmark's inputs (about 1.1 MB per iteration) at 5,698 i/s against SHA256's 215, SHA1's 612 and MD5's 586. That is a fair reason to pick BLAKE3 where you control the algorithm, but it is no speedup for code that must produce SHA-256 or MD5, and it isn't measured against another BLAKE3 gem. No Ruby version or CPU is given, and the table dates from 2023.

**Why tier C:** First-party; the bench script is in the repository but the README gives only x86_64-linux, with no CPU or Ruby version; the table dates from October 2023.

## Use it when

- You choose the hash (content addressing, cache keys, deduplication, file checksums) and hashing large data shows in profiles
- You want a Digest::Base-compatible object (update, <<, file) for BLAKE3

## Skip it when

- A protocol or stored data requires SHA-256, SHA-1 or MD5: switching algorithms is not a drop-in speedup
- Inputs are tiny, where per-call overhead rather than hashing dominates

## How it is fast

BLAKE3 is designed for speed: it processes 1 KiB chunks in a Merkle tree, so the blake3 crate hashes several chunks at once with SSE4.1/AVX2/AVX-512 or NEON. SHA-256, SHA-1 and MD5 are serial Merkle-Damgard constructions, so each message is one dependent chain of compression calls that can't be spread across SIMD lanes that way.

## What it costs

- Native extension dependency
- BLAKE3 digests are not interchangeable with SHA-2 digests in existing data or protocols

## Problems with the evidence

- Algorithm-versus-algorithm comparison; no comparison with another BLAKE3 gem or with OpenSSL::Digest
- Bench machine and Ruby version are not stated, the numbers are from October 2023, and results are dominated by the 1 MiB input

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> Here are some benchmarks comparing this gem with other digests on `x86_64-linux`:
>
> — [github.com/Shopify/blake3-ruby/blob/d8ebb1fa15aa3dd539920c4727df11e…](https://github.com/Shopify/blake3-ruby/blob/d8ebb1fa15aa3dd539920c4727df11e5888b7be9/README.md)

> Digest::Blake3:     5698.2 i/s         Digest::SHA1:      612.2 i/s - 9.31x  slower          Digest::MD5:      586.0 i/s - 9.72x  slower       Digest::SHA256:      215.3 i/s - 26.47x  slower
>
> — [github.com/Shopify/blake3-ruby/blob/d8ebb1fa15aa3dd539920c4727df11e…](https://github.com/Shopify/blake3-ruby/blob/d8ebb1fa15aa3dd539920c4727df11e5888b7be9/README.md)

> "a much longer string that exceeds one block " * 1024,   "a" * 1024 * 1024,
>
> — [github.com/Shopify/blake3-ruby/blob/d8ebb1fa15aa3dd539920c4727df11e…](https://github.com/Shopify/blake3-ruby/blob/d8ebb1fa15aa3dd539920c4727df11e5888b7be9/bench/string.rb)

> system("bundle exec rake compile:release")
>
> — [github.com/Shopify/blake3-ruby/blob/d8ebb1fa15aa3dd539920c4727df11e…](https://github.com/Shopify/blake3-ruby/blob/d8ebb1fa15aa3dd539920c4727df11e5888b7be9/bench/string.rb)

</details>
