# butterfly-route (road routing engine, against OSRM)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Geospatial formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `AGPL-3.0-or-later` · 🟢 active

> Edge-based CCH routing server that beats OSRM on large distance matrices (2.7-4.8x over HTTP, up to 19x against an untiled libosrm wrapper) but is 15x slower on batched routes and uses 12x the memory.

| | |
|---|---|
| **Beats** | OSRM's contraction-hierarchy engine: over HTTP for the 'vs OSRM' figures, and libosrm's Table() wrapped in the project's sibling Arrow Flight server (drivetimes) for the 2-19x matrix table |
| **Claimed result** | Belgium, Arrow Flight: matrix 50x50 39 ms vs 381 ms (10x), 10 000×10 000 32.5 s vs 614.5 s (19x); isochrone time_s 1 800: 102 ms vs 238 ms (libvalhalla). Against OSRM CH over HTTP: tied at 200x200, 2.7x at 500x500, 4.8x at 1000x1000. route_batch at 10 k pairs ~15× slower than libosrm; resident memory 16 GiB vs 1.3 GiB |
| **Workload** | Car many-to-many duration matrices (50 to 10,000 points), isochrones and batched point-to-point routes on the Belgium OSM extract |
| **Metric** | client-observed wall time |
| **Hardware** | 20-core single-socket host, 30 MiB L3, 62 GiB RAM |
| **OS** | Linux (Docker) |
| **Measured** | 2026-05-24 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Linux server (Docker); REST and Arrow Flight gRPC |
| **Install** | docker run butterfly-route (see README); cargo install butterfly-dl for the downloader |
| **Links** | [repository](https://github.com/butterfly-osm/butterfly-osm) · [documentation](https://docs.rs/butterfly-dl) · [benchmark](https://github.com/butterfly-osm/butterfly-osm/blob/4f70b1056643b5be5fcd691efcbcf64a5e7f4bdc/bench/route/results/2026-05-24-honest-flight-comparison/REPORT.md) |

## Verdict

Against OSRM over HTTP the README reports a tie at 200x200 and 2.7-4.8x at 500-1,000 sources. The 10-19x matrix figures come from a wrapper (drivetimes) that calls libosrm's Table() untiled, whose 50x50 case (381 ms) is slower than its 100x100 case (104 ms); the report itself says a re-tuned wrapper might close the gap. The same report finds libosrm 15x faster on batched point-to-point routes and butterfly's resident memory 12x larger (16 GiB vs 1.3 GiB).

**Why tier C:** First-party but unusually candid: same host, same client and coordinates, a 20-core machine described, harness scripts in the repo and losses reported; the main baseline is the project's own wrapper rather than stock OSRM.

## Use it when

- Large many-to-many duration matrices or bulk isochrones over a country-sized graph
- You need exact turn restrictions and several modes in one server

## Skip it when

- Batched point-to-point routing, where libosrm is about 15x faster
- Memory-constrained deployments

## How it is fast

Bucket many-to-many queries over a customizable contraction hierarchy with K-lane batching and source tiling sized to the L3 cache, streamed over Arrow Flight; isochrones use PHAST with a block-gated downward scan.

## What it costs

- About 12x OSRM's resident memory for the 4-mode Belgium graph
- AGPL-3.0-or-later

## Problems with the evidence

- Largest ratios are against the project's own libosrm wrapper
- Single region (Belgium), single host

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> - **vs OSRM CH (same host, interleaved)**: tied at 200×200, **2.7× faster**   at 500×500, **4.8× faster** at 1000×1000 over HTTP.
>
> — [github.com/butterfly-osm/butterfly-osm/blob/4f70b1056643b5be5fcd691…](https://github.com/butterfly-osm/butterfly-osm/blob/4f70b1056643b5be5fcd691efcbcf64a5e7f4bdc/README.md)

> | 50×50        | 39 ms            | 381 ms                         | **10× faster** | | 100×100      | 52 ms            | 104 ms                         | **2× faster**  |
>
> — [github.com/butterfly-osm/butterfly-osm/blob/4f70b1056643b5be5fcd691…](https://github.com/butterfly-osm/butterfly-osm/blob/4f70b1056643b5be5fcd691efcbcf64a5e7f4bdc/README.md)

> | 10 000×10 000| **32.5 s**       | 614.5 s                        | **19× faster** |
>
> — [github.com/butterfly-osm/butterfly-osm/blob/4f70b1056643b5be5fcd691…](https://github.com/butterfly-osm/butterfly-osm/blob/4f70b1056643b5be5fcd691efcbcf64a5e7f4bdc/README.md)

> | 1 800  | 102 ms              | 238 ms                              | **2.3× faster** |
>
> — [github.com/butterfly-osm/butterfly-osm/blob/4f70b1056643b5be5fcd691…](https://github.com/butterfly-osm/butterfly-osm/blob/4f70b1056643b5be5fcd691efcbcf64a5e7f4bdc/README.md)

> - **P2P route batch (`route_batch`) is ~15× slower than drivetimes/libosrm   at 10 k pairs**
>
> — [github.com/butterfly-osm/butterfly-osm/blob/4f70b1056643b5be5fcd691…](https://github.com/butterfly-osm/butterfly-osm/blob/4f70b1056643b5be5fcd691efcbcf64a5e7f4bdc/README.md)

> - **Steady-state RSS is ~12× larger** (16 GiB vs 1.3 GiB on Belgium
>
> — [github.com/butterfly-osm/butterfly-osm/blob/4f70b1056643b5be5fcd691…](https://github.com/butterfly-osm/butterfly-osm/blob/4f70b1056643b5be5fcd691efcbcf64a5e7f4bdc/README.md)

> - Host: 20-core single-socket, 30 MiB L3, 62 GiB RAM, 2026-05-24.
>
> — [github.com/butterfly-osm/butterfly-osm/blob/4f70b1056643b5be5fcd691…](https://github.com/butterfly-osm/butterfly-osm/blob/4f70b1056643b5be5fcd691efcbcf64a5e7f4bdc/bench/route/results/2026-05-24-honest-flight-comparison/REPORT.md)

> drivetimes wraps **libosrm   CH** (for matrix/route/edges) and **libvalhalla** (for isochrone) directly   inside the same Flight server
>
> — [github.com/butterfly-osm/butterfly-osm/blob/4f70b1056643b5be5fcd691…](https://github.com/butterfly-osm/butterfly-osm/blob/4f70b1056643b5be5fcd691efcbcf64a5e7f4bdc/bench/route/results/2026-05-24-honest-flight-comparison/REPORT.md)

> Its libosrm   wrapper has not been re-tuned to use OSRM's Table API in a tiling way.   A re-tuned drivetimes might close the matrix gap somewhat at large N.
>
> — [github.com/butterfly-osm/butterfly-osm/blob/4f70b1056643b5be5fcd691…](https://github.com/butterfly-osm/butterfly-osm/blob/4f70b1056643b5be5fcd691efcbcf64a5e7f4bdc/bench/route/results/2026-05-24-honest-flight-comparison/REPORT.md)

</details>
