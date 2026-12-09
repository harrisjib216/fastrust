# qoi (Python QOI image codec, wrapping the qoi Rust crate)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Images](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PyO3, wrapping the qoi crate)` · `MIT` · 🟢 active

> QOI image encoding and decoding for NumPy arrays from Python, 4-60x faster to encode than PNG via Pillow or OpenCV at the cost of larger files.

| | |
|---|---|
| **Beats** | Lossless PNG through Pillow and OpenCV (cv2) from NumPy arrays |
| **Claimed result** | Koi photo (6075.0 kb raw): encode 12.04 ms vs 801.69 ms (PIL) and 51.01 ms (OpenCV); decode 8.83 ms vs 50.21 ms and 34.07 ms; size 3489.0 kb vs 2821.5 kb and 3121.5 kb. README summary: 4x-60x faster to encode and 3x-13x faster to decode. All black: 32.7 kb vs 6.0 kb (PIL) |
| **Workload** | Single-threaded lossless encode and decode of three 6 MB RGB arrays (all black, a photo, random noise) to and from bytes, 20 repetitions, through Pillow, OpenCV and qoi |
| **Metric** | time per encode and decode; encoded size |
| **Hardware** | Intel Core i7-12700H |
| **OS** | WSL2 (Windows) |
| **Last commit** | 2026-10-02 |
| **Platforms** | CPython 3.11+ abi3 wheels plus a free-threaded 3.14t wheel |
| **Install** | pip install qoi |
| **Links** | [repository](https://github.com/kodonnell/qoi) · [documentation](https://pypi.org/project/qoi/) · [benchmark](https://github.com/kodonnell/qoi/blob/68707a7fa0a1c54b69f27c8b167b505995f049c5/README.md#single-threaded-benchmarks) |

## Verdict

On a 6 MB RGB photo QOI encodes in 12.04 ms against 801.69 ms for Pillow's PNG and 51.01 ms for OpenCV's, and decodes in 8.83 ms against 50.21 and 34.07 ms; the files are larger (3489 kb vs 2821.5 kb with Pillow), and on an all-black image five times larger. The speed claim holds; 'comparable compression' is generous for uniform images.

**Why tier C:** First-party; CPU and the exact benchmark command are given and the harness ships in the package, but no Python, Pillow or OpenCV versions and no date. The table was committed with the Rust port on 2026-10-02.

## Use it when

- Caching or streaming many lossless frames from Python where encode speed matters more than size
- You control both the writer and the reader

## Skip it when

- Files must be opened by browsers or common tools
- Images with large uniform areas, where PNG files were five times smaller

## How it is fast

QOI is a single-pass byte-oriented format (runs, a 64-entry color index and small deltas) with no Deflate stage, and the encoder is the qoi Rust crate called once per image on the NumPy buffer; Pillow's PNG encoder spends most of its time in zlib.

## What it costs

- Larger files than PNG on most images
- No metadata, color profiles or 16-bit channels

## Problems with the evidence

- Pillow results include converting PIL images back to arrays, which the README itself notes is not fair to PIL
- No library versions or date; one WSL2 laptop
- The underlying format's speed lead is already covered by the qoi-rust entry; this entry is the Python-level comparison

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> | koi photo                 | PIL    | png    | 6075.0     | 801.69      | 2821.5      | 50.21       | 1.00 | | koi photo                 | opencv | png    | 6075.0     | 51.01       | 3121.5      | 34.07       | 1.00 | | koi photo                 | qoi    | qoi    | 6075.0     | 12.04       | 3489.0      | 8.83        | 1.00 |
>
> — [github.com/kodonnell/qoi/blob/68707a7fa0a1c54b69f27c8b167b505995f04…](https://github.com/kodonnell/qoi/blob/68707a7fa0a1c54b69f27c8b167b505995f049c5/README.md)

> | all black ('best' case)   | PIL    | png    | 6075.0     | 17.16       | 6.0         | 5.01        | 1.00 |
>
> — [github.com/kodonnell/qoi/blob/68707a7fa0a1c54b69f27c8b167b505995f04…](https://github.com/kodonnell/qoi/blob/68707a7fa0a1c54b69f27c8b167b505995f049c5/README.md)

> | all black ('best' case)   | qoi    | qoi    | 6075.0     | 1.75        | 32.7        | 0.63        | 1.00 |
>
> — [github.com/kodonnell/qoi/blob/68707a7fa0a1c54b69f27c8b167b505995f04…](https://github.com/kodonnell/qoi/blob/68707a7fa0a1c54b69f27c8b167b505995f049c5/README.md)

> So `qoi` isn't far off PNG in terms of compression, but 4x-60x faster to encode and 3x-13x faster to decode.
>
> — [github.com/kodonnell/qoi/blob/68707a7fa0a1c54b69f27c8b167b505995f04…](https://github.com/kodonnell/qoi/blob/68707a7fa0a1c54b69f27c8b167b505995f049c5/README.md)

> Produced with `python -m qoi.benchmark --implementations=qoi,opencv,pil --formats=png,qoi --tests=20` on an i7-12700H (WSL2).
>
> — [github.com/kodonnell/qoi/blob/68707a7fa0a1c54b69f27c8b167b505995f04…](https://github.com/kodonnell/qoi/blob/68707a7fa0a1c54b69f27c8b167b505995f049c5/README.md)

> In some sense, this isn't fair, as PIL will be faster if you're dealing with PIL images.
>
> — [github.com/kodonnell/qoi/blob/68707a7fa0a1c54b69f27c8b167b505995f04…](https://github.com/kodonnell/qoi/blob/68707a7fa0a1c54b69f27c8b167b505995f049c5/README.md)

</details>
