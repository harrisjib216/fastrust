# snapconfig (cached config loader for Python, against json, PyYAML, tomllib and python-dotenv)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust (PyO3, rkyv, simd-json) with a Python API` · `MIT` · 🟡 stale

> Caches parsed config files as memory-mapped rkyv archives; its thousands-fold cached speedups time opening the map, not reading values.

| | |
|---|---|
| **Beats** | json.load, yaml.safe_load (PyYAML), tomllib.load and python-dotenv's dotenv_values |
| **Claimed result** | M3 Pro: cold first load slower than json, 3-170x faster than YAML/TOML/ENV parsers; cached load (mmap only, ~30µs) 3-5,000x faster than json and 50-7,000x faster than YAML/TOML/ENV |
| **Workload** | Loading generated flat and nested JSON, YAML, TOML and .env configuration files of various sizes, first with a cleared cache and then from snapconfig's cache |
| **Metric** | mean wall time per load |
| **Hardware** | Apple M3 Pro |
| **OS** | macOS |
| **Last commit** | 2026-01-05 |
| **Platforms** | CPython 3.8+ wheels from PyPI |
| **Install** | pip install snapconfig |
| **Links** | [repository](https://github.com/scottydelta/snapconfig) · [documentation](https://pypi.org/project/snapconfig/) · [benchmark](https://github.com/scottydelta/snapconfig/blob/95ce0f1d382ac48f0209b7fbd289e55752831c0f/README.md) |

## Verdict

The 3-5,000x and 50-7,000x cached-load figures time snapconfig.load returning a memory-mapped rkyv view without reading any values, against parsers that build a complete Python dict, so the work compared differs; per-key access cost on the cached view is not measured. On a first (cold) load snapconfig is slower than Python's json module, as the README says, and faster than PyYAML, tomllib and python-dotenv (3-170x). The per-file timings exist only as a PNG image.

**Why tier D:** First-party; benchmark.py is in the repository and the machine is an M3 Pro, but the README gives only ranges in text with the actual table as an image.

## Use it when

- Large configuration files (package-lock.json-sized) read by many short-lived processes or workers

## Skip it when

- Small configs loaded once, where json.load is already faster on a cold start
- You need real Python dicts to mutate or serialise

## How it is fast

The first load parses the file in Rust and writes a binary rkyv archive next to it; later loads check freshness and mmap that archive, exposing a dict-like proxy that decodes values lazily on access.

## What it costs

- Writes a .snapconfig cache file beside each source file

## Problems with the evidence

- Cached timings exclude value access
- Numbers are published as an image; text gives only ranges

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> Numbers from running `pipenv run python benchmark.py` on an M3 Pro (see `benchmark.py` for exact scenarios).
>
> — [github.com/scottydelta/snapconfig/blob/95ce0f1d382ac48f0209b7fbd289…](https://github.com/scottydelta/snapconfig/blob/95ce0f1d382ac48f0209b7fbd289e55752831c0f/README.md)

> | Cold (first load) | Parse + compile + write cache | Slower | **3-170x faster** | | Cached (subsequent) | mmap() only | **3-5,000x faster** | **50-7,000x faster** |
>
> — [github.com/scottydelta/snapconfig/blob/95ce0f1d382ac48f0209b7fbd289…](https://github.com/scottydelta/snapconfig/blob/95ce0f1d382ac48f0209b7fbd289e55752831c0f/README.md)

> Cold loads are slower than Python's `json` module (it's highly optimized C code), but faster than `pyyaml`, `tomllib`, and `python-dotenv`.
>
> — [github.com/scottydelta/snapconfig/blob/95ce0f1d382ac48f0209b7fbd289…](https://github.com/scottydelta/snapconfig/blob/95ce0f1d382ac48f0209b7fbd289e55752831c0f/README.md)

> Subsequent:                              mmap() → zero-copy access (~30µs)
>
> — [github.com/scottydelta/snapconfig/blob/95ce0f1d382ac48f0209b7fbd289…](https://github.com/scottydelta/snapconfig/blob/95ce0f1d382ac48f0209b7fbd289e55752831c0f/README.md)

> snapconfig.load(str(path))     cached_min, cached_avg = benchmark(snapconfig.load, str(path), iterations=20)
>
> — [github.com/scottydelta/snapconfig/blob/95ce0f1d382ac48f0209b7fbd289…](https://github.com/scottydelta/snapconfig/blob/95ce0f1d382ac48f0209b7fbd289e55752831c0f/benchmark.py)

> pkg_min, pkg_avg = benchmark(lambda p: json.load(open(p)), str(path))
>
> — [github.com/scottydelta/snapconfig/blob/95ce0f1d382ac48f0209b7fbd289…](https://github.com/scottydelta/snapconfig/blob/95ce0f1d382ac48f0209b7fbd289e55752831c0f/benchmark.py)

</details>
