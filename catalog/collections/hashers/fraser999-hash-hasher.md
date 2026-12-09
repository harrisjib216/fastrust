# hash_hasher (pass-through Hasher for already-hashed keys)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Hashers for maps and sets](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0 OR MIT` · 🟢 active

> A Hasher that just XORs the last 8 bytes of the key into a u64, for keys that are already hashes; HashSet inserts of random digests were 2.8x to 4.8x faster than with the default SipHash.

| | |
|---|---|
| **Beats** | std HashSet with its default RandomState (SipHash-1-3); fnv's FnvHasher as a second comparison |
| **Claimed result** | Inserting the same 32 random keys into a HashSet each iteration, default hasher vs hash_hasher: SHA-1 digests 381.28 vs 97.50 ns/iter; SHA-256 407.91 vs 90.92 ns/iter; SHA-512 541.99 vs 190.27 ns/iter; random u64 265.87 vs 55.40 ns/iter. FNV took 281.13, 823.43, 1,338.65 and 113.35 ns/iter on the same sets. That is 3.9x, 4.5x, 2.8x and 4.8x faster than the default hasher, and 2.0x to 9.1x faster than FNV (derived from page data). |
| **Workload** | libtest benches: 32 random keys (SHA-1, SHA-256 and SHA-512 sized byte arrays, or u64) inserted into a pre-sized HashSet on every iteration, so after the first pass each insert finds the key already present; plus hashing the 32 keys alone |
| **Metric** | time (ns per iteration, libtest bench) |
| **Toolchain** | nightly-2025-05-14 (benches/rust-toolchain.toml), cargo bench with #![feature(test)] |
| **Measured** | 2025-06 |
| **Last commit** | 2025-06-25 |
| **Platforms** | All Rust targets with std; no unsafe code |
| **Install** | cargo add hash_hasher |
| **Links** | [repository](https://github.com/Fraser999/Hash-Hasher) · [documentation](https://docs.rs/hash_hasher) · [benchmark](https://github.com/Fraser999/Hash-Hasher/blob/d914e55d2864e2a17c6b095ab48498b234dcf2ba/README.md) |

## Verdict

For keys that are already uniformly random (SHA digests, random u64s), inserting into a HashSet was 2.8x to 4.8x faster than with the default hasher, which holds up given how little the hasher does. But the README's hash-only rows are not measurements: every hasher, the default included, reports 0.18 ns for 32 hashes of random u64s, so the work was optimised away; and the speed comes from doing no mixing, which is only safe when keys are already hashes.

**Why tier C:** First-party libtest benchmarks with public code and a pinned nightly toolchain; the README says sample figures come from GitHub Actions CI, so the machine is an unspecified hosted runner, and no repeat runs or other hashers are shown.

## Use it when

- Map keys are cryptographic digests, content hashes or other values that are already uniformly random, such as a content-addressed store or a cache keyed by SHA-256
- You also want iteration order to repeat when the same keys are inserted in the same order, which the README lists as a second benefit

## Skip it when

- Keys are integers, strings or anything not already random: with no mixing, structured keys collide badly
- Keys can be chosen by an attacker; there is no DoS resistance
- You just want a fast general hasher; rustc-hash or foldhash mix the key and were not compared here

## How it is fast

write() folds at most the last eight bytes of its input into the state with shifts and XOR, and finish() returns the state: no rounds, no multiply, no key. For a SHA digest or a random u64 those bytes are already uniformly distributed, so the table still spreads well, and the per-key cost of SipHash disappears.

## What it costs

- No mixing and no random key: correctness of the table's distribution depends entirely on the keys already being random
- Only the last eight bytes written are used, so keys that share their tail collide

## Problems with the evidence

- The hash-only rows in the README are not usable: hash_sip_hashes_using_default_hasher, _fnv_hasher and _hash_hasher all report 0.18 ns/iter for 32 hashes, as do the hash_hasher rows for SHA digests, which means the compiler removed the work; only the insert rows compare like with like
- The insert benchmark re-inserts the same 32 keys every iteration, so after the first pass it measures hashing plus a lookup that finds the key, not growth of a table
- Only SipHash (std default) and FNV are compared; no modern general-purpose hasher
- First-party; machine not named beyond a CI runner

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-08</summary>

> The provided hasher does minimal work under the assumption that the input data is already suitable for use as a key in a `HashSet` or `HashMap`.
>
> — [github.com/Fraser999/Hash-Hasher/blob/d914e55d2864e2a17c6b095ab4849…](https://github.com/Fraser999/Hash-Hasher/blob/d914e55d2864e2a17c6b095ab48498b234dcf2ba/README.md)

> A benchmark suite is included and sample figures can be found in the [CI results](https://github.com/Fraser999/Hash-Hasher/actions/workflows/ci.yml) in the `benchmarks-and-checks` job under the `Run benchmarks` step.
>
> — [github.com/Fraser999/Hash-Hasher/blob/d914e55d2864e2a17c6b095ab4849…](https://github.com/Fraser999/Hash-Hasher/blob/d914e55d2864e2a17c6b095ab48498b234dcf2ba/README.md)

> test hash_sip_hashes_using_default_hasher            ... bench:           0.18 ns/iter (+/- 0.01) test hash_sip_hashes_using_fnv_hasher                ... bench:           0.18 ns/iter (+/- 0.01) test hash_sip_hashes_using_hash_hasher               ... bench:           0.18 ns/iter (+/- 0.01) test insert_sha1s_into_fnv_set                       ... bench:         281.13 ns/iter (+/- 5.70) test ins…
>
> — [github.com/Fraser999/Hash-Hasher/blob/d914e55d2864e2a17c6b095ab4849…](https://github.com/Fraser999/Hash-Hasher/blob/d914e55d2864e2a17c6b095ab48498b234dcf2ba/README.md)

> const COUNT: usize = 32;
>
> — [github.com/Fraser999/Hash-Hasher/blob/d914e55d2864e2a17c6b095ab4849…](https://github.com/Fraser999/Hash-Hasher/blob/d914e55d2864e2a17c6b095ab48498b234dcf2ba/benches/utils/mod.rs)

> pub type Digest = u64;
>
> — [github.com/Fraser999/Hash-Hasher/blob/d914e55d2864e2a17c6b095ab4849…](https://github.com/Fraser999/Hash-Hasher/blob/d914e55d2864e2a17c6b095ab48498b234dcf2ba/benches/utils/sip.rs)

> channel = "nightly-2025-05-14"
>
> — [github.com/Fraser999/Hash-Hasher/blob/d914e55d2864e2a17c6b095ab4849…](https://github.com/Fraser999/Hash-Hasher/blob/d914e55d2864e2a17c6b095ab48498b234dcf2ba/benches/rust-toolchain.toml)

> self.0 ^= u64::from(*item) << (index * 8);
>
> — [github.com/Fraser999/Hash-Hasher/blob/d914e55d2864e2a17c6b095ab4849…](https://github.com/Fraser999/Hash-Hasher/blob/d914e55d2864e2a17c6b095ab48498b234dcf2ba/src/lib.rs)

</details>
