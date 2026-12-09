# uuid-utils (UUID generation and parsing, Python package)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust core (PyO3, uuid crate) with a Python API` · `BSD-3-Clause` · 🟢 active

> A Rust-backed replacement for Python's uuid module; 15-19x faster UUID4/UUID7 generation and 3.8-5.5x faster parsing than CPython 3.14's stdlib in its own benchmark.

| | |
|---|---|
| **Beats** | CPython 3.14's uuid module (uuid4, uuid7, UUID(hex=...), UUID(bytes=...)) |
| **Claimed result** | Median per call against stdlib on CPython 3.14.4: uuid4 61.642ns vs 1189.167ns (19.2), uuid7 84.654ns vs 1336.479ns (15.7), UUID from hex 84.639ns vs 463.514ns (5.47), UUID from bytes 105.417ns vs 400.830ns (3.80). The compat module (returns stdlib uuid.UUID objects): uuid4 251.257ns (4.07 times the uuid_utils time), uuid7 279.572ns (3.30) |
| **Workload** | Single calls in a loop: generate a v4 and a v7 UUID, and build a UUID from a hex string and from 16 bytes; 10 rounds of 100,000 calls each. |
| **Metric** | latency |
| **Hardware** | Apple M3 Pro |
| **OS** | macOS 26.3.1 |
| **Toolchain** | CPython 3.14.4 |
| **Measured** | 2026-05-13 |
| **Last commit** | 2026-12-03 |
| **Platforms** | CPython wheels for Linux, macOS and Windows; also on conda-forge |
| **Install** | pip install uuid-utils |
| **Links** | [repository](https://github.com/aminalaee/uuid-utils) · [documentation](https://pypi.org/project/uuid-utils/) · [benchmark](https://github.com/aminalaee/uuid-utils/blob/d4e9c31487d2af13036f0c21c3ff9cf7a33ef8f1/README.md) |

## Verdict

The README's table shows uuid_utils.uuid4 at 61.6 ns against the standard library's 1,189 ns (19.2x) and uuid7 at 84.7 ns against 1,336 ns (15.7x), with parsing from hex and bytes 5.47x and 3.80x faster. Its stdlib-compatible mode, which returns real uuid.UUID objects, is still about 4.7x faster for uuid4. The comparison is against the current interpreter (3.14.4, which added uuid7), so the 'fast, drop-in replacement' claim holds for generation and parsing.

**Why tier A:** First-party, but the benchmark scripts are in the repository and the report states the Python version, OS, CPU, rounds and date.

## Use it when

- You generate UUIDs in hot paths (primary keys, request or trace ids) from Python
- You want uuid7 on Python versions before 3.14, or faster uuid7 on 3.14

## Skip it when

- A framework type-checks for uuid.UUID (Django model fields, for example) and you cannot use uuid_utils.compat, whose uuid4 is 4.07x slower than the native uuid_utils one
- UUID creation is a negligible share of your request time

## How it is fast

Generation, formatting and parsing are done by the Rust uuid crate in one native call, while the stdlib builds each UUID in Python code (os.urandom, integer arithmetic, an int-backed UUID object and its validation). The default API returns its own UUID type to avoid constructing a stdlib object; the compat module pays that cost and is slower.

## What it costs

- A compiled dependency in place of a stdlib module
- A distinct UUID type unless you use the compat module

## Problems with the evidence

- First-party benchmark on one Apple M3 Pro machine
- The default API returns uuid_utils.UUID, not uuid.UUID; the drop-in compat mode keeps only about 4.7x of the uuid4 gain (derived from page data)

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-08</summary>

> Fast, drop-in replacement for Python's uuid module, powered by Rust.
>
> — [github.com/aminalaee/uuid-utils/blob/d4e9c31487d2af13036f0c21c3ff9c…](https://github.com/aminalaee/uuid-utils/blob/d4e9c31487d2af13036f0c21c3ff9cf7a33ef8f1/README.md)

> stdlib_uuid4 1178.260ns 1189.167ns 1260.025ns 19.2
>
> — [github.com/aminalaee/uuid-utils/blob/d4e9c31487d2af13036f0c21c3ff9c…](https://github.com/aminalaee/uuid-utils/blob/d4e9c31487d2af13036f0c21c3ff9cf7a33ef8f1/README.md)

> compat_uuid4 248.325ns 251.257ns 271.325ns 4.07
>
> — [github.com/aminalaee/uuid-utils/blob/d4e9c31487d2af13036f0c21c3ff9c…](https://github.com/aminalaee/uuid-utils/blob/d4e9c31487d2af13036f0c21c3ff9cf7a33ef8f1/README.md)

> uuid_utils_uuid4 60.212ns 61.642ns 62.068ns 1.00
>
> — [github.com/aminalaee/uuid-utils/blob/d4e9c31487d2af13036f0c21c3ff9c…](https://github.com/aminalaee/uuid-utils/blob/d4e9c31487d2af13036f0c21c3ff9cf7a33ef8f1/README.md)

> stdlib_uuid7 1327.365ns 1336.479ns 1615.529ns 15.7
>
> — [github.com/aminalaee/uuid-utils/blob/d4e9c31487d2af13036f0c21c3ff9c…](https://github.com/aminalaee/uuid-utils/blob/d4e9c31487d2af13036f0c21c3ff9cf7a33ef8f1/README.md)

> compat_uuid7 277.427ns 279.572ns 286.819ns 3.30
>
> — [github.com/aminalaee/uuid-utils/blob/d4e9c31487d2af13036f0c21c3ff9c…](https://github.com/aminalaee/uuid-utils/blob/d4e9c31487d2af13036f0c21c3ff9cf7a33ef8f1/README.md)

> uuid_utils_uuid7 83.582ns 84.654ns 93.588ns 1.00
>
> — [github.com/aminalaee/uuid-utils/blob/d4e9c31487d2af13036f0c21c3ff9c…](https://github.com/aminalaee/uuid-utils/blob/d4e9c31487d2af13036f0c21c3ff9cf7a33ef8f1/README.md)

> stdlib_from_hex 443.457ns 463.514ns 472.753ns 5.47
>
> — [github.com/aminalaee/uuid-utils/blob/d4e9c31487d2af13036f0c21c3ff9c…](https://github.com/aminalaee/uuid-utils/blob/d4e9c31487d2af13036f0c21c3ff9cf7a33ef8f1/README.md)

> uuid_utils_from_hex 84.256ns 84.639ns 85.301ns 1.00
>
> — [github.com/aminalaee/uuid-utils/blob/d4e9c31487d2af13036f0c21c3ff9c…](https://github.com/aminalaee/uuid-utils/blob/d4e9c31487d2af13036f0c21c3ff9cf7a33ef8f1/README.md)

> stdlib_from_bytes 398.878ns 400.830ns 403.030ns 3.80
>
> — [github.com/aminalaee/uuid-utils/blob/d4e9c31487d2af13036f0c21c3ff9c…](https://github.com/aminalaee/uuid-utils/blob/d4e9c31487d2af13036f0c21c3ff9cf7a33ef8f1/README.md)

> 103.698ns 105.417ns 106.426ns 1.00
>
> — [github.com/aminalaee/uuid-utils/blob/d4e9c31487d2af13036f0c21c3ff9c…](https://github.com/aminalaee/uuid-utils/blob/d4e9c31487d2af13036f0c21c3ff9cf7a33ef8f1/README.md)

> │ Python 3.14.4 │ │ Platform macOS-26.3.1 │ │ CPU Apple M3 Pro │ │ Rounds 10 × 100,000 calls │ │ Date 2026-05-13 21:24:22
>
> — [github.com/aminalaee/uuid-utils/blob/d4e9c31487d2af13036f0c21c3ff9c…](https://github.com/aminalaee/uuid-utils/blob/d4e9c31487d2af13036f0c21c3ff9cf7a33ef8f1/README.md)

> def stdlib_uuid4() -> None:     uuid.uuid4()
>
> — [github.com/aminalaee/uuid-utils/blob/d4e9c31487d2af13036f0c21c3ff9c…](https://github.com/aminalaee/uuid-utils/blob/d4e9c31487d2af13036f0c21c3ff9cf7a33ef8f1/benchmarks/bench_generator.py)

</details>
