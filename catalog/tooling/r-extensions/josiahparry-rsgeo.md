# rsgeo (Rust geo for R)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered R packages](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> R interface to the Rust geo crate; README benchmarks beat sf by 6x to 25x on area, centroids and distances, but polygon union is slower and the package left CRAN in 2024.

| | |
|---|---|
| **Beats** | sf, R's standard simple-features package (GEOS for planar operations), and geosphere for geodesic helpers |
| **Claimed result** | Median times vs sf: area 57.65µs vs 1.44ms; centroids 213µs vs 2.6ms; distance matrix 573.06µs vs 3.69ms; simplify 6.76ms vs 9.02ms; polygon union 209ms vs 134ms (rsgeo slower); linestring union 174µs vs 94ms. Haversine destination 7.34µs vs geosphere 19.11µs |
| **Workload** | The Guerry dataset's French département polygons (sfdep's guerry, cast to POLYGON), their centroids and boundary linestrings, measured with bench::mark against the equivalent sf calls |
| **Metric** | median time per call (bench::mark) |
| **Last commit** | 2024-08-04 |
| **Platforms** | Builds wherever R and Cargo do; no GEOS dependency |
| **Install** | install.packages('rsgeo', repos = c('https://josiahparry.r-universe.dev', 'https://cloud.r-project.org')) |
| **Links** | [repository](https://github.com/josiahparry/rsgeo) · [documentation](https://rsgeo.josiahparry.com/) · [benchmark](https://github.com/josiahparry/rsgeo/blob/5c033a7895ebb2b68fe5a5b398f60fd75030c63c/README.md) |

## Verdict

The README's bench::mark runs are mixed rather than uniformly faster: against sf, area is 57.65µs vs 1.44ms (about 25x), centroids 213µs vs 2.6ms (about 12x) and a distance matrix 573.06µs vs 3.69ms (about 6.4x), but simplification is only 6.76ms vs 9.02ms (about 1.3x) and unary union of polygons is slower, 209ms vs 134ms, as the README itself says (ratios derived from page data). The package was archived on CRAN in July 2024 and has had no commits since August 2024, so it is installable only from r-universe or source.

**Why tier C:** First-party README output with code inline; no machine or versions, one small dataset (the Guerry polygons of French départements), and the time to convert sf geometries into rsgeo vectors is not counted.

## Use it when

- Tight loops of cheap planar measures (areas, centroids, distances) over many geometries where sf's conversion overhead dominates
- You can keep data in rsgeo vectors across several operations rather than converting per call

## Skip it when

- You need CRS handling, Z/M dimensions or geodetic calculations on projected data: rsgeo has no CRS support
- Unary unions of complex polygons, where sf/GEOS was faster in the README
- You need a CRAN-installable, maintained dependency

## How it is fast

rsgeo keeps geometries as pointers to geo-types objects held in Rust, so calls like unsigned_area() or centroids() loop over them natively and return plain R vectors. sf stores geometries as nested R lists and converts each one to GEOS for every operation, which is where its fixed per-call cost and its larger allocations come from.

## What it costs

- No CRS, Z or M support
- A separate geometry class that must be converted to and from sfc

## Problems with the evidence

- One small dataset and no stated hardware or versions
- Conversion from sf to rsgeo vectors is done before timing
- The linestring union comparison (174µs vs 94ms) likely compares different work: sf's st_union nodes the lines, and outputs were not checked (check = FALSE)
- Archived from CRAN for policy violation in July 2024

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> `geo-types` does not support Z or M dimensions. There is no support for CRS at this moment.
>
> — [github.com/josiahparry/rsgeo/blob/5c033a7895ebb2b68fe5a5b398f60fd75…](https://github.com/josiahparry/rsgeo/blob/5c033a7895ebb2b68fe5a5b398f60fd75030c63c/README.md)

> data(guerry, package = "sfdep")
>
> — [github.com/josiahparry/rsgeo/blob/5c033a7895ebb2b68fe5a5b398f60fd75…](https://github.com/josiahparry/rsgeo/blob/5c033a7895ebb2b68fe5a5b398f60fd75030c63c/README.Rmd)

> #> 1 rust         55.6µs  57.65µs    16411.     3.8KB     0    #> 2 sf           1.36ms   1.44ms      649.   786.9KB     8.42
>
> — [github.com/josiahparry/rsgeo/blob/5c033a7895ebb2b68fe5a5b398f60fd75…](https://github.com/josiahparry/rsgeo/blob/5c033a7895ebb2b68fe5a5b398f60fd75030c63c/README.md)

> #> 1 centroids(rs_polys)    174.95µs    213µs     3720.     3.8KB     9.53 #> 2 sf::st_centroid(polys)   2.43ms    2.6ms      359.   892.9KB     4.70
>
> — [github.com/josiahparry/rsgeo/blob/5c033a7895ebb2b68fe5a5b398f60fd75…](https://github.com/josiahparry/rsgeo/blob/5c033a7895ebb2b68fe5a5b398f60fd75030c63c/README.md)

> #> 1 rust       323.53µs 573.06µs     1540.     108KB     4.08 #> 2 sf           3.48ms   3.69ms      256.     351KB     0
>
> — [github.com/josiahparry/rsgeo/blob/5c033a7895ebb2b68fe5a5b398f60fd75…](https://github.com/josiahparry/rsgeo/blob/5c033a7895ebb2b68fe5a5b398f60fd75030c63c/README.md)

> #> 1 rust         6.29ms   6.76ms      141.    1.91KB     0    #> 2 sf           8.52ms   9.02ms      108.    1.24MB     2.08
>
> — [github.com/josiahparry/rsgeo/blob/5c033a7895ebb2b68fe5a5b398f60fd75…](https://github.com/josiahparry/rsgeo/blob/5c033a7895ebb2b68fe5a5b398f60fd75030c63c/README.md)

> Some things sf is better at! One of which is performing unary unions of complex geometries.
>
> — [github.com/josiahparry/rsgeo/blob/5c033a7895ebb2b68fe5a5b398f60fd75…](https://github.com/josiahparry/rsgeo/blob/5c033a7895ebb2b68fe5a5b398f60fd75030c63c/README.md)

> #> 1 union_geoms(rs_polys)    205ms    209ms      4.78        0B        0 #> 2 sf::st_union(polys)      120ms    134ms      7.49     921KB        0
>
> — [github.com/josiahparry/rsgeo/blob/5c033a7895ebb2b68fe5a5b398f60fd75…](https://github.com/josiahparry/rsgeo/blob/5c033a7895ebb2b68fe5a5b398f60fd75030c63c/README.md)

> #> 1 union_geoms(lns)      117.5µs    174µs    4275.         0B     0    #> 2 sf::st_union(lns_sf)   87.8ms     94ms      10.7    2.46MB     2.68
>
> — [github.com/josiahparry/rsgeo/blob/5c033a7895ebb2b68fe5a5b398f60fd75…](https://github.com/josiahparry/rsgeo/blob/5c033a7895ebb2b68fe5a5b398f60fd75030c63c/README.md)

> #> 1 rust         5.86µs   7.34µs   120442.     3.2KB     12.0 #> 2 Cpp         17.06µs  19.11µs    34150.    11.8MB     34.2
>
> — [github.com/josiahparry/rsgeo/blob/5c033a7895ebb2b68fe5a5b398f60fd75…](https://github.com/josiahparry/rsgeo/blob/5c033a7895ebb2b68fe5a5b398f60fd75030c63c/README.md)

> Archived on 2024-07-29 for policy violation.
>
> — [cran.r-project.org/package=rsgeo](https://cran.r-project.org/package=rsgeo)

</details>
