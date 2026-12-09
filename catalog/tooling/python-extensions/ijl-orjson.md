# orjson (JSON for Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust core with a Python (CPython C API) interface` · `MPL-2.0 AND (Apache-2.0 OR MIT)` · 🟢 active

> Rust-implemented JSON library for Python; about 11-14x faster than the standard json module at serializing and 2-6x at parsing in its own tables, 6.8x and 2.0x in an independent run.

| | |
|---|---|
| **Beats** | Python's standard library json module (CPython 3.11); ujson 5.10.0 in orjson's July 2024 tables and ujson 5.9.0 in msgspec's independent run |
| **Claimed result** | orjson README: dumps() 'something like 10x as fast as json', loads() 'something like 2x'. Median latency vs json: twitter.json serialization 0.1 vs 1.3 ms (11.1), deserialization 0.5 vs 2.2 ms (4.2); github.json 13.6 and 2.2; citm_catalog.json 11.8 and 3.1; canada.json 2.5 vs 29.8 ms (11.9) and 3 vs 18 ms (6); numpy float64 array 105 vs 1,481 ms (14.2). Earlier tables (orjson 3.10.6) against ujson: twitter.json serialization 7.3, deserialization 2.1; canada.json 3.9 and 2.4. msgspec's benchmark: encode 0.18 ms vs json 1.23 ms (6.8x) and ujson 0.63 ms (3.5x), decode 0.46 ms vs 0.92 ms (2.0x) and 0.86 ms (1.8x) (derived from page data). msgspec, 77 MiB conda-forge repodata.json decode: orjson 691.7 ms vs json 868.6 ms and ujson 1087.0 ms, peak memory 406.3 MiB vs 295.0 MiB |
| **Workload** | orjson: dumps and loads of four standard documents (twitter.json, github.json, citm_catalog.json, canada.json) in CPython, median latency, plus serializing a 50000x100 float64 numpy array (json goes through ndarray.tolist()). msgspec: encode and decode of a generated directory tree of nested dicts with string and integer fields, timed with timeit; separately, decoding the 77 MiB conda-forge noarch repodata.json once. |
| **Metric** | latency |
| **Hardware** | x86-64-v4 machine (orjson, CPU model not stated); '~2020 x86 Linux laptop' (msgspec) |
| **OS** | Fedora 42 container (orjson); Linux (msgspec) |
| **Toolchain** | orjson 3.10.11 manylinux wheel from PyPI on Python 3.11.10 (November 2024 tables); orjson 3.10.6 on Python 3.11.9 for the ujson tables; msgspec run with orjson 3.9.10, ujson 5.9.0 on CPython 3.11 |
| **Measured** | 2024-11 |
| **Last commit** | 2026-10-07 |
| **Platforms** | CPython 3.10-3.15 wheels for Linux, macOS and Windows on amd64, aarch64, i686 and armv7; not usable as a Rust crate |
| **Install** | pip install orjson |
| **Links** | [repository](https://github.com/ijl/orjson) · [documentation](https://pypi.org/project/orjson/) · [benchmark](https://github.com/ijl/orjson/blob/bd00937c5c46ab20eb5d7fe1cfc034b906c4578f/README.md) |

## Verdict

orjson says dumps() is 'something like 10x as fast as json' and loads() 'something like 2x'. Its own tables have serialization 11.1x-13.6x and deserialization 2.2x-6x faster than json on four standard documents, and msgspec's independent benchmark, on a different document, has 6.8x for encoding and 2.0x for decoding. The decode gap shrinks to 1.26x on a 77 MiB file, where orjson also uses more memory than json.

**Why tier B:** msgspec's benchmark is independent of orjson (though by the author of a competing library), with public code, library versions and CPython 3.11 stated but only '~2020 x86 Linux laptop' for hardware. orjson's own tables are first-party, with the Python version, OS, wheel and a reproduction script but no CPU model.

## Use it when

- You serialize a lot of JSON from Python: dumps is where the gap is largest (about 7x-14x)
- You serialize numpy arrays, dataclasses or datetimes, which json can only handle through a slow default hook
- You want strict RFC 8259 and UTF-8 checking on input

## Skip it when

- You parse very large documents and memory is tight: on a 77 MiB file msgspec measured orjson at 406.3 MiB peak against json's 295.0 MiB, for only a small time gain
- You need str output, object_hook, or json's keyword options: orjson returns bytes and has a different, flag-based API
- You decode into typed objects: msgspec with a schema was faster still in its own benchmark

## How it is fast

orjson walks Python objects through the C API directly and writes UTF-8 bytes into one growing buffer, with SIMD string escaping and fast integer and float formatting, instead of building str pieces the way json's encoder does. Parsing caches short dict keys and creates Python objects straight from the parser, and it serializes dataclasses, datetimes, UUIDs and numpy arrays natively instead of through a default hook.

## What it costs

- Returns bytes rather than str, so it is not a drop-in replacement for json.dumps
- Higher baseline and peak memory on large inputs: the parser copies the input into a temporary buffer
- Ships only as a Python package; the best performance needs nightly Rust when building from source

## Problems with the evidence

- orjson's current tables date from November 2024 (orjson 3.10.11, Python 3.11.10) while the release is 3.13.0; the README stopped comparing against ujson, rapidjson and simplejson at that point, so the ujson ratios come from the July 2024 version
- msgspec's run is from December 2023 with orjson 3.9.10 on CPython 3.11, and its author makes a competing library
- The README's 'something like 10x' for dumps is at the top of what independent numbers show (6.8x in msgspec's run); the '2x' for loads matches, and on a 77 MiB file the gain fell to about 1.26x (derived from msgspec's table)
- No CPU model is given for either benchmark

## Evidence

<details>
<summary>25 quotes from the sources, checked 2026-12-08</summary>

> something like 10x as fast as `json`, serializes
>
> — [github.com/ijl/orjson/blob/bd00937c5c46ab20eb5d7fe1cfc034b906c4578f…](https://github.com/ijl/orjson/blob/bd00937c5c46ab20eb5d7fe1cfc034b906c4578f/README.md)

> is something like 2x as fast as `json`, and is strictly compliant with UTF-8 and
>
> — [github.com/ijl/orjson/blob/bd00937c5c46ab20eb5d7fe1cfc034b906c4578f…](https://github.com/ijl/orjson/blob/bd00937c5c46ab20eb5d7fe1cfc034b906c4578f/README.md)

> #### twitter.json serialization  | Library   |   Median latency (milliseconds) |   Operations per second |   Relative (latency) | |-----------|---------------------------------|-------------------------|----------------------| | orjson    |                             0.1 |                    8453 |                  1   | | json      |                             1.3 |                     765 |   …
>
> — [github.com/ijl/orjson/blob/bd00937c5c46ab20eb5d7fe1cfc034b906c4578f…](https://github.com/ijl/orjson/blob/bd00937c5c46ab20eb5d7fe1cfc034b906c4578f/README.md)

> | orjson    |                             0.5 |                    1889 |                  1   | | json      |                             2.2 |                     453 |                  4.2 |
>
> — [github.com/ijl/orjson/blob/bd00937c5c46ab20eb5d7fe1cfc034b906c4578f…](https://github.com/ijl/orjson/blob/bd00937c5c46ab20eb5d7fe1cfc034b906c4578f/README.md)

> | json      |                            0.13 |                    7648 |                 13.6 |
>
> — [github.com/ijl/orjson/blob/bd00937c5c46ab20eb5d7fe1cfc034b906c4578f…](https://github.com/ijl/orjson/blob/bd00937c5c46ab20eb5d7fe1cfc034b906c4578f/README.md)

> | json      |                             0.1  |                   10430 |                  2.2 |
>
> — [github.com/ijl/orjson/blob/bd00937c5c46ab20eb5d7fe1cfc034b906c4578f…](https://github.com/ijl/orjson/blob/bd00937c5c46ab20eb5d7fe1cfc034b906c4578f/README.md)

> | json      |                             3   |                     338 |                 11.8 |
>
> — [github.com/ijl/orjson/blob/bd00937c5c46ab20eb5d7fe1cfc034b906c4578f…](https://github.com/ijl/orjson/blob/bd00937c5c46ab20eb5d7fe1cfc034b906c4578f/README.md)

> | json      |                             4   |                     250 |                  3.1 |
>
> — [github.com/ijl/orjson/blob/bd00937c5c46ab20eb5d7fe1cfc034b906c4578f…](https://github.com/ijl/orjson/blob/bd00937c5c46ab20eb5d7fe1cfc034b906c4578f/README.md)

> | orjson    |                             2.5 |                     399 |                  1   | | json      |                            29.8 |                      33 |                 11.9 |
>
> — [github.com/ijl/orjson/blob/bd00937c5c46ab20eb5d7fe1cfc034b906c4578f…](https://github.com/ijl/orjson/blob/bd00937c5c46ab20eb5d7fe1cfc034b906c4578f/README.md)

> | orjson    |                               3 |                     333 |                    1 | | json      |                              18 |                      55 |                    6 |
>
> — [github.com/ijl/orjson/blob/bd00937c5c46ab20eb5d7fe1cfc034b906c4578f…](https://github.com/ijl/orjson/blob/bd00937c5c46ab20eb5d7fe1cfc034b906c4578f/README.md)

> This measures serializing 92MiB of JSON from an `numpy.ndarray` with dimensions of `(50000, 100)` and `numpy.float64` values:
>
> — [github.com/ijl/orjson/blob/bd00937c5c46ab20eb5d7fe1cfc034b906c4578f…](https://github.com/ijl/orjson/blob/bd00937c5c46ab20eb5d7fe1cfc034b906c4578f/README.md)

> | orjson    | 105            |              105 |          1   | | json      | 1,481          |              295 |         14.2 |
>
> — [github.com/ijl/orjson/blob/bd00937c5c46ab20eb5d7fe1cfc034b906c4578f…](https://github.com/ijl/orjson/blob/bd00937c5c46ab20eb5d7fe1cfc034b906c4578f/README.md)

> The above was measured using Python 3.11.10 in a Fedora 42 container on an x86-64-v4 machine using the `orjson-3.10.11-cp311-cp311-manylinux_2_17_x86_64.manylinux2014_x86_64.whl` artifact on PyPI.
>
> — [github.com/ijl/orjson/blob/bd00937c5c46ab20eb5d7fe1cfc034b906c4578f…](https://github.com/ijl/orjson/blob/bd00937c5c46ab20eb5d7fe1cfc034b906c4578f/README.md)

> | ujson      |                             0.9 |                    1088 |                  7.3 |
>
> — [github.com/ijl/orjson/blob/4c05bfafdd2613e20b9be994ec3eaa846700a568…](https://github.com/ijl/orjson/blob/4c05bfafdd2613e20b9be994ec3eaa846700a568/README.md)

> | ujson      |                             1.2 |                     814 |                  2.1 |
>
> — [github.com/ijl/orjson/blob/4c05bfafdd2613e20b9be994ec3eaa846700a568…](https://github.com/ijl/orjson/blob/4c05bfafdd2613e20b9be994ec3eaa846700a568/README.md)

> | ujson      |                             9.6 |                     104 |                  3.9 |
>
> — [github.com/ijl/orjson/blob/4c05bfafdd2613e20b9be994ec3eaa846700a568…](https://github.com/ijl/orjson/blob/4c05bfafdd2613e20b9be994ec3eaa846700a568/README.md)

> | ujson      |                             7.1 |                     141 |                  2.4 |
>
> — [github.com/ijl/orjson/blob/4c05bfafdd2613e20b9be994ec3eaa846700a568…](https://github.com/ijl/orjson/blob/4c05bfafdd2613e20b9be994ec3eaa846700a568/README.md)

> The above was measured using Python 3.11.9 on Linux (amd64) with orjson 3.10.6, ujson 5.10.0, python-rapidson 1.18, and simplejson 3.19.2.
>
> — [github.com/ijl/orjson/blob/4c05bfafdd2613e20b9be994ec3eaa846700a568…](https://github.com/ijl/orjson/blob/4c05bfafdd2613e20b9be994ec3eaa846700a568/README.md)

> In all cases benchmarks were run on my local development machine (a ~2020     x86 Linux laptop) using CPython 3.11.
>
> — [github.com/msgspec/msgspec/blob/104820d07706903522c75d17b67ba15879a…](https://github.com/msgspec/msgspec/blob/104820d07706903522c75d17b67ba15879afdec8/docs/benchmarks.rst)

> - orjson_ (3.9.10) - ujson_ (5.9.0)
>
> — [github.com/msgspec/msgspec/blob/104820d07706903522c75d17b67ba15879a…](https://github.com/msgspec/msgspec/blob/104820d07706903522c75d17b67ba15879afdec8/docs/benchmarks.rst)

> {"label": "json", "encode": 0.0012280583099982323, "decode": 0.0009195450700008223},         {"label": "orjson", "encode": 0.00017935967999983403, "decode": 0.0004634268540012272},         {"label": "ujson", "encode": 0.0006279176680000091, "decode": 0.0008554406740004197},
>
> — [github.com/msgspec/msgspec/blob/104820d07706903522c75d17b67ba15879a…](https://github.com/msgspec/msgspec/blob/104820d07706903522c75d17b67ba15879afdec8/docs/benchmarks.rst)

> | **json**            | 295.0        | 4.4x | 868.6     | 4.9x |
>
> — [github.com/msgspec/msgspec/blob/104820d07706903522c75d17b67ba15879a…](https://github.com/msgspec/msgspec/blob/104820d07706903522c75d17b67ba15879afdec8/docs/benchmarks.rst)

> | **ujson**           | 349.1        | 5.2x | 1087.0    | 6.1x |
>
> — [github.com/msgspec/msgspec/blob/104820d07706903522c75d17b67ba15879a…](https://github.com/msgspec/msgspec/blob/104820d07706903522c75d17b67ba15879afdec8/docs/benchmarks.rst)

> | **orjson**          | 406.3        | 6.0x | 691.7     | 3.9x |
>
> — [github.com/msgspec/msgspec/blob/104820d07706903522c75d17b67ba15879a…](https://github.com/msgspec/msgspec/blob/104820d07706903522c75d17b67ba15879afdec8/docs/benchmarks.rst)

> Here we benchmark loading a `large JSON file <https://conda.anaconda.org/conda-forge/noarch/repodata.json>`__ (~77 MiB)
>
> — [github.com/msgspec/msgspec/blob/104820d07706903522c75d17b67ba15879a…](https://github.com/msgspec/msgspec/blob/104820d07706903522c75d17b67ba15879afdec8/docs/benchmarks.rst)

</details>
