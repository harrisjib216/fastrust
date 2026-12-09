# derive_hash_fast (whole-struct hashing, against #[derive(Hash)])

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Hashers for maps and sets](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Hash a padding-free struct as one byte slice instead of field by field: 1.6-7x faster with std's hasher and up to about 56x on slices of newtypes.

| | |
|---|---|
| **Beats** | #[derive(Hash)], which feeds each field and slice element to the hasher separately |
| **Claimed result** | Criterion means, derive_hash_fast vs #[derive(Hash)]: std DefaultHasher compound 128-bit struct 8.0857 ns vs 13.003 ns, slice of compound 64-bit structs 966.94 ns vs 6.9994 µs; rapidhash slice of Newtype(u8) length 1024 30.039 ns vs 1.6762 µs; FxHasher slice of Newtype(u8) length 4 2.6066 ns vs 1.8760 ns (slower) |
| **Workload** | Hashing compound structs of 64-160 bits, slices of such structs and slices of a u8 newtype (length 4 and 1024) with std DefaultHasher, ahash, rapidhash, FxHasher and xxh3 |
| **Metric** | time per hash (Criterion mean) |
| **Measured** | 2025-08 |
| **Last commit** | 2025-08-18 |
| **Platforms** | Any Rust target |
| **Install** | cargo add derive_hash_fast |
| **Links** | [repository](https://github.com/Shnatsel/rust_derive_hash_fast) · [documentation](https://docs.rs/derive_hash_fast) · [benchmark](https://shnatsel.github.io/derive_hash_benchmark_report/report/) |

## Verdict

In the published Criterion run, hashing a 128-bit compound struct with std's DefaultHasher took 8.09 ns instead of 13.00 ns (1.6x), a slice of 64-bit structs 0.97 µs instead of 7.00 µs (7.2x), and with rapidhash a 1,024-element slice of a u8 newtype 30.0 ns instead of 1.68 µs (about 56x; derived from page data). The README flags the one exception, which the data confirm: with FxHasher a 4-byte slice is slower (2.61 ns vs 1.88 ns). The author also notes bytemuck's and zerocopy's own ByteHash derives perform about the same.

**Why tier C:** First-party; the benchmark suite is in the repository and full Criterion reports are published, but the machine and rustc version are not stated.

## Use it when

- Hot hash maps or sets keyed by plain-old-data structs, or by slices of them

## Skip it when

- Types with padding, pointers or fields whose equality is not bitwise
- Very short slices hashed with FxHasher

## How it is fast

Types proven padding-free by bytemuck or zerocopy are hashed as a single byte slice (one write call, and one call for a whole slice of them), letting the hasher use its bulk path instead of per-field writes with length prefixes.

## What it costs

- Requires a bytemuck or zerocopy derive on the type

## Problems with the evidence

- Hash values differ from #[derive(Hash)] (and between endiannesses)
- No hardware stated
- bytemuck/zerocopy ByteHash derives are about as fast

## Evidence

<details>
<summary>20 quotes from the sources, checked 2026-12-09</summary>

> **TL;DR:** `#[derive(Hash)]` hashes your struct fields and slice elements one by one, which is slow. This crate hashes the entire struct at once, which is much faster.
>
> — [github.com/Shnatsel/rust_derive_hash_fast/blob/7b767ead674d07472028…](https://github.com/Shnatsel/rust_derive_hash_fast/blob/7b767ead674d074720288148fcc4199d9ce07d9d/README.md)

> I've published the raw results from a run [here](https://shnatsel.github.io/derive_hash_benchmark_report/report/)
>
> — [github.com/Shnatsel/rust_derive_hash_fast/blob/7b767ead674d07472028…](https://github.com/Shnatsel/rust_derive_hash_fast/blob/7b767ead674d074720288148fcc4199d9ce07d9d/README.md)

> If you are hashing a very short slice (64 bits or less) and you're using a function with a fast fixed-size path and slow variable-sized path (pretty much only `rustc_hash::FxHasher`), this approach may be slower.
>
> — [github.com/Shnatsel/rust_derive_hash_fast/blob/7b767ead674d07472028…](https://github.com/Shnatsel/rust_derive_hash_fast/blob/7b767ead674d074720288148fcc4199d9ce07d9d/README.md)

> their performance when used in a `HashSet` is mostly identical to this crate
>
> — [github.com/Shnatsel/rust_derive_hash_fast/blob/7b767ead674d07472028…](https://github.com/Shnatsel/rust_derive_hash_fast/blob/7b767ead674d074720288148fcc4199d9ce07d9d/README.md)

> Mean 12.986 ns 13.003 ns 13.020 ns
>
> — [shnatsel.github.io/derive_hash_benchmark_report/std__hash__DefaultH…](https://shnatsel.github.io/derive_hash_benchmark_report/std__hash__DefaultHasher/Compound%20128-bit%20struct%20with%20%5Bderive%28Hash%29%5D/report/index.html)

> std::hash::DefaultHasher/Compound 128-bit struct with [derive(Hash)]
>
> — [shnatsel.github.io/derive_hash_benchmark_report/std__hash__DefaultH…](https://shnatsel.github.io/derive_hash_benchmark_report/std__hash__DefaultHasher/Compound%20128-bit%20struct%20with%20%5Bderive%28Hash%29%5D/report/index.html)

> Mean 8.0776 ns 8.0857 ns 8.0937 ns
>
> — [shnatsel.github.io/derive_hash_benchmark_report/std__hash__DefaultH…](https://shnatsel.github.io/derive_hash_benchmark_report/std__hash__DefaultHasher/Compound%20128-bit%20struct%20with%20derive_hash_fast_zerocopy/report/index.html)

> std::hash::DefaultHasher/Compound 128-bit struct with derive_hash_fast_zerocopy
>
> — [shnatsel.github.io/derive_hash_benchmark_report/std__hash__DefaultH…](https://shnatsel.github.io/derive_hash_benchmark_report/std__hash__DefaultHasher/Compound%20128-bit%20struct%20with%20derive_hash_fast_zerocopy/report/index.html)

> Mean 6.9935 µs 6.9994 µs 7.0050 µs
>
> — [shnatsel.github.io/derive_hash_benchmark_report/std__hash__DefaultH…](https://shnatsel.github.io/derive_hash_benchmark_report/std__hash__DefaultHasher/Slice%20of%20compound%2064-bit%20structs%20with%20%5Bderive%28Hash%29%5D/report/index.html)

> std::hash::DefaultHasher/Slice of compound 64-bit structs with [derive(Hash)]
>
> — [shnatsel.github.io/derive_hash_benchmark_report/std__hash__DefaultH…](https://shnatsel.github.io/derive_hash_benchmark_report/std__hash__DefaultHasher/Slice%20of%20compound%2064-bit%20structs%20with%20%5Bderive%28Hash%29%5D/report/index.html)

> Mean 966.39 ns 966.94 ns 967.64 ns
>
> — [shnatsel.github.io/derive_hash_benchmark_report/std__hash__DefaultH…](https://shnatsel.github.io/derive_hash_benchmark_report/std__hash__DefaultHasher/Slice%20of%20compound%2064-bit%20structs%20with%20derive_hash_fast_zerocopy/report/index.html)

> std::hash::DefaultHasher/Slice of compound 64-bit structs with derive_hash_fast_zerocopy
>
> — [shnatsel.github.io/derive_hash_benchmark_report/std__hash__DefaultH…](https://shnatsel.github.io/derive_hash_benchmark_report/std__hash__DefaultHasher/Slice%20of%20compound%2064-bit%20structs%20with%20derive_hash_fast_zerocopy/report/index.html)

> Mean 1.6745 µs 1.6762 µs 1.6781 µs
>
> — [shnatsel.github.io/derive_hash_benchmark_report/rapidhash__RapidHas…](https://shnatsel.github.io/derive_hash_benchmark_report/rapidhash__RapidHasher/Slice%20of%20Newtype%28u8%29%20with%20%5Bderive%28Hash%29%5D%2C%20length%201024/report/index.html)

> rapidhash::RapidHasher/Slice of Newtype(u8) with [derive(Hash)], length 1024
>
> — [shnatsel.github.io/derive_hash_benchmark_report/rapidhash__RapidHas…](https://shnatsel.github.io/derive_hash_benchmark_report/rapidhash__RapidHasher/Slice%20of%20Newtype%28u8%29%20with%20%5Bderive%28Hash%29%5D%2C%20length%201024/report/index.html)

> Mean 29.944 ns 30.039 ns 30.133 ns
>
> — [shnatsel.github.io/derive_hash_benchmark_report/rapidhash__RapidHas…](https://shnatsel.github.io/derive_hash_benchmark_report/rapidhash__RapidHasher/Slice%20of%20Newtype%28u8%29%20with%20derive_hash_fast_zerocopy%2C%20length%201024/report/index.html)

> rapidhash::RapidHasher/Slice of Newtype(u8) with derive_hash_fast_zerocopy, length 1024
>
> — [shnatsel.github.io/derive_hash_benchmark_report/rapidhash__RapidHas…](https://shnatsel.github.io/derive_hash_benchmark_report/rapidhash__RapidHasher/Slice%20of%20Newtype%28u8%29%20with%20derive_hash_fast_zerocopy%2C%20length%201024/report/index.html)

> Mean 1.8748 ns 1.8760 ns 1.8771 ns
>
> — [shnatsel.github.io/derive_hash_benchmark_report/rustc_hash__FxHashe…](https://shnatsel.github.io/derive_hash_benchmark_report/rustc_hash__FxHasher/Slice%20of%20Newtype%28u8%29%20with%20%5Bderive%28Hash%29%5D%2C%20length%204/report/index.html)

> rustc_hash::FxHasher/Slice of Newtype(u8) with [derive(Hash)], length 4
>
> — [shnatsel.github.io/derive_hash_benchmark_report/rustc_hash__FxHashe…](https://shnatsel.github.io/derive_hash_benchmark_report/rustc_hash__FxHasher/Slice%20of%20Newtype%28u8%29%20with%20%5Bderive%28Hash%29%5D%2C%20length%204/report/index.html)

> Mean 2.6059 ns 2.6066 ns 2.6075 ns
>
> — [shnatsel.github.io/derive_hash_benchmark_report/rustc_hash__FxHashe…](https://shnatsel.github.io/derive_hash_benchmark_report/rustc_hash__FxHasher/Slice%20of%20Newtype%28u8%29%20with%20derive_hash_fast_zerocopy%2C%20length%204/report/index.html)

> rustc_hash::FxHasher/Slice of Newtype(u8) with derive_hash_fast_zerocopy, length 4
>
> — [shnatsel.github.io/derive_hash_benchmark_report/rustc_hash__FxHashe…](https://shnatsel.github.io/derive_hash_benchmark_report/rustc_hash__FxHasher/Slice%20of%20Newtype%28u8%29%20with%20derive_hash_fast_zerocopy%2C%20length%204/report/index.html)

</details>
