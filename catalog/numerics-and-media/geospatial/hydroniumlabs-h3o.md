# h3o (pure-Rust H3)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Geospatial formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `BSD-3-Clause` · 🟢 active

> From-scratch Rust rewrite of Uber's H3 hexagonal grid; faster than the C library in 862 of 911 author benchmarks, from a few percent to 55x.

| | |
|---|---|
| **Beats** | The H3 4.0 C reference library through the h3ron-h3-sys 0.15 bindings |
| **Claimed result** | 911 cases: 862 tests where h3o outperforms H3, 44 tests where H3 still outperform h3o, 5 equal. H3 vs h3o examples: compactCells FullCompaction 318.4±4.66µs vs 134.0±0.78µs (2.38); gridDiskDistancesSafe Hexagon/100 140.3±0.43ms vs 2.6±0.11ms (54.98); polygonToCells at resolution 0 1.2±0.02ms vs 163.4±1.52µs (7.07), at resolution 12 938.9±3.41ms vs 868.2±9.16ms (1.08); stringToH3 cell index 69.5±0.99ns vs 14.8±0.13ns (4.68); gridDisk/Hexagon/1 115.5±1.17ns vs 137.6±0.83ns (h3o 1.19x slower); cellToLatLng/Pentagon/3 139.2±1.36ns vs 167.4±1.05ns (h3o 1.20x slower). Through the h3oh3o C shim on H3's own benchmarks: latLngToCell 0.8463µs vs 0.3880µs (2.18), cellToLatLng 0.5839µs vs 0.2223µs (2.63), gridDisk20 18.7210µs vs 15.6767µs (1.19), gridDiskPentagon40 7308.9000µs vs 352.7000µs (20.72), polygonToCellsSouthernExpansion 36224.0000µs vs 28038.4000µs (1.29). |
| **Workload** | Every public H3 function benchmarked with criterion on fixed cell indexes (a hexagon and a pentagon at each resolution, disks of k = 0 to 100, compactable and non-compactable cell sets, polygons such as San Francisco and Alameda), calling H3 through h3ron-h3-sys and h3o natively; plus H3's own C benchmark programs linked against h3oh3o, h3o's H3-compatible C API. |
| **Metric** | time per call (criterion median ± deviation) |
| **Toolchain** | cargo bench --bench h3 --all-features with criterion 0.4 and critcmp; release profile with lto = "thin"; rustc version and the C compiler flags for H3 not stated; h3o 0.1 era (January 2023), H3 4.0 |
| **Measured** | 2023-01-09 |
| **Last commit** | 2026-11-02 |
| **Platforms** | Pure Rust with no C dependencies, so it builds for WebAssembly; h3oh3o exposes an H3-compatible C API, and there are R and Elixir bindings |
| **Install** | cargo add h3o |
| **Links** | [repository](https://github.com/HydroniumLabs/h3o) · [documentation](https://docs.rs/h3o) · [benchmark](https://grim7reaper.github.io/blog/2023/01/09/the-hydronium-project) |

## Verdict

In the author's January 2023 suite of 911 criterion cases covering the whole H3 API, h3o was faster in 862 and slower in 44, mostly by 10% or less and mostly at coarse resolutions; the lead runs from a few percent (gridDisk on hexagons, polygonToCells at fine resolutions) to 55x on gridDiskDistancesSafe at k=100. The same speedups held through a C-compatible shim on H3's own benchmark programs (1.19x to 20.72x). Both libraries have changed a lot since, and nothing has been remeasured.

**Why tier C:** The benchmark harness is in the repository and the full critcmp output is published, but no CPU, OS or rustc version is stated; first-party.

## Use it when

- You use H3 from Rust and want no C toolchain, or need to target WebAssembly
- Your workload leans on large disks around pentagons, compaction, string parsing or cell-set-to-polygon conversion, where the lead was 2x to 55x
- You want typed indexes (cells, edges, vertexes) rather than raw u64 values

## Skip it when

- You rely on H3's exact error codes: h3o may detect more errors or return a sensible default where H3 returns an error, as the author notes
- Your hot path is cellToLatLng or latLngToCell on pentagons, or coarse-resolution grid operations, where H3 was faster in 2023
- You need H3 features released after h3o's last sync; check the changelog for parity

## How it is fast

It replaces H3's loops over resolution digits with constant-time bit tricks (isPentagon from a 128-bit bitmap, cellToParent and isValidCell without per-digit loops) and uses lookup tables where H3 computes on the fly (cellToChildrenSize, getNumCells). The biggest wins come from H3's home-made hash tables: gridDiskDistancesSafe and the cells-to-polygon code use fixed-size tables that degrade toward linear probing as they fill, which h3o avoids. compactCells sorts once and compacts runs of siblings in a single pass instead of iterating to a fixed point, and string parsing avoids sscanf.

## What it costs

- Behaviour on invalid input differs from H3 in places (error codes, empty results instead of errors)
- A reimplementation rather than a binding, so fixes and features land in H3 first and must be ported

## Problems with the evidence

- Measured in January 2023 against H3 4.0 with h3o's first release; H3 has since shipped 4.1 through 4.4 and h3o has rewritten coordinate math (n-vectors) and its polygon algorithms, so the per-function ratios are stale in both directions.
- No CPU, OS, rustc version or C compiler flags are stated; the H3 side is built by h3ron-h3-sys's build script.
- The headline 55x is gridDiskDistancesSafe, H3's slow fallback path for disks; gridDisk on hexagons was within about 10% either way.
- Of the 862 wins, 166 were by 1% to 10% and 195 by 11% to 20%.
- The h3oh3o table runs H3's own benchmark programs; it does not say how many iterations or whether both builds used the same compiler flags.

## Evidence

<details>
<summary>23 quotes from the sources, checked 2026-12-08</summary>

> A benchmark suite composed of 911 test cases has been developed, covering the whole public API and comparing h3o performance against the H3 reference implementation (through the h3ron-sys crate which is expected to have no overhead).
>
> — [grim7reaper.github.io/blog/2023/01/09/the-hydronium-project](https://grim7reaper.github.io/blog/2023/01/09/the-hydronium-project)

> 44 tests where H3 still outperform h3o
>
> — [grim7reaper.github.io/blog/2023/01/09/the-hydronium-project](https://grim7reaper.github.io/blog/2023/01/09/the-hydronium-project)

> 862 tests where h3o outperforms H3
>
> — [grim7reaper.github.io/blog/2023/01/09/the-hydronium-project](https://grim7reaper.github.io/blog/2023/01/09/the-hydronium-project)

> 166 with a difference between 1% and 10%
>
> — [grim7reaper.github.io/blog/2023/01/09/the-hydronium-project](https://grim7reaper.github.io/blog/2023/01/09/the-hydronium-project)

> 195 with a difference between 11% and 20%
>
> — [grim7reaper.github.io/blog/2023/01/09/the-hydronium-project](https://grim7reaper.github.io/blog/2023/01/09/the-hydronium-project)

> FullCompaction 318.4±4.66µs 134.0±0.78µs 2.38
>
> — [grim7reaper.github.io/blog/2023/01/09/the-hydronium-project](https://grim7reaper.github.io/blog/2023/01/09/the-hydronium-project)

> Hexagon/100 140.3±0.43ms 2.6±0.11ms 54.98
>
> — [grim7reaper.github.io/blog/2023/01/09/the-hydronium-project](https://grim7reaper.github.io/blog/2023/01/09/the-hydronium-project)

> 0 1.2±0.02ms 163.4±1.52µs 7.07
>
> — [grim7reaper.github.io/blog/2023/01/09/the-hydronium-project](https://grim7reaper.github.io/blog/2023/01/09/the-hydronium-project)

> 12 938.9±3.41ms 868.2±9.16ms 1.08
>
> — [grim7reaper.github.io/blog/2023/01/09/the-hydronium-project](https://grim7reaper.github.io/blog/2023/01/09/the-hydronium-project)

> Cell index 69.5±0.99ns 14.8±0.13ns 4.68
>
> — [grim7reaper.github.io/blog/2023/01/09/the-hydronium-project](https://grim7reaper.github.io/blog/2023/01/09/the-hydronium-project)

> latLngToCell 0.8463µs 0.3880µs 2.18 cellToLatLng 0.5839µs 0.2223µs 2.63
>
> — [grim7reaper.github.io/blog/2023/01/09/the-hydronium-project](https://grim7reaper.github.io/blog/2023/01/09/the-hydronium-project)

> gridDisk20 18.7210µs 15.6767µs 1.19
>
> — [grim7reaper.github.io/blog/2023/01/09/the-hydronium-project](https://grim7reaper.github.io/blog/2023/01/09/the-hydronium-project)

> gridDiskPentagon40 7308.9000µs 352.7000µs 20.72
>
> — [grim7reaper.github.io/blog/2023/01/09/the-hydronium-project](https://grim7reaper.github.io/blog/2023/01/09/the-hydronium-project)

> polygonToCellsSouthernExpansion 36224.0000µs 28038.4000µs 1.29
>
> — [grim7reaper.github.io/blog/2023/01/09/the-hydronium-project](https://grim7reaper.github.io/blog/2023/01/09/the-hydronium-project)

> On the other hand, we're consistently slower (5 to 10%) than H3 on pentagons, which should be investigated at some point.
>
> — [grim7reaper.github.io/blog/2023/01/09/the-hydronium-project](https://grim7reaper.github.io/blog/2023/01/09/the-hydronium-project)

> But on the error path, it's on a best-effort basis: h3oh3o may detect more errors, returns a different error code, or simply return a sensible default value instead of an error.
>
> — [grim7reaper.github.io/blog/2023/01/09/the-hydronium-project](https://grim7reaper.github.io/blog/2023/01/09/the-hydronium-project)

> Short term, I would need to catch up with the soon-to-be-released H3 4.1.
>
> — [grim7reaper.github.io/blog/2023/01/09/the-hydronium-project](https://grim7reaper.github.io/blog/2023/01/09/the-hydronium-project)

> gridDisk/Hexagon/1 1.00 115.5±1.17ns 1.19 137.6±0.83ns
>
> — [grim7reaper.github.io/static/misc/critcmp.txt](https://grim7reaper.github.io/static/misc/critcmp.txt)

> cellToLatLng/Pentagon/3 1.00 139.2±1.36ns 1.20 167.4±1.05ns
>
> — [grim7reaper.github.io/static/misc/critcmp.txt](https://grim7reaper.github.io/static/misc/critcmp.txt)

> h3ron-h3-sys = { version = "0.15", default-features = false }
>
> — [github.com/HydroniumLabs/h3o/blob/ed8a295b5926473d8fd3bfb6a57133bcf…](https://github.com/HydroniumLabs/h3o/blob/ed8a295b5926473d8fd3bfb6a57133bcf638504a/Cargo.toml)

> [profile.release] lto = "thin"
>
> — [github.com/HydroniumLabs/h3o/blob/ed8a295b5926473d8fd3bfb6a57133bcf…](https://github.com/HydroniumLabs/h3o/blob/ed8a295b5926473d8fd3bfb6a57133bcf638504a/Cargo.toml)

> for k in [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 20, 30, 40, 50, 100] {
>
> — [github.com/HydroniumLabs/h3o/blob/ed8a295b5926473d8fd3bfb6a57133bcf…](https://github.com/HydroniumLabs/h3o/blob/ed8a295b5926473d8fd3bfb6a57133bcf638504a/benches/h3/grid_disk_distances_safe.rs)

> use n-vector instead of lat/lng for coordinate calculations: several functions got faster thanks to that (e.g. up to 1.77x speedup for cellToLatLng)
>
> — [github.com/HydroniumLabs/h3o/blob/e391d84177e0e4e1c00414d458a3425cc…](https://github.com/HydroniumLabs/h3o/blob/e391d84177e0e4e1c00414d458a3425ccd2bf1b8/CHANGELOG.md)

</details>
