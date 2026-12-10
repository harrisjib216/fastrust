# fastmurmur3 (MurmurHash3 x64 128-bit)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Checksums and fast hashes](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> MurmurHash3 x64-128 in Rust; 8.4x faster than the murmur3 crate on one 43-byte constant, but its "fastest hash" claim is untested beyond that input.

| | |
|---|---|
| **Beats** | The murmur3 crate 0.5.1 (murmur3_x64_128) and the reference C MurmurHash3; fasthash 0.4.0, xxhash-rust 0.8.2 xxh3 and twox-hash 1.6.1 alongside |
| **Claimed result** | criterion medians hashing the one benchmark string, 'The quick brown fox jumps over the lazy dog': fastmurmur3 3.1215 ns; xxhash_rust::xxh3_64 5.1872 ns; xxhash_rust::xxh3_128 7.8271 ns; fasthash (Hash128_x64) 13.960 ns; murmur3c (reference C) 14.604 ns; murmur3 crate 26.163 ns; twox_hash Xxh3Hash64 126.46 ns; sha1 211.71 ns. README summary: xxh3_64 "1.66x slower", xxh3_128 "2.50x slower", fasthash "4.47x slower". fastmurmur3 is 8.4x faster than the murmur3 crate and 4.7x faster than the C reference (derived from page data). |
| **Workload** | Hash the static string "The quick brown fox jumps over the lazy dog" (43 bytes) once per iteration with each hasher; the input is not passed through black_box. |
| **Metric** | latency |
| **Toolchain** | criterion 0.3.5 (rustc version and profile not stated) |
| **Measured** | 2021-12 |
| **Last commit** | 2023-06-19 |
| **Platforms** | Any Rust target |
| **Install** | cargo add fastmurmur3 |
| **Links** | [repository](https://github.com/kurtbuilds/fastmurmur3) · [documentation](https://docs.rs/fastmurmur3) · [benchmark](https://github.com/kurtbuilds/fastmurmur3/blob/cd5591142a33a754cc684385bf69d9e349b562fe/README.md) |

## Verdict

The only published measurement hashes one 43-byte string that the benchmark does not hide from the optimiser: fastmurmur3 took 3.1 ns against 26.2 ns for the murmur3 crate and 14.6 ns for the C reference. That supports "faster than the murmur3 crate" on tiny keys, but the README's ranking above xxh3 (1.66x) and its "fastest" headline rest on that single constant input, which the author's own to-do list says is not enough.

**Why tier C:** First-party criterion benchmark in the repository; no CPU, OS or rustc version, one input, and the README lists the needed fixes as open work.

## Use it when

- You need MurmurHash3 x64-128 output (to match hashes already stored or produced by another system) and hash short keys from a slice
- You are replacing the murmur3 crate, whose Read-based API was 8.4x slower here

## Skip it when

- You just want a fast non-cryptographic hash: xxh3, rapidhash or foldhash have broad, independent benchmarks, and this one has a single input
- You need streaming or seeded hashing of large inputs, which the benchmark never measured

## How it is fast

A direct port of MurmurHash3_x64_128 over a byte slice: blocks are read as two u64 words, and the 0 to 15 byte tail is handled with a fall-through match instead of a loop. The murmur3 crate reads its input through std::io::Read from a Cursor, which costs a call per block.

## What it costs

- No streaming (Hasher) interface in the benchmark; the API hashes a whole slice to a u128
- Murmur3 is not collision-resistant against chosen inputs; it is not a DoS-safe HashMap hasher

## Problems with the evidence

- One 43-byte input that is a compile-time constant not wrapped in black_box, so the inlined Rust functions may be partly constant-folded while the C reference, called through FFI, cannot be
- The twox_hash rows build a streaming hasher per call, which likely explains their 126 to 137 ns rather than the xxh3 algorithm
- No hardware, OS or rustc version; numbers from December 2021
- The README itself lists more inputs, more seeds and linkage fairness as unfinished work before claiming it is the fastest
- The only independent figures come from a competitor and cover 8-byte keys only (see below)
- The author of the competing jamhash crate timed fastmurmur3 0.2.0 against xxhash-rust 0.8.15 xxh3_64 with criterion in August 2026 (AMD Ryzen 9 7945HX, rustc 1.97.1, LTO), hashing 14 fixed 8-byte keys passed through black_box: fastmurmur3 took 10.575 ns against 5.811 ns for XXH3, so with the constant-folding risk removed xxh3 was about 1.8x faster (derived from page data), reversing the README's ranking for that input size; the murmur3 crate was not in that run.

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-10</summary>

> `fastmurmur3` is, in my testing, the fastest implementation of Murmur3.
>
> — [github.com/kurtbuilds/fastmurmur3/blob/cd5591142a33a754cc684385bf69…](https://github.com/kurtbuilds/fastmurmur3/blob/cd5591142a33a754cc684385bf69d9e349b562fe/README.md)

> - `fastmurmur3` is the fastest. - `xxh3_64` is 1.66x slower and only has a 64-bit value. - `xxh3_128` is 2.50x slower. - `fasthash` contains the next fastest murmur3 implementation, but is still 4.47x slower than `fastmurmur3`.
>
> — [github.com/kurtbuilds/fastmurmur3/blob/cd5591142a33a754cc684385bf69…](https://github.com/kurtbuilds/fastmurmur3/blob/cd5591142a33a754cc684385bf69d9e349b562fe/README.md)

> fastmurmur3             time:   [3.0878 ns 3.1215 ns 3.1619 ns] xxhash_rust::xxh3_64    time:   [5.1473 ns 5.1872 ns 5.2456 ns] xxhash_rust::xxh3_128   time:   [7.8066 ns 7.8271 ns 7.8499 ns] fasthash                time:   [13.909 ns 13.960 ns 14.018 ns] murmur3c                time:   [14.529 ns 14.604 ns 14.684 ns] murmur3                 time:   [26.084 ns 26.163 ns 26.249 ns] twox_hash::Xxh3H…
>
> — [github.com/kurtbuilds/fastmurmur3/blob/cd5591142a33a754cc684385bf69…](https://github.com/kurtbuilds/fastmurmur3/blob/cd5591142a33a754cc684385bf69d9e349b562fe/README.md)

> - [ ] These benchmarks are run on a limited input set and with a limited seed set. These more extensive benchmarks need to happen before definitively making the claim that `fastmurmur3` is the fastest non-cryptographic hash function.
>
> — [github.com/kurtbuilds/fastmurmur3/blob/cd5591142a33a754cc684385bf69…](https://github.com/kurtbuilds/fastmurmur3/blob/cd5591142a33a754cc684385bf69d9e349b562fe/README.md)

> - [ ] I'm not sure if these benchmarks are unfair to the reference C implementation because of linkage (i.e. rust function gets fully inlined, whereas C implementation stays as a separate fn call because of linking algorithm).
>
> — [github.com/kurtbuilds/fastmurmur3/blob/cd5591142a33a754cc684385bf69…](https://github.com/kurtbuilds/fastmurmur3/blob/cd5591142a33a754cc684385bf69d9e349b562fe/README.md)

> static SOURCE: &'static [u8] = b"The quick brown fox jumps over the lazy dog";
>
> — [github.com/kurtbuilds/fastmurmur3/blob/cd5591142a33a754cc684385bf69…](https://github.com/kurtbuilds/fastmurmur3/blob/cd5591142a33a754cc684385bf69d9e349b562fe/bench/bench.rs)

> group.bench_function("fastmurmur3", |b| b.iter(||          fastmurmur3::hash(SOURCE)     ));
>
> — [github.com/kurtbuilds/fastmurmur3/blob/cd5591142a33a754cc684385bf69…](https://github.com/kurtbuilds/fastmurmur3/blob/cd5591142a33a754cc684385bf69d9e349b562fe/bench/bench.rs)

> let mut h = twox_hash::xxh3::Hash64::default();
>
> — [github.com/kurtbuilds/fastmurmur3/blob/cd5591142a33a754cc684385bf69…](https://github.com/kurtbuilds/fastmurmur3/blob/cd5591142a33a754cc684385bf69d9e349b562fe/bench/bench.rs)

> murmur3::murmur3_x64_128(&mut Cursor::new(SOURCE),0).unwrap()
>
> — [github.com/kurtbuilds/fastmurmur3/blob/cd5591142a33a754cc684385bf69…](https://github.com/kurtbuilds/fastmurmur3/blob/cd5591142a33a754cc684385bf69d9e349b562fe/bench/bench.rs)

> on an AMD Ryzen 9 7945HX used rustc 1.97.1 (LLVM 22.1.6), `x86_64-unknown-linux-gnu`, `opt-level=3`, LTO, and one codegen unit:
>
> — [github.com/St4NNi/jamhash/blob/c8f98c5cb2d169b765299bcfbb34d6446916…](https://github.com/St4NNi/jamhash/blob/c8f98c5cb2d169b765299bcfbb34d644691673c9/README.md)

> | XXH3 `xxh3_64`, pre-encoded big-endian `u64` | 5.811 ns | 5.807–5.824 ns | 172.07 million/s | | fastmurmur3 `murmur3_x64_128`, low 64 bits, pre-encoded, seed 42 | 10.575 ns | 10.523–10.609 ns | 94.56 million/s |
>
> — [github.com/St4NNi/jamhash/blob/c8f98c5cb2d169b765299bcfbb34d6446916…](https://github.com/St4NNi/jamhash/blob/c8f98c5cb2d169b765299bcfbb34d644691673c9/README.md)

> Input selection and byte encoding were outside the measured operation, and inputs and outputs passed through `black_box`.
>
> — [github.com/St4NNi/jamhash/blob/c8f98c5cb2d169b765299bcfbb34d6446916…](https://github.com/St4NNi/jamhash/blob/c8f98c5cb2d169b765299bcfbb34d644691673c9/README.md)

> fastmurmur3 = "0.2.0" xxhash-rust = { version = "0.8.15", features = ["xxh3"] }
>
> — [github.com/St4NNi/jamhash/blob/c8f98c5cb2d169b765299bcfbb34d6446916…](https://github.com/St4NNi/jamhash/blob/c8f98c5cb2d169b765299bcfbb34d644691673c9/Cargo.toml)

</details>
