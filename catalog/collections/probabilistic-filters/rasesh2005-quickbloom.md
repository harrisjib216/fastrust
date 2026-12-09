# quickbloom

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Bloom filters and sketches](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Bloom filter with cache-line-blocked and lock-free atomic variants; reports inserts about 25% faster than fastbloom 0.9, without publishing the comparison code.

| | |
|---|---|
| **Beats** | fastbloom 0.9.0 |
| **Claimed result** | Insert 13.92 ns (blocked) and 15.75 ns (standard) vs fastbloom 0.9.0 18.45 ns (standard) and 18.77 ns (blocked) |
| **Workload** | Inserting 1M items into a 1M-bit filter with 7 hashes |
| **Metric** | time per insert |
| **Hardware** | Apple M3 Pro |
| **Last commit** | 2026-04-08 |
| **Platforms** | portable |
| **Install** | cargo add quickbloom |
| **Links** | [repository](https://github.com/Rasesh2005/quickbloom) · [documentation](https://docs.rs/quickbloom) · [benchmark](https://github.com/Rasesh2005/quickbloom/blob/12a2ad201b5b2d248c37928833bd5e430517396b/README.md) |

## Verdict

The README reports inserts at 13.92 ns (blocked) and 15.75 ns (standard) against fastbloom 0.9.0's 18.45 and 18.77 ns, but the repository's benchmark does not include fastbloom (it isn't a dependency), only inserts are compared, and the 1M-bit filter for 1M items is far too small for a useful false-positive rate.

**Why tier C:** First-party; the machine is named but the fastbloom comparison code is not published, and there is no compiler or date.

## Use it when

- You need a concurrent lock-free Bloom filter with persistence and scalable layers in one crate

## Skip it when

- Speed is the reason: the comparison with fastbloom is unpublished, insert-only and against an old fastbloom version

## How it is fast

The blocked variant keeps all of a key's bits in one cache line so an insert or lookup touches one line, hashing with ahash.

## What it costs

- Blocked filters have a somewhat higher false-positive rate than standard ones at the same size

## Problems with the evidence

- fastbloom is not a dependency of the repository's benchmark, so the comparison can't be reproduced
- Only inserts are compared; no lookup or false-positive-rate comparison
- 1M bits for 1M items with 7 hashes gives a very high false-positive rate, unlike a real configuration

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-08</summary>

> Measurements taken on **Apple M3 Pro** (1M items, 1M bits, 7 hashes):
>
> — [github.com/Rasesh2005/quickbloom/blob/12a2ad201b5b2d248c37928833bd5…](https://github.com/Rasesh2005/quickbloom/blob/12a2ad201b5b2d248c37928833bd5e430517396b/README.md)

> | **quickbloom v0.2.0** | Blocked (Cache-Line) | **13.92 ns** | | **quickbloom v0.2.0** | Standard | **15.75 ns** | | `fastbloom v0.9.0` | Standard | 18.45 ns | | `fastbloom v0.9.0` | Blocked (512-bit) | 18.77 ns |
>
> — [github.com/Rasesh2005/quickbloom/blob/12a2ad201b5b2d248c37928833bd5…](https://github.com/Rasesh2005/quickbloom/blob/12a2ad201b5b2d248c37928833bd5e430517396b/README.md)

> [dev-dependencies] rand = "0.8" criterion = "0.4"
>
> — [github.com/Rasesh2005/quickbloom/blob/12a2ad201b5b2d248c37928833bd5…](https://github.com/Rasesh2005/quickbloom/blob/12a2ad201b5b2d248c37928833bd5e430517396b/Cargo.toml)

</details>
