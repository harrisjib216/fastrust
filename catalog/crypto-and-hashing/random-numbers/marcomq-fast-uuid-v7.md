# fast-uuid-v7 (UUID v7 generation)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Random numbers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> UUID v7 from a thread-local SmallRng: 180x faster than uuid's default OS-RNG now_v7, 8x with uuid's fast-rng, and without its ordering guarantee.

| | |
|---|---|
| **Beats** | uuid 1.x Uuid::now_v7() with its default OS random number generator; also uuid with the fast-rng feature |
| **Claimed result** | README (Apple M1): "**`gen_id` is around ~180x faster** (7.9ns vs 1.43µs)"; "**`gen_id_str` is around ~135x faster** than `Uuid::now_v7().to_string()` (11ns vs 1.5µs)"; against uuid with fast-rng, "about 8x faster for `u128` and 11x faster for strings in earlier measurements". Earlier README: "8 times faster for `uint128` (4.8ns vs 39ns) and 11 times faster for `&str` generation (6.8ns vs 73ns)". |
| **Workload** | Criterion: generate one UUID v7 per iteration as u128 or as a 36-character string, against Uuid::now_v7() and Uuid::now_v7().to_string() from the uuid crate (v7 feature, default RNG). |
| **Metric** | time per ID (criterion) |
| **Hardware** | Apple M1 |
| **Toolchain** | criterion (rustc version not stated) |
| **Measured** | 2026-11 |
| **Last commit** | 2026-11-10 |
| **Platforms** | Any std target; Python and Node bindings |
| **Install** | cargo add fast-uuid-v7 |
| **Links** | [repository](https://github.com/marcomq/fast-uuid-v7) · [documentation](https://docs.rs/fast-uuid-v7) · [benchmark](https://github.com/marcomq/fast-uuid-v7/blob/e2a6c30f7f8ee52d2152f46112555821d3a99a2c/README.md) |

## Verdict

The ~180x is real on its own terms (7.9 ns against 1.43 µs on an Apple M1) but mostly measures the random source: uuid's default reads the operating system's generator for every ID, fast-uuid-v7 uses a thread-local SmallRng. With uuid's fast-rng feature the gap was 8x for u128 (4.8 ns against 39 ns) and 11x for strings in an earlier README. The two also promise different things: uuid's now_v7 orders every UUID in the process through a shared context, gen_id orders nothing within a millisecond.

**Why tier C:** First-party criterion benchmarks in the repository with the CPU named; no OS or toolchain, and the fast-rng figures come from an earlier README on an unnamed machine.

## Use it when

- You generate millions of UUID v7 identifiers per second (message IDs, trace IDs) and the uuid crate shows up in profiles
- You do not need cryptographically unpredictable IDs or process-wide ordering (or you use its per-thread counter or SequentialGenerator variants)

## Skip it when

- IDs must be unguessable (session tokens, capability URLs): SmallRng is not a cryptographic generator
- Enabling uuid's fast-rng feature already removes the bottleneck for your rate

## How it is fast

Each thread keeps an OS-seeded SmallRng and a cached millisecond timestamp, so an ID is a timestamp read, one 64-bit random draw and some bit packing, with no lock and no system call; strings are formatted with SIMD hex into a stack buffer. uuid's now_v7 by default asks the OS generator for random bytes on every call and goes through a process-wide context that keeps IDs ordered.

## What it costs

- Weaker randomness source; must call reseed() after fork
- gen_id_with_count trades 18 random bits for per-thread monotonicity

## Problems with the evidence

- The 180x compares a non-cryptographic RNG against the OS RNG; the like-for-like gap with uuid's fast-rng was about 8x
- uuid's now_v7 guarantees process-wide ordering; gen_id does not, even within a thread
- Single machine (Apple M1); first-party

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-08</summary>

> The numbers below were measured locally on an Apple M1 and vary by hardware; see [Benchmarking](#benchmarking) to measure them on yours.
>
> — [github.com/marcomq/fast-uuid-v7/blob/e2a6c30f7f8ee52d2152f461125558…](https://github.com/marcomq/fast-uuid-v7/blob/e2a6c30f7f8ee52d2152f46112555821d3a99a2c/README.md)

> *   **`gen_id` is around ~180x faster** (7.9ns vs 1.43µs). *   **`gen_id_str` is around ~135x faster** than `Uuid::now_v7().to_string()` (11ns vs 1.5µs).
>
> — [github.com/marcomq/fast-uuid-v7/blob/e2a6c30f7f8ee52d2152f461125558…](https://github.com/marcomq/fast-uuid-v7/blob/e2a6c30f7f8ee52d2152f46112555821d3a99a2c/README.md)

> With the `fast-rng` feature of the `uuid` crate the gap is smaller, but `fast-uuid-v7` was still about 8x faster for `u128` and 11x faster for strings in earlier measurements.
>
> — [github.com/marcomq/fast-uuid-v7/blob/e2a6c30f7f8ee52d2152f461125558…](https://github.com/marcomq/fast-uuid-v7/blob/e2a6c30f7f8ee52d2152f46112555821d3a99a2c/README.md)

> The `gen_id*` functions use thread-local state and an OS-seeded `SmallRng`, so they generate IDs without locks
>
> — [github.com/marcomq/fast-uuid-v7/blob/e2a6c30f7f8ee52d2152f461125558…](https://github.com/marcomq/fast-uuid-v7/blob/e2a6c30f7f8ee52d2152f46112555821d3a99a2c/README.md)

> *   **Cons**: IDs generated within the same millisecond on the same thread are not guaranteed to be monotonic (they will be random).
>
> — [github.com/marcomq/fast-uuid-v7/blob/e2a6c30f7f8ee52d2152f461125558…](https://github.com/marcomq/fast-uuid-v7/blob/e2a6c30f7f8ee52d2152f46112555821d3a99a2c/README.md)

> 8 times faster for `uint128` (4.8ns vs 39ns) and 11 times faster for `&str` generation (6.8ns vs 73ns).
>
> — [github.com/marcomq/fast-uuid-v7/blob/eb04b826dc4c69aee128095db54fe7…](https://github.com/marcomq/fast-uuid-v7/blob/eb04b826dc4c69aee128095db54fe7a7f3272b0b/README.md)

> c.bench_function("uuid_now_v7", |b| b.iter(|| Uuid::now_v7()));
>
> — [github.com/marcomq/fast-uuid-v7/blob/e2a6c30f7f8ee52d2152f461125558…](https://github.com/marcomq/fast-uuid-v7/blob/e2a6c30f7f8ee52d2152f46112555821d3a99a2c/benches/benchmark.rs)

> crate::timestamp::context::shared_context_v7(),
>
> — [github.com/uuid-rs/uuid/blob/a6f3723917bc8b40fb740b5a6177514682e24b…](https://github.com/uuid-rs/uuid/blob/a6f3723917bc8b40fb740b5a6177514682e24b80/src/v7.rs)

> guaranteed to be ordered by their creation.
>
> — [github.com/uuid-rs/uuid/blob/a6f3723917bc8b40fb740b5a6177514682e24b…](https://github.com/uuid-rs/uuid/blob/a6f3723917bc8b40fb740b5a6177514682e24b80/src/v7.rs)

</details>
