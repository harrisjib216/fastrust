# imgdd (perceptual image hashing for Python, against imagehash)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (Python bindings via PyO3)` · `GPL-3.0-or-later` · 🟡 stale

> Rust perceptual hashing for Python whose '60-95% faster than imagehash' compares a multi-threaded Nearest-filter run with single-threaded LANCZOS imagehash.

| | |
|---|---|
| **Beats** | The imagehash Python package (Pillow + NumPy/SciPy/PyWavelets), one image at a time |
| **Claimed result** | Intel i5-8365U, ms per image (avg): dHash 1.6148 vs 5.5629, aHash 2.055 vs 8.346, pHash 2.361 vs 7.896, wHash 2.192 vs 62.656; README 'outperforms imagehash by ~60%–95%' |
| **Workload** | Hashing the repository's test image folder (about 22 JPEG/PNG files) 100 times after warm-up, time divided by image count |
| **Metric** | time per image |
| **Hardware** | Intel Core i5-8365U (4 cores, 8 threads) |
| **Measured** | 2025-02 |
| **Last commit** | 2025-02-06 |
| **Platforms** | Python wheels (Linux, macOS, Windows) |
| **Install** | pip install imgdd |
| **Links** | [repository](https://github.com/aastopher/imgdd) · [documentation](https://aastopher.github.io/imgdd/latest/) · [benchmark](https://github.com/aastopher/imgdd/blob/3dcfca57bddbdb52bf8e6ec8658f70f49639ab52/crates/imgddpy/docs/benches.md) |

## Verdict

The per-image times (e.g. dHash 1.6148 ms vs 5.5629 ms, wHash 2.192 ms vs 62.656 ms average; 3.4-29x, derived from page data) come from timing imgdd's dd.hash over a whole directory, which hashes files in parallel with rayon on a 4-core/8-thread laptop, against a single-threaded Python loop over imagehash, then dividing both by the image count. imgdd was also run with the Nearest resize filter while imagehash resizes with LANCZOS, which is more expensive and gives different hashes. Some speedup is expected from Rust decoding and resizing, but the published ratios mix parallelism and a cheaper filter into it.

**Why tier C:** First-party; the comparison script (crates/imgddpy/comparison/compare.py) and the CPU are public, but the comparison is not like for like and runs on 22 test images.

## Use it when

- Deduplicating large image folders from Python where whole-directory, multi-core hashing is what you want

## Skip it when

- You need hashes compatible with imagehash: the default filter and implementation differ
- Per-image hashing of in-memory images (the API works on directory paths)

## How it is fast

Decodes and resizes images with the Rust image crate and computes the hashes natively, hashing all files of a directory in parallel with rayon.

## What it costs

- GPL-3.0 licence

## Problems with the evidence

- Parallel imgdd vs sequential imagehash
- Different resize filters (Nearest vs LANCZOS)
- Tiny test set

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> | Avg Time    | 1.6148     | 5.5629         | 70.97           |
>
> — [github.com/aastopher/imgdd/blob/3dcfca57bddbdb52bf8e6ec8658f70f4963…](https://github.com/aastopher/imgdd/blob/3dcfca57bddbdb52bf8e6ec8658f70f49639ab52/crates/imgddpy/docs/benches.md)

> | Avg Time    | 2.055      | 8.346          | 75.38           |
>
> — [github.com/aastopher/imgdd/blob/3dcfca57bddbdb52bf8e6ec8658f70f4963…](https://github.com/aastopher/imgdd/blob/3dcfca57bddbdb52bf8e6ec8658f70f49639ab52/crates/imgddpy/docs/benches.md)

> |Avg Time|2.361|7.896|70.10|
>
> — [github.com/aastopher/imgdd/blob/3dcfca57bddbdb52bf8e6ec8658f70f4963…](https://github.com/aastopher/imgdd/blob/3dcfca57bddbdb52bf8e6ec8658f70f49639ab52/crates/imgddpy/docs/benches.md)

> |Avg Time|2.192|62.656|96.50|
>
> — [github.com/aastopher/imgdd/blob/3dcfca57bddbdb52bf8e6ec8658f70f4963…](https://github.com/aastopher/imgdd/blob/3dcfca57bddbdb52bf8e6ec8658f70f49639ab52/crates/imgddpy/docs/benches.md)

> - **CPU**: Intel(R) Core(TM) i5-8365U CPU @ 1.60GHz     - **Cores**: 4 (8 Threads)
>
> — [github.com/aastopher/imgdd/blob/3dcfca57bddbdb52bf8e6ec8658f70f4963…](https://github.com/aastopher/imgdd/blob/3dcfca57bddbdb52bf8e6ec8658f70f49639ab52/crates/imgddpy/docs/benches.md)

> imgdd consistently outperforms imagehash by ~60%–95%
>
> — [github.com/aastopher/imgdd/blob/3dcfca57bddbdb52bf8e6ec8658f70f4963…](https://github.com/aastopher/imgdd/blob/3dcfca57bddbdb52bf8e6ec8658f70f49639ab52/README.md)

> dd.hash(path=path, algo=algo, filter="Nearest", sort=False)
>
> — [github.com/aastopher/imgdd/blob/3dcfca57bddbdb52bf8e6ec8658f70f4963…](https://github.com/aastopher/imgdd/blob/3dcfca57bddbdb52bf8e6ec8658f70f49639ab52/crates/imgddpy/comparison/compare.py)

> results[key] /= num_images  # Convert to per-image timing
>
> — [github.com/aastopher/imgdd/blob/3dcfca57bddbdb52bf8e6ec8658f70f4963…](https://github.com/aastopher/imgdd/blob/3dcfca57bddbdb52bf8e6ec8658f70f49639ab52/crates/imgddpy/comparison/compare.py)

> let hash_paths: Vec<(u64, PathBuf)> = files         .par_iter()
>
> — [github.com/aastopher/imgdd/blob/3dcfca57bddbdb52bf8e6ec8658f70f4963…](https://github.com/aastopher/imgdd/blob/3dcfca57bddbdb52bf8e6ec8658f70f49639ab52/crates/imgddcore/src/dedupe.rs)

> image = image.convert('L').resize((hash_size + 1, hash_size), ANTIALIAS)
>
> — [github.com/JohannesBuchner/imagehash/blob/b7a074b9de08792a4cafdf9a8…](https://github.com/JohannesBuchner/imagehash/blob/b7a074b9de08792a4cafdf9a8d3dac47a02693f7/imagehash/__init__.py)

> ANTIALIAS = Image.Resampling.LANCZOS
>
> — [github.com/JohannesBuchner/imagehash/blob/b7a074b9de08792a4cafdf9a8…](https://github.com/JohannesBuchner/imagehash/blob/b7a074b9de08792a4cafdf9a8d3dac47a02693f7/imagehash/__init__.py)

</details>
