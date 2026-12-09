# hyperid (counter-based id generator)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Random numbers](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🔴 abandoned

> Port of the JavaScript hyperid: a random UUID base plus a u8 counter; its 180x win over Uuid::new_v4 comes from calling the RNG once per 256 ids.

| | |
|---|---|
| **Beats** | uuid 0.8 Uuid::new_v4() |
| **Claimed result** | hyperid 9 ns/iter vs uuid 1,657 ns/iter |
| **Workload** | Generate one id per iteration |
| **Metric** | ns per iteration (bencher) |
| **Last commit** | 2021-08-14 |
| **Platforms** | Any Rust target |
| **Install** | cargo add hyperid |
| **Links** | [repository](https://github.com/allevo/hyperid-rs) · [documentation](https://docs.rs/hyperid) · [benchmark](https://github.com/allevo/hyperid-rs/blob/710e2e49db1ab83f432188f174e746a80262eb26/README.md) |

## Verdict

The 9 ns vs 1,657 ns comparison is not like for like. hyperid increments a u8 counter and draws a fresh random UUID only once every 256 ids, so 255 of 256 ids differ from the previous one only in a counter. Uuid::new_v4() in uuid 0.8 drew 16 bytes from the OS on every call. The ids are not UUIDs and are predictable within each block. Current uuid releases also offer a fast-rng feature that avoids the per-call OS randomness, so the baseline is out of date as well. The crate has had no commit since August 2021.

**Why tier C:** First-party bencher output with no hardware or toolchain.

## Use it when

- You need process-unique, non-secret ids and can accept sequential structure

## Skip it when

- You need RFC 4122 UUIDs or unpredictable ids
- You want speed with standard UUIDs: uuid with fast-rng, or v7

## How it is fast

Generates a random UUID once and then returns (uuid, counter) pairs, refreshing the UUID only when the u8 counter wraps.

## What it costs

- 17-byte ids that are not UUIDs

## Problems with the evidence

- Ids are predictable within each 256-id block
- Baseline is uuid 0.8 drawing OS randomness per call
- Unmaintained since 2021

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> test hyperid ... bench:           9 ns/iter (+/- 1) test uuid    ... bench:       1,657 ns/iter (+/- 148)
>
> — [github.com/allevo/hyperid-rs/blob/710e2e49db1ab83f432188f174e746a80…](https://github.com/allevo/hyperid-rs/blob/710e2e49db1ab83f432188f174e746a80262eb26/README.md)

> self.c = self.c.checked_add(1).unwrap_or(0);         if self.c == 0 {             self.uuid = Uuid::new_v4();         }
>
> — [github.com/allevo/hyperid-rs/blob/710e2e49db1ab83f432188f174e746a80…](https://github.com/allevo/hyperid-rs/blob/710e2e49db1ab83f432188f174e746a80262eb26/src/lib.rs)

> uuid = { version = "0.8", features = ["v4"] }
>
> — [github.com/allevo/hyperid-rs/blob/710e2e49db1ab83f432188f174e746a80…](https://github.com/allevo/hyperid-rs/blob/710e2e49db1ab83f432188f174e746a80262eb26/Cargo.toml)

> `fast-rng` - uses a faster algorithm for generating random UUIDs when available.
>
> — [github.com/uuid-rs/uuid/blob/a6f3723917bc8b40fb740b5a6177514682e24b…](https://github.com/uuid-rs/uuid/blob/a6f3723917bc8b40fb740b5a6177514682e24b80/src/lib.rs)

</details>
