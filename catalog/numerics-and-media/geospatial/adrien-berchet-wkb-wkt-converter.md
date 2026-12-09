# wkb_wkt_converter (streaming WKT/WKB geometry conversion)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Geospatial formats and algorithms](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust, with PyO3 Python bindings` · `MIT` · 🟢 active

> Zero-dependency Rust (and Python) converter between WKT/EWKT and WKB/EWKB; 9x-37x faster than shapely round-trips per WKT-to-WKB call, but only 1.2x-3x for large WKB-to-WKT conversions.

| | |
|---|---|
| **Beats** | shapely 2.x (GEOS) round-trips such as to_wkb(from_wkt(wkt)), called once per geometry |
| **Claimed result** | wkt_to_wkb: Point 140 ns vs 5.2 µs (37.3×), Polygon 1000 pts 40.7 µs vs 444.0 µs (10.9×); wkb_to_wkt: Point 148 ns vs 3.9 µs (26.3×), LineString 1000 pts 38.9 µs vs 118.2 µs (3.0×), Polygon 1000 pts 118.3 µs vs 140.8 µs (1.2×); to_wkt(wkt) without normalization (a pass-through) 521 ns vs 306.5 µs (588.0×) |
| **Workload** | One geometry per call: points, 5-vertex and 1,000-vertex linestrings and polygons, a geometry collection and a multipolygon, converted between WKT, WKB and hex WKB |
| **Metric** | mean latency per call (pytest-benchmark) |
| **Hardware** | 12th Gen Intel Core i7-12700KF |
| **Toolchain** | Python 3.12.3; maturin release build (Rust version not stated) |
| **Measured** | 2026-05-05 |
| **Last commit** | 2026-06-30 |
| **Platforms** | Any Rust target (zero runtime dependencies); Python 3.10+ |
| **Install** | pip install wkb-wkt-converter (or cargo add wkb_wkt_converter) |
| **Links** | [repository](https://github.com/adrien-berchet/wkb_wkt_converter) · [documentation](https://docs.rs/wkb_wkt_converter) · [benchmark](https://github.com/adrien-berchet/wkb_wkt_converter/blob/740fbfdb2378857d2383ead3bdd3b094f60d9d67/README.md) |

## Verdict

The README's pytest-benchmark tables hold as published: WKT to WKB is 37.3x faster for a point (140 ns vs 5.2 µs) and 9.0x-10.9x for 1,000-vertex geometries, but WKB to WKT on a 1,000-vertex polygon is only 1.2x (118.3 µs vs 140.8 µs). Small-geometry ratios mostly measure shapely's per-call overhead and its building of a full GEOS geometry; shapely's vectorized array calls were not tested.

**Why tier A:** First-party, but the pytest-benchmark harness is in the repository, regenerated into the README by a script, with the date, CPU and Python version stated; the Rust toolchain is not given.

## Use it when

- You only need to translate geometry encodings (for example PostGIS EWKB to WKT) without geometric operations
- You convert many small geometries one at a time from Python or Rust

## Skip it when

- You already hold shapely geometries or need validation, reprojection or spatial operations
- You convert large geometries from WKB to WKT, where the gain was 1.2x-3x

## How it is fast

It streams text to bytes (and back) directly, writing count fields as placeholders and patching them afterwards, instead of building a GEOS geometry object and serializing it again as shapely does.

## What it costs

- Output is little-endian EWKB for full conversions; it does no geometry validation

## Problems with the evidence

- Author-run microbenchmark; shapely is called per scalar geometry, not through its vectorized array API
- The 100x-588x to_wkt rows compare a pass-through fast path with a full shapely parse and re-serialization
- Trusted-valid fast paths may pass malformed geometry bodies through as invalid output, per the README

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> *2026-05-05 — Python 3.12.3 — 12th Gen Intel(R) Core(TM) i7-12700KF*
>
> — [github.com/adrien-berchet/wkb_wkt_converter/blob/740fbfdb2378857d23…](https://github.com/adrien-berchet/wkb_wkt_converter/blob/740fbfdb2378857d2383ead3bdd3b094f60d9d67/README.md)

> Times are mean latency per call (lower is better). Speedup = shapely mean ÷ wkb_wkt_converter mean.
>
> — [github.com/adrien-berchet/wkb_wkt_converter/blob/740fbfdb2378857d23…](https://github.com/adrien-berchet/wkb_wkt_converter/blob/740fbfdb2378857d2383ead3bdd3b094f60d9d67/README.md)

> | Point | 140 ns | 5.2 µs | 37.3× |
>
> — [github.com/adrien-berchet/wkb_wkt_converter/blob/740fbfdb2378857d23…](https://github.com/adrien-berchet/wkb_wkt_converter/blob/740fbfdb2378857d2383ead3bdd3b094f60d9d67/README.md)

> | Polygon (1000 pts) | 40.7 µs | 444.0 µs | 10.9× |
>
> — [github.com/adrien-berchet/wkb_wkt_converter/blob/740fbfdb2378857d23…](https://github.com/adrien-berchet/wkb_wkt_converter/blob/740fbfdb2378857d2383ead3bdd3b094f60d9d67/README.md)

> | Point | 148 ns | 3.9 µs | 26.3× |
>
> — [github.com/adrien-berchet/wkb_wkt_converter/blob/740fbfdb2378857d23…](https://github.com/adrien-berchet/wkb_wkt_converter/blob/740fbfdb2378857d2383ead3bdd3b094f60d9d67/README.md)

> | LineString (1000 pts) | 38.9 µs | 118.2 µs | 3.0× |
>
> — [github.com/adrien-berchet/wkb_wkt_converter/blob/740fbfdb2378857d23…](https://github.com/adrien-berchet/wkb_wkt_converter/blob/740fbfdb2378857d2383ead3bdd3b094f60d9d67/README.md)

> | Polygon (1000 pts) | 118.3 µs | 140.8 µs | 1.2× |
>
> — [github.com/adrien-berchet/wkb_wkt_converter/blob/740fbfdb2378857d23…](https://github.com/adrien-berchet/wkb_wkt_converter/blob/740fbfdb2378857d2383ead3bdd3b094f60d9d67/README.md)

> #### `to_wkt(wkt)` — `normalize_wkt=False` (fast path, no WKB round-trip)
>
> — [github.com/adrien-berchet/wkb_wkt_converter/blob/740fbfdb2378857d23…](https://github.com/adrien-berchet/wkb_wkt_converter/blob/740fbfdb2378857d2383ead3bdd3b094f60d9d67/README.md)

> | LineString (1000 pts) | 521 ns | 306.5 µs | 588.0× |
>
> — [github.com/adrien-berchet/wkb_wkt_converter/blob/740fbfdb2378857d23…](https://github.com/adrien-berchet/wkb_wkt_converter/blob/740fbfdb2378857d2383ead3bdd3b094f60d9d67/README.md)

> trusted-valid fast paths may pass through malformed   geometry bodies as invalid output bytes/text.
>
> — [github.com/adrien-berchet/wkb_wkt_converter/blob/740fbfdb2378857d23…](https://github.com/adrien-berchet/wkb_wkt_converter/blob/740fbfdb2378857d2383ead3bdd3b094f60d9d67/README.md)

> benchmark(lambda: to_wkb(from_wkt(wkt)))
>
> — [github.com/adrien-berchet/wkb_wkt_converter/blob/740fbfdb2378857d23…](https://github.com/adrien-berchet/wkb_wkt_converter/blob/740fbfdb2378857d2383ead3bdd3b094f60d9d67/benchmarks/bench_python_api.py)

</details>
