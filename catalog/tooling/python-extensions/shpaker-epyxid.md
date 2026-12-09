# ePyXID (XID generator, Python package)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust core (PyO3, xid crate) with a Python API` · `MIT` · 🟢 active

> Python bindings to the Rust xid crate; generates sortable 12-byte IDs 11x faster than uuid.uuid4 and 9x faster than python-ulid in an ID-library benchmark.

| | |
|---|---|
| **Beats** | uuid.uuid4 from the standard library; also python-ulid 2.2.0, svix-ksuid, timeflake (pure Python), cyksuid (Cython) and snowflake-id |
| **Claimed result** | Mean ns per call, generate: epyxid 204.0224, snowflake 395.8639, cyksuid 1,215.6683, python-ulid 1,815.1159, uuid4 2,300.7282 (11.28), cuid2 54,413.7716. Parse: epyxid 206.5733, cyksuid 393.3274, uuid4 990.0393 (4.79) |
| **Workload** | Generate one ID with each library's raw interface, and build an ID object from its primitive representation; pytest-benchmark means. |
| **Metric** | latency |
| **Hardware** | MacBook Pro, Apple M1 |
| **OS** | macOS (Darwin 24.3.0) |
| **Toolchain** | Python 3.12.2; epyxid 0.3.3, python-ulid 2.2.0 |
| **Measured** | 2025-03 |
| **Last commit** | 2026-11-26 |
| **Platforms** | CPython 3.10+ wheels for Linux, macOS and Windows |
| **Install** | pip install epyxid |
| **Links** | [repository](https://github.com/shpaker/epyxid) · [documentation](https://pypi.org/project/epyxid/) · [benchmark](https://github.com/shpaker/python-id-benchmarks/blob/fcec6c01b83974adfc54de0192a2335da3a8bf0d/README.md) |

## Verdict

In a pytest-benchmark comparison of Python ID libraries, generating an ePyXID takes 204 ns against 2,301 ns for uuid.uuid4 (11.3x) and 1,815 ns for python-ulid (8.9x), and parsing 207 ns against 990 ns for uuid.UUID (4.8x). It was also ahead of the Cython cyksuid (6x). Note that an XID is 12 bytes built from a timestamp, machine and process ids and a counter, so it does less random-number work than a UUID4.

**Why tier A:** The harness was written by a third party (knifecake/python-id-benchmarks), but the ePyXID rows were added by ePyXID's author in a fork; code, Python version, OS and CPU are stated.

## Use it when

- You need compact, time-sortable unique IDs generated at high rates in Python
- You want shorter string IDs (20 characters) than UUIDs

## Skip it when

- IDs must be unguessable: XIDs embed a counter and host/process ids
- You need UUID compatibility; uuid-utils gives fast UUIDs instead

## How it is fast

An XID is a timestamp, a cached machine id and process id, and an atomic counter packed into 12 bytes by Rust code in one call; uuid4 reads 16 bytes from os.urandom and builds a UUID object through Python-level integer handling, and python-ulid assembles its value in Python.

## What it costs

- Not a UUID: tools expecting 16-byte or RFC 4122 identifiers need conversion
- A compiled dependency

## Problems with the evidence

- Results are from epyxid 0.3.3 (March 2025, per the fork's history); the current release is 0.4.0
- The ePyXID rows were added by its author to a third-party harness

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> - **Fast**: Implemented in Rust for maximum performance using PyO3. See [performance benchmarks](https://github.com/shpaker/python-id-benchmarks) comparing ePyXID with other Python ID generation libraries.
>
> — [github.com/shpaker/epyxid/blob/6055ecea7d22f84609c44313ebba1ae8a66c…](https://github.com/shpaker/epyxid/blob/6055ecea7d22f84609c44313ebba1ae8a66ccf1c/README.md)

> - [epyxid](https://pypi.org/project/epyxid/) 0.3.3
>
> — [github.com/shpaker/python-id-benchmarks/blob/fcec6c01b83974adfc54de…](https://github.com/shpaker/python-id-benchmarks/blob/fcec6c01b83974adfc54de0192a2335da3a8bf0d/README.md)

> generate[epyxid] 204.0224 (1.0) 36.7382 (1.0)
>
> — [github.com/shpaker/python-id-benchmarks/blob/fcec6c01b83974adfc54de…](https://github.com/shpaker/python-id-benchmarks/blob/fcec6c01b83974adfc54de0192a2335da3a8bf0d/README.md)

> generate[snowflake] 395.8639 (1.94) 39.1105 (1.06)
>
> — [github.com/shpaker/python-id-benchmarks/blob/fcec6c01b83974adfc54de…](https://github.com/shpaker/python-id-benchmarks/blob/fcec6c01b83974adfc54de0192a2335da3a8bf0d/README.md)

> generate[cyksuid] 1,215.6683 (5.96) 301.1302 (8.20)
>
> — [github.com/shpaker/python-id-benchmarks/blob/fcec6c01b83974adfc54de…](https://github.com/shpaker/python-id-benchmarks/blob/fcec6c01b83974adfc54de0192a2335da3a8bf0d/README.md)

> generate[python-ulid] 1,815.1159 (8.90) 664.9570 (18.10)
>
> — [github.com/shpaker/python-id-benchmarks/blob/fcec6c01b83974adfc54de…](https://github.com/shpaker/python-id-benchmarks/blob/fcec6c01b83974adfc54de0192a2335da3a8bf0d/README.md)

> generate[uuid4] 2,300.7282 (11.28) 778.5865 (21.19)
>
> — [github.com/shpaker/python-id-benchmarks/blob/fcec6c01b83974adfc54de…](https://github.com/shpaker/python-id-benchmarks/blob/fcec6c01b83974adfc54de0192a2335da3a8bf0d/README.md)

> generate[cuid2] 54,413.7716 (266.70) 20,030.3508 (545.22)
>
> — [github.com/shpaker/python-id-benchmarks/blob/fcec6c01b83974adfc54de…](https://github.com/shpaker/python-id-benchmarks/blob/fcec6c01b83974adfc54de0192a2335da3a8bf0d/README.md)

> parse[epyxid] 206.5733 (1.0) 102.7942 (1.0)
>
> — [github.com/shpaker/python-id-benchmarks/blob/fcec6c01b83974adfc54de…](https://github.com/shpaker/python-id-benchmarks/blob/fcec6c01b83974adfc54de0192a2335da3a8bf0d/README.md)

> parse[cyksuid] 393.3274 (1.90) 151.0228 (1.47)
>
> — [github.com/shpaker/python-id-benchmarks/blob/fcec6c01b83974adfc54de…](https://github.com/shpaker/python-id-benchmarks/blob/fcec6c01b83974adfc54de0192a2335da3a8bf0d/README.md)

> parse[uuid4] 990.0393 (4.79) 304.1820 (2.96)
>
> — [github.com/shpaker/python-id-benchmarks/blob/fcec6c01b83974adfc54de…](https://github.com/shpaker/python-id-benchmarks/blob/fcec6c01b83974adfc54de0192a2335da3a8bf0d/README.md)

> Measurements were performed with Python 3.12.2 running on macOS 24.3.0. Hardware was a MacBook Pro with an Apple Silicon M1 chip.
>
> — [github.com/shpaker/python-id-benchmarks/blob/fcec6c01b83974adfc54de…](https://github.com/shpaker/python-id-benchmarks/blob/fcec6c01b83974adfc54de0192a2335da3a8bf0d/README.md)

</details>
