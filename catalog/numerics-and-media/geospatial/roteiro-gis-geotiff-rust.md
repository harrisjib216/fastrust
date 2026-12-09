# geotiff-rust (tiff-reader / geotiff-reader, pure-Rust GeoTIFF and COG)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Geospatial formats and algorithms](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Pure-Rust GeoTIFF/COG reader; 1.1-1.4x faster than single-threaded GDAL (via Python) on single-band rasters while decoding on all cores; its 26-38x planar results time a Python loop.

| | |
|---|---|
| **Beats** | GDAL (the GTiff driver), here called through its Python bindings |
| **Claimed result** | Report (Criterion means, Apple M1, Docker), Rust mmap / safe file / GDAL helper: tiff-reader full decode 14.34 ms / 15.44 ms / 19.78 ms; geotiff-reader open + full decode 15.19 ms / 16.36 ms / 18.28 ms; that is 1.28x and 1.12x for the default safe file mode and 1.38x and 1.20x with mmap (derived from page data). Planar 3-band cases: tiff-reader planar full decode 11.67 ms / 14.68 ms / 391.95 ms, geotiff-writer multiband planar COG decode 11.28 ms / 18.92 ms / 428.52 ms, geotiff-reader planar open + full decode 11.40 ms / 12.50 ms / 402.99 ms, 26.7x to 38.0x (derived from page data) but dominated by a per-pixel Python loop in the GDAL helper, so not a GDAL measurement. Safe file mode is +7.7% to +67.7% slower than mmap. |
| **Workload** | Open and fully decode synthetic tiled (256x256), Deflate-compressed u16 rasters generated at benchmark time: a 2048x2048 single-band TIFF and a matching GeoTIFF with EPSG:32615 metadata, a 1024x1024 3-band planar TIFF, and a 3-band planar COG with internal overviews. Outputs are checked by byte length and hash against GDAL before timing. GDAL is timed inside a Python process (gdal.Open plus band ReadRaster, plus band interleaving for multi-band files), excluding interpreter start-up. |
| **Metric** | time per open plus full decode (Criterion mean) |
| **Hardware** | Apple M1 |
| **OS** | macOS 13.0 host; benchmarks run in a Linux Docker container (rust:1.88-bookworm image) |
| **Toolchain** | rustc 1.91.0 (Dockerized); GDAL from Debian bookworm's gdal-bin and python3-gdal, version not stated; geotiff-rust after v0.6.1 (compared with v0.6.1 in the same run) |
| **Measured** | 2026-06-13 |
| **Last commit** | 2026-11-13 |
| **Platforms** | All Rust targets with std; optional HTTP range reads for remote COGs |
| **Install** | cargo add geotiff-reader (or tiff-reader for plain TIFF/BigTIFF) |
| **Links** | [repository](https://github.com/roteiro-gis/geotiff-rust) · [documentation](https://docs.rs/geotiff-reader) · [benchmark](https://github.com/roteiro-gis/geotiff-rust/blob/c906b870a3b077628611d5583209d9a9a3abf827/docs/benchmark-report.md) |

## Verdict

The report's 26x to 38x leads on band-separate (planar) rasters do not measure GDAL: for any raster with more than one band, the GDAL helper's timed region re-interleaves the bands with a per-pixel Python loop over 1,048,576 pixels, which accounts for the 392 to 429 ms. On the single-band 2048x2048 Deflate fixtures, where GDAL's ReadRaster does the work, the default safe file-backed reader is only 1.12x to 1.28x faster (1.20x to 1.38x with opt-in mmap), and that compares the Rust reader decoding tiles in parallel with rayon (on by default) against GDAL decoding on one thread, since the helper does not set GDAL_NUM_THREADS. The run is from June 2026, five minor versions before the current 0.11.1.

**Why tier A:** The Docker image, the Criterion benches, the Python GDAL helper and the run script are in the repository, and the report states the machine (Apple M1, macOS 13) and rustc 1.91.0. First-party; the GDAL version is not stated (the image installs Debian bookworm's gdal-bin and python3-gdal).

## Use it when

- You want to read or write GeoTIFF/COG without linking GDAL or any C library, for example in a static binary or a WASM-adjacent toolchain
- You read whole tiled rasters into ndarray and have spare cores for parallel tile decoding

## Skip it when

- You already use GDAL and can turn on its own multi-threaded decoding (GDAL_NUM_THREADS): the published comparison leaves it single-threaded, so it gives no reason to switch for speed
- You need reprojection, warping, resampling or the many raster formats GDAL handles: this covers TIFF, GeoTIFF and COG only

## How it is fast

Tiles and strips are decompressed in parallel with rayon (a default feature), Deflate goes through flate2 on the zlib-rs backend, and decoded samples are written straight into an ndarray. An opt-in memory-mapped open avoids read syscalls; the safe default reads through the file and costs 8% to 68% more in the same benchmarks.

## What it costs

- The fastest mode, memory-mapped open, is unsafe (the file must not change underneath it); the safe default is up to 68% slower on these benchmarks
- Far narrower than GDAL: no other raster formats, no warping or reprojection

## Problems with the evidence

- The planar 3-band GDAL timings (392 to 429 ms) are mostly the helper's Python per-pixel band interleaving inside the timed region, not GDAL decoding; the report itself warns that the helper 'should not be read as a direct GDAL C API ceiling'
- Rust decodes tiles on all cores by default while GDAL runs single-threaded in the helper, so even the 1.1x to 1.4x single-band gap is not like for like
- One machine, synthetic fixtures only; the real-world interoperability corpus is not timed
- Measured in June 2026 against code just after v0.6.1; the crates are now at 0.11.1 and the report has not been rerun

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-08</summary>

> - Machine: Apple M1 - OS: macOS 13.0 - Architecture: `arm64` - Benchmark toolchain: Dockerized `rustc 1.91.0`
>
> — [github.com/roteiro-gis/geotiff-rust/blob/c906b870a3b077628611d55832…](https://github.com/roteiro-gis/geotiff-rust/blob/c906b870a3b077628611d5583209d9a9a3abf827/docs/benchmark-report.md)

> Date: 2026-06-13
>
> — [github.com/roteiro-gis/geotiff-rust/blob/c906b870a3b077628611d55832…](https://github.com/roteiro-gis/geotiff-rust/blob/c906b870a3b077628611d5583209d9a9a3abf827/docs/benchmark-report.md)

> | `tiff-reader` full decode | 14.34 ms | 15.44 ms | +7.7% | 19.78 ms | | `tiff-reader` planar full decode | 11.67 ms | 14.68 ms | +25.8% | 391.95 ms | | `geotiff-writer` multiband planar COG decode | 11.28 ms | 18.92 ms | +67.7% | 428.52 ms | | `geotiff-reader` open + full decode | 15.19 ms | 16.36 ms | +7.7% | 18.28 ms | | `geotiff-reader` planar open + full decode | 11.40 ms | 12.50 ms | +9.6% |…
>
> — [github.com/roteiro-gis/geotiff-rust/blob/c906b870a3b077628611d55832…](https://github.com/roteiro-gis/geotiff-rust/blob/c906b870a3b077628611d5583209d9a9a3abf827/docs/benchmark-report.md)

> - The `tiff-reader` benchmark uses a synthetic 2048x2048 tiled,   Deflate-compressed `u16` TIFF fixture generated at benchmark time.
>
> — [github.com/roteiro-gis/geotiff-rust/blob/c906b870a3b077628611d55832…](https://github.com/roteiro-gis/geotiff-rust/blob/c906b870a3b077628611d5583209d9a9a3abf827/docs/benchmark-report.md)

> - The comparison target is the repo's Python GDAL helper, not a direct GDAL C API benchmark.
>
> — [github.com/roteiro-gis/geotiff-rust/blob/c906b870a3b077628611d55832…](https://github.com/roteiro-gis/geotiff-rust/blob/c906b870a3b077628611d5583209d9a9a3abf827/docs/benchmark-report.md)

> Current safe file-backed timings remain faster than the GDAL helper in this   run, but the GDAL helper is a Python subprocess benchmark target and should   not be read as a direct GDAL C API ceiling.
>
> — [github.com/roteiro-gis/geotiff-rust/blob/c906b870a3b077628611d55832…](https://github.com/roteiro-gis/geotiff-rust/blob/c906b870a3b077628611d5583209d9a9a3abf827/docs/benchmark-report.md)

>     for band_offset, payload in enumerate(per_band):         for pixel_index in range(pixel_count):
>
> — [github.com/roteiro-gis/geotiff-rust/blob/c906b870a3b077628611d55832…](https://github.com/roteiro-gis/geotiff-rust/blob/c906b870a3b077628611d5583209d9a9a3abf827/scripts/reference_gdal.py)

>         start = time.perf_counter()         dataset = dataset_or_exit(args.path)         data, _, _, _ = interleaved_bytes(dataset, None)         timings.append(time.perf_counter() - start)
>
> — [github.com/roteiro-gis/geotiff-rust/blob/c906b870a3b077628611d55832…](https://github.com/roteiro-gis/geotiff-rust/blob/c906b870a3b077628611d5583209d9a9a3abf827/scripts/reference_gdal.py)

>     let width = 1024u32;     let height = 1024u32;
>
> — [github.com/roteiro-gis/geotiff-rust/blob/c906b870a3b077628611d55832…](https://github.com/roteiro-gis/geotiff-rust/blob/c906b870a3b077628611d5583209d9a9a3abf827/integration-tests/tiff-integration/benches/reference_compare_bench.rs)

> .samples_per_pixel(3)
>
> — [github.com/roteiro-gis/geotiff-rust/blob/c906b870a3b077628611d55832…](https://github.com/roteiro-gis/geotiff-rust/blob/c906b870a3b077628611d5583209d9a9a3abf827/integration-tests/tiff-integration/benches/reference_compare_bench.rs)

> default = ["rayon", "jpeg", "zstd", "webp"]
>
> — [github.com/roteiro-gis/geotiff-rust/blob/c906b870a3b077628611d55832…](https://github.com/roteiro-gis/geotiff-rust/blob/c906b870a3b077628611d5583209d9a9a3abf827/tiff-reader/Cargo.toml)

> relevant_specs.par_iter().try_for_each(|&spec| {
>
> — [github.com/roteiro-gis/geotiff-rust/blob/c906b870a3b077628611d55832…](https://github.com/roteiro-gis/geotiff-rust/blob/c906b870a3b077628611d5583209d9a9a3abf827/tiff-reader/src/tile.rs)

> FROM rust:1.88-bookworm
>
> — [github.com/roteiro-gis/geotiff-rust/blob/c906b870a3b077628611d55832…](https://github.com/roteiro-gis/geotiff-rust/blob/c906b870a3b077628611d5583209d9a9a3abf827/docker/reference.Dockerfile)

> version = "0.11.1"
>
> — [github.com/roteiro-gis/geotiff-rust/blob/c906b870a3b077628611d55832…](https://github.com/roteiro-gis/geotiff-rust/blob/c906b870a3b077628611d5583209d9a9a3abf827/Cargo.toml)

</details>
