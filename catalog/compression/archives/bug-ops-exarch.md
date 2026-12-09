# exarch (secure archive extraction in Rust, with Python and Node bindings)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Archives (zip, tar)](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust (with PyO3 and napi-rs bindings)` · `MIT OR Apache-2.0` · 🟢 active

> Rust archive extractor with built-in zip-bomb and path-traversal checks; about as fast as Python's tarfile/zipfile (1.10x on average), not meaningfully faster.

| | |
|---|---|
| **Beats** | Python tarfile with filter='data' and zipfile.extractall (also Node tar/adm-zip) |
| **Claimed result** | vs Python tarfile/zipfile: 1.10x average, 1.43x max; vs Node.js tar/adm-zip: 1.75x average, 4.69x max |
| **Workload** | Extracting TAR and ZIP fixture archives to a temporary directory |
| **Metric** | Average speedup ratio |
| **Last commit** | 2026-12-07 |
| **Platforms** | crates.io, PyPI and npm packages |
| **Install** | pip install exarch |
| **Links** | [repository](https://github.com/bug-ops/exarch) · [documentation](https://pypi.org/project/exarch/) · [benchmark](https://github.com/bug-ops/exarch/blob/22487d1b2c5afa3d19466e95c52e7b3cb62b268c/benches/compare_python.py) |

## Verdict

The README says exarch outperforms native archive libraries, but against Python the published figure is a 1.10x average (1.43x best case) with no per-archive results, hardware or versions; a 10% difference on filesystem-bound extraction is small enough to be noise. The comparison itself is fair: Python's tarfile runs in its secure filter='data' mode while exarch applies its own size limits and path checks. The project's real selling point is safe extraction (zip-bomb, traversal and symlink checks) at roughly native speed, not a speedup.

**Why tier D:** First-party summary averages only; the comparison script is public but no results, machine or versions are published.

## Use it when

- Extracting untrusted archives where you want enforced size, ratio and path limits

## Skip it when

- Speed is the goal: Python 3.12+'s tarfile with filter='data' is within about 10%

## How it is fast

Extraction streams entries through Rust tar/zip readers with validation done per entry and permissions set atomically, avoiding Python-level per-member overhead.

## What it costs

- Extra native dependency for safety features

## Problems with the evidence

- Only averages published, no per-archive data or hardware

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> | vs Python tarfile/zipfile | **1.10x** faster | 1.43x | | vs Node.js tar/adm-zip | **1.75x** faster | 4.69x |
>
> — [github.com/bug-ops/exarch/blob/22487d1b2c5afa3d19466e95c52e7b3cb62b…](https://github.com/bug-ops/exarch/blob/22487d1b2c5afa3d19466e95c52e7b3cb62b268c/README.md)

> exarch uses optimized I/O with atomic permission setting to outperform native archive libraries:
>
> — [github.com/bug-ops/exarch/blob/22487d1b2c5afa3d19466e95c52e7b3cb62b…](https://github.com/bug-ops/exarch/blob/22487d1b2c5afa3d19466e95c52e7b3cb62b268c/README.md)

> tar.extractall(tmpdir, filter='data')
>
> — [github.com/bug-ops/exarch/blob/22487d1b2c5afa3d19466e95c52e7b3cb62b…](https://github.com/bug-ops/exarch/blob/22487d1b2c5afa3d19466e95c52e7b3cb62b268c/benches/compare_python.py)

> config = exarch.SecurityConfig().max_file_size(500*1024*1024).max_total_size(1024*1024*1024)
>
> — [github.com/bug-ops/exarch/blob/22487d1b2c5afa3d19466e95c52e7b3cb62b…](https://github.com/bug-ops/exarch/blob/22487d1b2c5afa3d19466e95c52e7b3cb62b268c/benches/compare_python.py)

</details>
