# bosque (parallel in-place 3D k-d tree)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Spatial indexes](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0 OR MIT` · 🟡 stale

> In-place, metadata-free 3D k-d tree; 13.5 ms to build and run 1M 1-NN queries vs 55 ms for nabo-rs and 69 ms for SciPy, but kiddo v2 and the kdtree crate were not compared.

| | |
|---|---|
| **Beats** | SciPy cKDTree, pykdtree, nabo-rs and the author's earlier FNNTW; not the kdtree crate, rstar or kiddo |
| **Claimed result** | Build + 1NN query of 1,000,000 points against 100,000: bosque 3.5 + 10 = 13.5 ms vs FNNTW 34 ms, pykdtree 47 ms, nabo-rs 55 ms, SciPy cKDTree 69 ms |
| **Workload** | Build a tree over 100,000 uniform random points in the unit cube and answer 1,000,000 nearest-neighbour queries, averaged over 100 realizations |
| **Metric** | build and query time (ms, mean of 100) |
| **Hardware** | AMD EPYC 7502P, 48 threads |
| **Last commit** | 2024-02-21 |
| **Platforms** | Any Rust target; C, Python and Julia bindings |
| **Install** | cargo add bosque |
| **Links** | [repository](https://github.com/cavemanloverboy/bosque) · [documentation](https://docs.rs/bosque) · [benchmark](https://github.com/cavemanloverboy/bosque/blob/83ba71bfa387ec1a1901c9912cae7f4e9a45d97c/README.md) |

## Verdict

On 100,000 uniform 3D points and 1,000,000 queries (48 threads, AMD EPYC 7502P, averaged over 100 realizations) bosque built in 3.5 ms and answered 1-NN queries in 10 ms, 13.5 ms total, against 34 ms for FNNTW, 55 ms for nabo-rs and 69 ms for SciPy's cKDTree. The table omits the Rust crates most users would reach for: the author explicitly excludes kiddo because its version 2 is 'much faster' than the version once benchmarked, and the kdtree crate and rstar are absent. The library is 3D-only and mutates (reorders) the input.

**Why tier C:** First-party; CPU, thread count, data sizes and run count are stated, but the comparison harness lives in another repository (FNNTW's) and no toolchain is given.

## Use it when

- You do 3D nearest-neighbour queries over large point sets (for example cosmological simulations) and can let the library reorder your data
- You want to memory-map a prebuilt tree from disk

## Skip it when

- You need dimensions other than 3, or radius queries such as nearest_within, which bosque does not offer
- You cannot reorder the input: kiddo v2, which the author recommends, is the better choice there

## How it is fast

The input buffer itself is partitioned with a select algorithm into contiguous buckets along round-robin split dimensions, so the tree needs no node metadata, has excellent cache locality, builds and queries in parallel, and can be zero-copy deserialized.

## What it costs

- Mutates the input order; you track original indices separately
- 3D only

## Problems with the evidence

- kiddo, the kdtree crate and rstar are not in the comparison; kiddo was excluded because its newer version is much faster
- Uniform random points only; clustered data may behave differently
- No commits since February 2024

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> > - A mock dataset of 100,000 uniform random points in the unit cube. > - A query set of 1,000,000 uniform random points in the unit cube.
>
> — [github.com/cavemanloverboy/bosque/blob/83ba71bfa387ec1a1901c9912cae…](https://github.com/cavemanloverboy/bosque/blob/83ba71bfa387ec1a1901c9912cae7f4e9a45d97c/README.md)

> Over 100 realizations of the datasets and query points, the following results are obtained for the average build and 1NN query times on an AMD EPYC 7502P using 48 threads.
>
> — [github.com/cavemanloverboy/bosque/blob/83ba71bfa387ec1a1901c9912cae…](https://github.com/cavemanloverboy/bosque/blob/83ba71bfa387ec1a1901c9912cae7f4e9a45d97c/README.md)

> | **Bosque**| **3.5** | **10** | **13.5** | | FNNTW | 12 | 22 | 34 | | pykdtree (python)| 12 | 35 | 47  | | nabo-rs (rust)| 25 | 30  | 55 | | Scipy's cKDTree (python) | 31 | 38 | 69 |
>
> — [github.com/cavemanloverboy/bosque/blob/83ba71bfa387ec1a1901c9912cae…](https://github.com/cavemanloverboy/bosque/blob/83ba71bfa387ec1a1901c9912cae7f4e9a45d97c/README.md)

> We exclude the original `kiddo` benchmark, as there is now a much faster version 2 of `kiddo` -- which we highly recommend for use cases that cannot be in-place or that require other query functionality e.g. `nearest_within` which `bosque` does not offer.
>
> — [github.com/cavemanloverboy/bosque/blob/83ba71bfa387ec1a1901c9912cae…](https://github.com/cavemanloverboy/bosque/blob/83ba71bfa387ec1a1901c9912cae7f4e9a45d97c/README.md)

> **At present, since cosmology is the primary use case, the library only supports 3D data.
>
> — [github.com/cavemanloverboy/bosque/blob/83ba71bfa387ec1a1901c9912cae…](https://github.com/cavemanloverboy/bosque/blob/83ba71bfa387ec1a1901c9912cae7f4e9a45d97c/README.md)

</details>
