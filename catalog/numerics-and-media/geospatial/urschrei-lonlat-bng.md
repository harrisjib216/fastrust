# lonlat_bng (WGS84 to British National Grid)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Geospatial formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `BlueOak-1.0.0` · 🟢 active

> Multithreaded Rust conversion between WGS84 and the British National Grid (OSTN15) for Python and C callers; beats single-threaded pyproj only on 8 or more cores in a 2016 benchmark.

| | |
|---|---|
| **Beats** | pyproj (PROJ.4) transform() from WGS84 to EPSG:27700 with the OSTN grid shift, called from Python on NumPy arrays |
| **Claimed result** | 50 runs converting 1m random lon/lat pairs on EC2 C4 instances: 4 vCPUs 11.714 s (Rust via Cython) and 14.782 s (ctypes) vs 9.379 s for pyproj; 8 vCPUs 6.421 s vs 9.256 s; 36 vCPUs 2.501 s vs 9.308 s, 'over 3.7x faster' |
| **Workload** | 50 conversions of one million random points in a London bounding box from WGS84 longitude/latitude to OSGB36 British National Grid, from NumPy arrays |
| **Metric** | total time (s) |
| **Hardware** | Amazon EC2 c4.xlarge, c4.2xlarge, c4.4xlarge and c4.8xlarge (4 to 36 vCPUs) |
| **Measured** | 2016-06 |
| **Last commit** | 2026-10-24 |
| **Platforms** | Rust library with a C ABI; Python wheels through convertbng (macOS, Windows, Linux) |
| **Install** | cargo add lonlat_bng, or pip install convertbng |
| **Links** | [repository](https://github.com/urschrei/lonlat_bng) · [documentation](https://docs.rs/lonlat_bng) · [benchmark](https://github.com/urschrei/lonlat_bng/blob/2c1f50fcb8e2543a8353d7efe16faf20c9ec3104/README.md) |

## Verdict

The README's own table has the Rust library slower than pyproj on 4 vCPUs (11.7 s through Cython and 14.8 s through ctypes vs 9.4 s) and faster only as cores are added, up to 3.7x on 36 vCPUs. The win comes from spreading the conversion over threads while pyproj ran on one core, not from faster per-point work, and the numbers are from 2016 with PROJ.4 and pyproj's old transform() interface.

**Why tier C:** First-party cProfile runs with the scripts in the repository and the EC2 instance types stated; no Python, pyproj, PROJ or rustc versions, measured in 2016.

## Use it when

- You convert millions of points to or from British National Grid on a machine with many cores and want OSTN15 accuracy without configuring PROJ grids.

## Skip it when

- You have few cores: on 4 vCPUs pyproj was faster.
- You already use pyproj's Transformer or PROJ for other projections; one library is simpler.

## How it is fast

The coordinate arrays are converted in place in parallel chunks (Rayon) and returned across the FFI boundary without copying; the OSTN grid shifts are compiled into the library.

## What it costs

- Covers Great Britain's OSGB36/ETRS89 conversions only.
- Grid data compiled in makes the library larger.

## Problems with the evidence

- The table dates from 2016 and compares with PROJ.4 through pyproj's old Proj(init=...)/transform() interface; current pyproj and PROJ were not measured.
- Rust runs multithreaded and pyproj single-threaded, so the comparison is threads against one core.
- The benchmark scripts in the repository now reference the OSTN15 NTv2 grid; the table may predate that change.
- An independent run by the author of the competing Julia port ConvertBNG.jl (Julia 1.4.0, about 2020, the same 50 x 1M-point workload) timed convertbng's Rust library at 2.0 s through Cython and 3.3 s through ctypes on an 8-core i7-9700K and 5.5 s and 8.5 s on a 4-core i5-7500, against 1.6 s and 4.4 s for multithreaded Julia; pyproj was not included, so it says nothing about the catalogued baseline.

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-10</summary>

> A CProfile benchmark was run, comparing 50 runs of converting 1m random lon, lat pairs in NumPy arrays.
>
> — [github.com/urschrei/lonlat_bng/blob/2c1f50fcb8e2543a8353d7efe16faf2…](https://github.com/urschrei/lonlat_bng/blob/2c1f50fcb8e2543a8353d7efe16faf20c9ec3104/README.md)

> | c4.xlarge            | 4                 | 14.782          | 11.714          |  9.379     |   58.36%         |   24.97%         |
>
> — [github.com/urschrei/lonlat_bng/blob/2c1f50fcb8e2543a8353d7efe16faf2…](https://github.com/urschrei/lonlat_bng/blob/2c1f50fcb8e2543a8353d7efe16faf20c9ec3104/README.md)

> | c4.2xlarge           | 8                 | 8.647           | 6.421           |  9.256     |  -6.57%          |  -30.62%         |
>
> — [github.com/urschrei/lonlat_bng/blob/2c1f50fcb8e2543a8353d7efe16faf2…](https://github.com/urschrei/lonlat_bng/blob/2c1f50fcb8e2543a8353d7efe16faf20c9ec3104/README.md)

> | c4.8xlarge           | 36                | 4.913           | 2.501           |  9.308     |  -48.05%         |  -73.35%         |
>
> — [github.com/urschrei/lonlat_bng/blob/2c1f50fcb8e2543a8353d7efe16faf2…](https://github.com/urschrei/lonlat_bng/blob/2c1f50fcb8e2543a8353d7efe16faf20c9ec3104/README.md)

> Rust is faster than PROJ.4 on an 8-CPU system – even using `ctypes` – and outperforms it by greater margins as the number of CPUs increase: at 36 CPUs, Rust + Cython is over 3.7x faster.
>
> — [github.com/urschrei/lonlat_bng/blob/2c1f50fcb8e2543a8353d7efe16faf2…](https://github.com/urschrei/lonlat_bng/blob/2c1f50fcb8e2543a8353d7efe16faf20c9ec3104/README.md)

> osgb36 = Proj('+init=EPSG:27700 +nadgrids=OSTN15_NTv2_OSGBtoETRS.gsb')
>
> — [github.com/urschrei/lonlat_bng/blob/2c1f50fcb8e2543a8353d7efe16faf2…](https://github.com/urschrei/lonlat_bng/blob/2c1f50fcb8e2543a8353d7efe16faf20c9ec3104/benches/cprofile_pyproj.py)

> The benchmark code is derived from that used in the [lonlat_bng](https://github.com/urschrei/lonlat_bng) Rust library and involves getting the total time for converting 50 lots of 1 million random lon,lat pairs to BNG and vice versa.
>
> — [raw.githubusercontent.com/joshuanunn/ConvertBNG.jl/fb99fb980e715c2f…](https://raw.githubusercontent.com/joshuanunn/ConvertBNG.jl/fb99fb980e715c2fb05e138aa5b039675f5fc1a4/README.md)

> | convert_bng | 8 | 1.6 | 3.3 | 2.0 |
>
> — [raw.githubusercontent.com/joshuanunn/ConvertBNG.jl/fb99fb980e715c2f…](https://raw.githubusercontent.com/joshuanunn/ConvertBNG.jl/fb99fb980e715c2fb05e138aa5b039675f5fc1a4/README.md)

> | convert_bng | 4 | 4.4 | 8.5 | 5.5 |
>
> — [raw.githubusercontent.com/joshuanunn/ConvertBNG.jl/fb99fb980e715c2f…](https://raw.githubusercontent.com/joshuanunn/ConvertBNG.jl/fb99fb980e715c2fb05e138aa5b039675f5fc1a4/README.md)

> Results for **8-Core** i7-9700K CPU @ 3.60GHz
>
> — [raw.githubusercontent.com/joshuanunn/ConvertBNG.jl/fb99fb980e715c2f…](https://raw.githubusercontent.com/joshuanunn/ConvertBNG.jl/fb99fb980e715c2fb05e138aa5b039675f5fc1a4/README.md)

</details>
