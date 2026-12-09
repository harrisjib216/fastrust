# sharded (lock-sharded concurrent HashMap)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Concurrent maps](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟡 stale

> Small lock-per-shard HashMap; its only performance evidence is bustle charts in which DashMap was left on SipHash while sharded used ahash.

| | |
|---|---|
| **Beats** | dashmap 4.0.2, plus flurry and contrie, in jonhoo's bustle mixes |
| **Claimed result** | Charts only: no numbers in the text. Read-heavy, write-heavy, update-heavy and uniform charts of average ns/op by thread count |
| **Workload** | bustle::Mix presets (read-heavy, write-heavy, update-heavy, uniform) at increasing thread counts |
| **Metric** | Average ns per operation |
| **Hardware** | Intel Core i9-9820X |
| **Last commit** | 2024-10-25 |
| **Platforms** | Any Rust target |
| **Install** | cargo add sharded |
| **Links** | [repository](https://github.com/nkconnor/sharded) · [documentation](https://docs.rs/sharded) · [benchmark](https://github.com/nkconnor/sharded/blob/c4173353e2e53118736468027110c02c7682b6f9/README.md) |

## Verdict

The README calls sharded 'really fast', possibly faster than some popular concurrent hashmaps, and backs that with four bustle charts and no numbers in the text. In the read-heavy chart sharded has a lower average ns/op than DashMap at every thread count but trails Contrie and Flurry at most of them. The setup favours sharded over DashMap. The harness builds sharded with its ahash feature and gives Flurry and the Mutex baseline FxHash, but leaves DashMap on std's SipHash. The harness also asks for ahash and parking_lot features and a Map type that the current crate no longer has, so the charts come from an older release and cannot be reproduced against 0.3. The charts are labelled 'random seeds=1' while the text says 5 seeds.

**Why tier D:** Results exist only as chart images, from a harness that no longer builds against the published crate.

## Use it when

- You want a tiny, easy-to-audit sharded map built on hashbrown

## Skip it when

- You need an actively developed, benchmarked concurrent map (dashmap, papaya, scc)
- You want performance claims you can reproduce: the harness no longer builds against the current crate

## How it is fast

Splits the map into N hashbrown shards, each behind its own parking_lot RwLock, and uses the key's hash to pick a shard, so threads touching different shards don't contend.

## What it costs

- API still marked as early development and changing

## Problems with the evidence

- DashMap runs with std's default SipHash while sharded uses ahash and Flurry FxHash
- The benchmark crate requests ahash/parking_lot features and a sharded::Map type the current crate does not have
- Chart titles say random seeds=1 although the README says 5 iterations/random seeds
- dashmap 4.0.2 is several major versions old

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> * **Really fast.** This implementation may be a more performant choice than some     of the most popular concurrent hashmaps out there. Try it on your workload and let us know.
>
> — [github.com/nkconnor/sharded/blob/c4173353e2e53118736468027110c02c76…](https://github.com/nkconnor/sharded/blob/c4173353e2e53118736468027110c02c7682b6f9/README.md)

> iterations / random seeds using a Intel® Core™ i9-9820X. Lower numbers are better.
>
> — [github.com/nkconnor/sharded/blob/c4173353e2e53118736468027110c02c76…](https://github.com/nkconnor/sharded/blob/c4173353e2e53118736468027110c02c7682b6f9/README.md)

> sharded = { path = "../", features=["ahash", "parking_lot"] }
>
> — [github.com/nkconnor/sharded/blob/c4173353e2e53118736468027110c02c76…](https://github.com/nkconnor/sharded/blob/c4173353e2e53118736468027110c02c7682b6f9/benchmarks/Cargo.toml)

> dashmap = "4.0.2"
>
> — [github.com/nkconnor/sharded/blob/c4173353e2e53118736468027110c02c76…](https://github.com/nkconnor/sharded/blob/c4173353e2e53118736468027110c02c7682b6f9/benchmarks/Cargo.toml)

> Self(Arc::new(DashMap::with_capacity(capacity)))
>
> — [github.com/nkconnor/sharded/blob/c4173353e2e53118736468027110c02c76…](https://github.com/nkconnor/sharded/blob/c4173353e2e53118736468027110c02c7682b6f9/benchmarks/src/adapters.rs)

> use sharded::Map;
>
> — [github.com/nkconnor/sharded/blob/c4173353e2e53118736468027110c02c76…](https://github.com/nkconnor/sharded/blob/c4173353e2e53118736468027110c02c7682b6f9/benchmarks/src/adapters.rs)

> pub struct ConcurrentHashMap<K, V, S = RandomState, const N: usize = DEFAULT_SHARD_COUNT> {
>
> — [github.com/nkconnor/sharded/blob/c4173353e2e53118736468027110c02c76…](https://github.com/nkconnor/sharded/blob/c4173353e2e53118736468027110c02c7682b6f9/src/lib.rs)

</details>
