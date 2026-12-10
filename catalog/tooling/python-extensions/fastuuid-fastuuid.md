# fastuuid (UUID generation and parsing, Python package)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust core (PyO3, uuid crate) with a Python API` · `BSD-3-Clause` · 🟡 stale

> Rust bindings mirroring Python's uuid.UUID; about 15x faster uuid4 than CPython 3.7's stdlib, but parsing is barely faster and int construction slower.

| | |
|---|---|
| **Beats** | CPython 3.7.2's uuid module |
| **Claimed result** | Mean per call, fastuuid vs stdlib on CPython 3.7.2: uuid4 0.168 µs vs 2.57 µs (about 15x), uuid3 0.597 µs vs 3.93 µs (6.6x), uuid5 0.589 µs vs 4.40 µs (7.5x), uuid4 across threads 4.0 ms vs 40.0 ms (10x), parse hex 1.11 µs vs 1.44 µs (1.3x), parse bytes 0.98 µs vs 1.01 µs (1.0x), parse int 1.01 µs vs 0.61 µs (0.6x, slower) (derived from page data) |
| **Workload** | pytest-benchmark per-call timings of UUID generation (v3, v4, v5, v4 from several threads) and construction of a UUID from bytes, little-endian bytes, fields, hex and int. |
| **Metric** | latency |
| **Hardware** | Intel Core i7-7700HQ @ 2.80GHz |
| **OS** | Linux 4.15.0-50-generic |
| **Toolchain** | CPython 3.7.2 (GCC 5.5.0) |
| **Measured** | 2019 |
| **Last commit** | 2025-10-19 |
| **Platforms** | CPython 3.8-3.14 wheels |
| **Install** | pip install fastuuid |
| **Links** | [repository](https://github.com/fastuuid/fastuuid) · [documentation](https://pypi.org/project/fastuuid/) · [benchmark](https://github.com/fastuuid/fastuuid/blob/d33252258c7e9d2ece27fa18f5beca5ad71d9d55/README.rst) |

## Verdict

The README says fastuuid is 'much faster than Python's pure-python implementation'. Its only published table (CPython 3.7.2, i7-7700HQ) bears that out for generation: uuid4 is about 15x faster, uuid3 and uuid5 about 6.6x and 7.5x, and multithreaded uuid4 about 10x. Parsing is not much faster: bytes, little-endian bytes, fields and hex are 1.0x-1.5x, and building a UUID from an int is slower than the stdlib (1.01 µs against 0.61 µs mean). The numbers are from Python 3.7, which reached end of life in 2023.

**Why tier C:** First-party pytest-benchmark output with the CPU and Python build stated, and the benchmark tests are in the repository, but the published table is from 2019-era CPython 3.7.2 and has not been refreshed.

## Use it when

- You generate many v4 UUIDs, especially in bulk or from several threads (uuid4_bulk releases the GIL)

## Skip it when

- You mostly parse UUIDs from strings, bytes or ints, where the published table shows 1.0x-1.5x or a slowdown
- You are on a current CPython; the only numbers are against 3.7.2

## How it is fast

Random and name-based UUIDs are produced by the Rust uuid crate in one native call, and uuid4_bulk releases the GIL while generating many at once; the stdlib's uuid4 goes through os.urandom and Python-level integer and object construction.

## What it costs

- Stricter hex parsing than the stdlib, which can reject input uuid.UUID accepts
- A compiled dependency

## Problems with the evidence

- Benchmarked on CPython 3.7.2 (end of life since 2023); the stdlib uuid module has been optimized since, and the only current figures found are third-party uuid7 timings
- Speedups are computed from the table's means; the README states none
- The last commit is more than a year old
- Independently, the authors of the competing uuid7-rs package timed 500,000 uuid7() calls on CPython 3.14.10 in December 2026 on cloud-hosted runners: fastuuid 0.14.0 took 0.0667 s against 0.7204 s for the stdlib on Linux (AMD EPYC 9V74) and 0.0792 s against 0.8928 s on Windows (EPYC 7763), about 10.8x and 11.3x, but 0.5203 s against 1.1859 s on a virtual Apple M1, only 2.3x (ratios derived from page data); this covers uuid7 generation, which the project's own table does not.

## Evidence

<details>
<summary>29 quotes from the sources, checked 2026-12-10</summary>

> It is much faster than Python's pure-python implementation and it is stricter when parsing hexadecimal representation of UUIDs.
>
> — [github.com/fastuuid/fastuuid/blob/d33252258c7e9d2ece27fa18f5beca5ad…](https://github.com/fastuuid/fastuuid/blob/d33252258c7e9d2ece27fa18f5beca5ad71d9d55/README.rst)

> x86_64       x86_64     GCC 5.5.0          CPython                  3.7.2                            3.7.2             default               4.15.0-50-generic  Linux     Intel(R) Core(TM) i7-7700HQ CPU @ 2.80GHz
>
> — [github.com/fastuuid/fastuuid/blob/d33252258c7e9d2ece27fa18f5beca5ad…](https://github.com/fastuuid/fastuuid/blob/d33252258c7e9d2ece27fa18f5beca5ad71d9d55/README.rst)

> tests/test_benchmarks.py::test_fast_uuidv4               1.47343598655425e-07    2.069187758024782e-06   1.6777362874701377e-07
>
> — [github.com/fastuuid/fastuuid/blob/d33252258c7e9d2ece27fa18f5beca5ad…](https://github.com/fastuuid/fastuuid/blob/d33252258c7e9d2ece27fa18f5beca5ad71d9d55/README.rst)

> tests/test_benchmarks.py::test_uuidv4                    2.275977749377489e-06   5.939402035437524e-05   2.5699563458422217e-06
>
> — [github.com/fastuuid/fastuuid/blob/d33252258c7e9d2ece27fa18f5beca5ad…](https://github.com/fastuuid/fastuuid/blob/d33252258c7e9d2ece27fa18f5beca5ad71d9d55/README.rst)

> tests/test_benchmarks.py::test_fast_uuidv3               5.410998710431158e-07   3.5570512409321965e-06  5.971385425220447e-07
>
> — [github.com/fastuuid/fastuuid/blob/d33252258c7e9d2ece27fa18f5beca5ad…](https://github.com/fastuuid/fastuuid/blob/d33252258c7e9d2ece27fa18f5beca5ad71d9d55/README.rst)

> tests/test_benchmarks.py::test_uuidv3                    3.6269775591790676e-06  4.193797940388322e-05   3.933511159797234e-06
>
> — [github.com/fastuuid/fastuuid/blob/d33252258c7e9d2ece27fa18f5beca5ad…](https://github.com/fastuuid/fastuuid/blob/d33252258c7e9d2ece27fa18f5beca5ad71d9d55/README.rst)

> tests/test_benchmarks.py::test_fast_uuidv5               5.316498572938144e-07   4.090600123163313e-06   5.890041556925782e-07
>
> — [github.com/fastuuid/fastuuid/blob/d33252258c7e9d2ece27fa18f5beca5ad…](https://github.com/fastuuid/fastuuid/blob/d33252258c7e9d2ece27fa18f5beca5ad71d9d55/README.rst)

> tests/test_benchmarks.py::test_uuidv5                    3.7190038710832596e-06  5.8079982409253716e-05  4.403547300216035e-06
>
> — [github.com/fastuuid/fastuuid/blob/d33252258c7e9d2ece27fa18f5beca5ad…](https://github.com/fastuuid/fastuuid/blob/d33252258c7e9d2ece27fa18f5beca5ad71d9d55/README.rst)

> tests/test_benchmarks.py::test_fast_uuidv4_threads       0.0030693279986735433   0.008087011985480785    0.004009611603774935
>
> — [github.com/fastuuid/fastuuid/blob/d33252258c7e9d2ece27fa18f5beca5ad…](https://github.com/fastuuid/fastuuid/blob/d33252258c7e9d2ece27fa18f5beca5ad71d9d55/README.rst)

> tests/test_benchmarks.py::test_uuidv4_threads            0.030999513022834435    0.06895541000994854     0.040025271589084616
>
> — [github.com/fastuuid/fastuuid/blob/d33252258c7e9d2ece27fa18f5beca5ad…](https://github.com/fastuuid/fastuuid/blob/d33252258c7e9d2ece27fa18f5beca5ad71d9d55/README.rst)

> tests/test_benchmarks.py::test_parse_hex_fastuuid        9.870273061096668e-07   2.906599547713995e-05   1.11212962918218e-06
>
> — [github.com/fastuuid/fastuuid/blob/d33252258c7e9d2ece27fa18f5beca5ad…](https://github.com/fastuuid/fastuuid/blob/d33252258c7e9d2ece27fa18f5beca5ad71d9d55/README.rst)

> tests/test_benchmarks.py::test_parse_hex_uuid            1.3360113371163607e-06  2.6262016035616398e-05  1.4448148991822913e-06
>
> — [github.com/fastuuid/fastuuid/blob/d33252258c7e9d2ece27fa18f5beca5ad…](https://github.com/fastuuid/fastuuid/blob/d33252258c7e9d2ece27fa18f5beca5ad71d9d55/README.rst)

> tests/test_benchmarks.py::test_parse_bytes_fastuuid      8.770148269832134e-07   3.0054012313485146e-05  9.848993185755912e-07
>
> — [github.com/fastuuid/fastuuid/blob/d33252258c7e9d2ece27fa18f5beca5ad…](https://github.com/fastuuid/fastuuid/blob/d33252258c7e9d2ece27fa18f5beca5ad71d9d55/README.rst)

> tests/test_benchmarks.py::test_parse_bytes_uuid          9.00006853044033e-07    2.4181994376704097e-05  1.0102117337399724e-06
>
> — [github.com/fastuuid/fastuuid/blob/d33252258c7e9d2ece27fa18f5beca5ad…](https://github.com/fastuuid/fastuuid/blob/d33252258c7e9d2ece27fa18f5beca5ad71d9d55/README.rst)

> tests/test_benchmarks.py::test_parse_int_uuid            5.448004230856896e-07   4.164349229540676e-06   6.099919819231937e-07
>
> — [github.com/fastuuid/fastuuid/blob/d33252258c7e9d2ece27fa18f5beca5ad…](https://github.com/fastuuid/fastuuid/blob/d33252258c7e9d2ece27fa18f5beca5ad71d9d55/README.rst)

> tests/test_benchmarks.py::test_parse_int_fastuuid        8.950009942054749e-07   4.946498665958643e-05   1.0105578493921953e-06
>
> — [github.com/fastuuid/fastuuid/blob/d33252258c7e9d2ece27fa18f5beca5ad…](https://github.com/fastuuid/fastuuid/blob/d33252258c7e9d2ece27fa18f5beca5ad71d9d55/README.rst)

> def test_uuidv4(benchmark):
>
> — [github.com/fastuuid/fastuuid/blob/d33252258c7e9d2ece27fa18f5beca5ad…](https://github.com/fastuuid/fastuuid/blob/d33252258c7e9d2ece27fa18f5beca5ad71d9d55/tests/test_benchmarks.py)

> N = 500_000
>
> — [github.com/lava-sh/uuid7-rs/blob/cdc02ea9f72d7e80eb89d957734830279c…](https://github.com/lava-sh/uuid7-rs/blob/cdc02ea9f72d7e80eb89d957734830279cc51b09/benchmark/run.py)

> "fastuuid": (fastuuid.uuid7, "fastuuid"),
>
> — [github.com/lava-sh/uuid7-rs/blob/cdc02ea9f72d7e80eb89d957734830279c…](https://github.com/lava-sh/uuid7-rs/blob/cdc02ea9f72d7e80eb89d957734830279cc51b09/benchmark/run.py)

> "uuid": (uuid.uuid7, "uuid"),
>
> — [github.com/lava-sh/uuid7-rs/blob/cdc02ea9f72d7e80eb89d957734830279c…](https://github.com/lava-sh/uuid7-rs/blob/cdc02ea9f72d7e80eb89d957734830279cc51b09/benchmark/run.py)

> Python: 3.14.10 (Linux 7.0.0-1020-azure) | CPU: AMD EPYC 9V74 80-Core Processor
>
> — [github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee…](https://github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee556ac72d/uuid7-rs/ubuntu-uuid7.svg)

> Implementation: fastuuid 0.14.0; Execution Time (seconds, lower=better): 0.066680592; implementation: fastuuid; label: 0.0667s (x2.45)
>
> — [github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee…](https://github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee556ac72d/uuid7-rs/ubuntu-uuid7.svg)

> Implementation: uuid stdlib; Execution Time (seconds, lower=better): 0.720358222; implementation: uuid; label: 0.7204s (x26.46)
>
> — [github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee…](https://github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee556ac72d/uuid7-rs/ubuntu-uuid7.svg)

> Python: 3.14.10 (Windows 2025Server) | CPU: AMD EPYC 7763 64-Core Processor
>
> — [github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee…](https://github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee556ac72d/uuid7-rs/windows-uuid7.svg)

> Implementation: fastuuid 0.14.0; Execution Time (seconds, lower=better): 0.0792117999999; implementation: fastuuid; label: 0.0792s (x3.92)
>
> — [github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee…](https://github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee556ac72d/uuid7-rs/windows-uuid7.svg)

> Implementation: uuid stdlib; Execution Time (seconds, lower=better): 0.8928428; implementation: uuid; label: 0.8928s (x44.18)
>
> — [github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee…](https://github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee556ac72d/uuid7-rs/windows-uuid7.svg)

> Python: 3.14.10 (Darwin 25.6.0) | CPU: Apple M1 (Virtual)
>
> — [github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee…](https://github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee556ac72d/uuid7-rs/macos-uuid7.svg)

> Implementation: fastuuid 0.14.0; Execution Time (seconds, lower=better): 0.52029575; implementation: fastuuid; label: 0.5203s (x14.68)
>
> — [github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee…](https://github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee556ac72d/uuid7-rs/macos-uuid7.svg)

> Implementation: uuid stdlib; Execution Time (seconds, lower=better): 1.185890041; implementation: uuid; label: 1.1859s (x33.47)
>
> — [github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee…](https://github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee556ac72d/uuid7-rs/macos-uuid7.svg)

</details>
