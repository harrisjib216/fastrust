# intern-mint (byte-slice interning, against internment)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Small vectors and strings](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Byte-slice interner that is 1.2-1.8x faster than internment as a HashMap key under multi-threaded load.

| | |
|---|---|
| **Beats** | internment 0.8 (Arc interning) and intern-arc 0.6, used as HashMap keys |
| **Claimed result** | Multi-threaded intern/insert/get benchmark: 1.22x faster than internment and 4.19x faster than intern-arc (M4 MacBook Air); 1.77x and 52.36x (i7-1260P) |
| **Workload** | One thread per core interning a pool of random strings, inserting them into a per-thread std HashMap twice, then cloning and looking up every key |
| **Metric** | relative time (Criterion) |
| **Hardware** | Apple M4 MacBook Air (base model); Intel Core i7-1260P |
| **Last commit** | 2026-11-11 |
| **Platforms** | Any Rust target with std |
| **Install** | cargo add intern-mint |
| **Links** | [repository](https://github.com/sweet-security/intern-mint) · [documentation](https://docs.rs/intern-mint) · [benchmark](https://github.com/sweet-security/intern-mint/blob/0035daa12f1b179cfbd6c09b9d8bf93884599521/README.md) |

## Verdict

In the repository's multi-threaded benchmark (one thread per core, each interning a pool of random strings into its own HashMap, then updating and reading through the interned keys), intern-mint was 1.22x faster than internment on an M4 MacBook Air and 1.77x on an i7-1260P. The 4-52x margins are against intern-arc, which the author notes holds a single mutex for the whole pool.

**Why tier C:** First-party; the Criterion harness and competitor versions are public and two machines are named, but only ratios are published (no times), with no rustc version.

## Use it when

- Many threads intern overlapping strings or byte slices used as map keys

## Skip it when

- Single-threaded interning where an arena interner (lasso, string-interner) is simpler

## How it is fast

Each slice is one allocation with its length, hash and handle count in a header, referenced by a single thin pointer; hashing and equality on interned keys use the pointer, the global pool is split into DashMap-style shards to cut lock contention, and clone/drop only touch the atomic count (the last drop locks one shard).

## What it costs

- Interned values are reference-counted and freed when unused, which costs atomic operations on clone/drop

## Problems with the evidence

- Only ratios published; one benchmark shape
- The large multipliers are against intern-arc's single global mutex

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> The benchmark runs multi-threaded (one thread per available core) and uses per-thread standard's hash-maps to insert, modify, and get values using interned keys.
>
> — [github.com/sweet-security/intern-mint/blob/0035daa12f1b179cfbd6c09b…](https://github.com/sweet-security/intern-mint/blob/0035daa12f1b179cfbd6c09b9d8bf93884599521/README.md)

> On my personal machine (base model M4 MacBook Air), `intern-mint` performed 1.22x faster than `internment`, and 4.19x faster than `intern-arc`.
>
> — [github.com/sweet-security/intern-mint/blob/0035daa12f1b179cfbd6c09b…](https://github.com/sweet-security/intern-mint/blob/0035daa12f1b179cfbd6c09b9d8bf93884599521/README.md)

> On my work machine (12th Gen Intel i7-1260P), `intern-mint` performed 1.77x faster than `internment`, and 52.36x faster than `intern-arc`.
>
> — [github.com/sweet-security/intern-mint/blob/0035daa12f1b179cfbd6c09b…](https://github.com/sweet-security/intern-mint/blob/0035daa12f1b179cfbd6c09b9d8bf93884599521/README.md)

> `intern-arc` has a single mutex for the entire interned pool.
>
> — [github.com/sweet-security/intern-mint/blob/0035daa12f1b179cfbd6c09b…](https://github.com/sweet-security/intern-mint/blob/0035daa12f1b179cfbd6c09b9d8bf93884599521/README.md)

> internment = { version = "0.8.6", default-features = false, features = ["arc"] }
>
> — [github.com/sweet-security/intern-mint/blob/0035daa12f1b179cfbd6c09b…](https://github.com/sweet-security/intern-mint/blob/0035daa12f1b179cfbd6c09b9d8bf93884599521/Cargo.toml)

</details>
