# pycanonic (JSON-spec response mapper compiled to Rust, for Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (PyO3, abi3)` · `MIT` · 🟢 active

> Compiles declarative JSON mapping specs into Rust plans; from raw bytes it is about 3x faster than orjson plus hand-written glue and 17-184x faster than interpreted mappers.

| | |
|---|---|
| **Beats** | orjson.loads plus hand-written Python glue (calling the same Rust transforms), and interpreted mapping libraries (glom, jq.py, jmespath, jsonata-python, json-e, jsonnet, pydantic) |
| **Claimed result** | 5.9 KB body, 18 fields: map(bytes) 8.94 µs vs orjson.loads + hand-written 28.60 µs (0.31x) and TypeScript canonic 23.07 µs; parsed dict 6.46 µs vs 7.31 µs (0.88x). 501-field payload: 61.53 µs vs jsonata-python 7848.93 µs (127.6x), glom 6439.02 µs (104.6x), jmespath 484.24 µs (7.9x), pydantic 175.85 µs (2.9x); msgspec + hand-written 43.53 µs (0.7x, faster) |
| **Workload** | Mapping provider JSON responses (5.9 KB, 18 fields; 501-field nested payload) to a canonical schema, from bytes or a parsed dict |
| **Metric** | median per-op time over 21 interleaved 4 ms batches, median of three sessions |
| **Hardware** | Hetzner AMD EPYC-Genoa, 4 vCPUs, 7.6 GB |
| **OS** | Ubuntu 24.04.5 (Linux 6.8.0) |
| **Toolchain** | Python 3.14.7, Node 26.10.0, release build, pycanonic 1f9d115 |
| **Measured** | 2026-10-24 |
| **Last commit** | 2026-11-05 |
| **Platforms** | abi3 wheels for manylinux x86_64/aarch64, musllinux x86_64, macOS universal2, Windows x86_64 |
| **Install** | pip install pycanonic |
| **Links** | [repository](https://github.com/richapiai/pycanonic) · [documentation](https://pypi.org/project/pycanonic/) · [benchmark](https://github.com/richapiai/pycanonic/blob/7fc4d2c1d557adb71c0b51725a59947bff614215/bench/README.md) |

## Verdict

The tables hold up and the README states its own exceptions. The 3.2x over glue code is mostly the parse: on bytes, orjson.loads alone takes 20.73 µs of the 28.60 µs reference, while on an already-parsed dict pycanonic is only 0.88x the hand-written time, and msgspec Structs plus hand-written glue beat it (43.53 µs vs 61.53 µs). Against interpreted mapping libraries it is 17-184x faster (jsonnet far more, as it reparses its program every call), but only 7-8x against jmespath and jsonbender and 2.9x against pydantic. The intro's '17 to 142 times faster than six of the eight' predates the current 10-library table.

**Why tier A:** First-party, with a public harness that checks identical output before timing, interleaved 21-round medians, three runs on a named server with load average, library versions and commits, and the full output committed.

## Use it when

- You receive raw JSON bytes from many providers and map them to one schema
- You use glom, jq.py, jsonata-python or json-e for per-request mapping

## Skip it when

- Your data is already a Python dict: hand-written glue is nearly as fast (0.88x)
- msgspec Structs with hand-written glue fit your case: they were faster (0.7x) on the 501-field payload

## How it is fast

Specs compile once to a plan; map/map_json parse the body and pull only the spec's fields in Rust (with the GIL released for JSON out), so most of the win is skipping a full orjson parse into Python objects.

## What it costs

- Mapping logic is limited to the spec language and its built-in transforms
- Calls that return a view object cost ~100 ns of Python overhead before Rust runs

## Problems with the evidence

- The intro's '17 to 142 times faster than six of the eight' libraries does not match the current 10-library table
- Some rows come from a second environment against its own pycanonic run

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-09</summary>

> | map, bytes in | 8.94 µs | `orjson.loads` + hand-written, 28.60 µs | 0.31x |
>
> — [github.com/richapiai/pycanonic/blob/7fc4d2c1d557adb71c0b51725a59947…](https://github.com/richapiai/pycanonic/blob/7fc4d2c1d557adb71c0b51725a59947bff614215/README.md)

> | map, parsed in | 6.46 µs | hand-written, 7.31 µs | 0.88x |
>
> — [github.com/richapiai/pycanonic/blob/7fc4d2c1d557adb71c0b51725a59947…](https://github.com/richapiai/pycanonic/blob/7fc4d2c1d557adb71c0b51725a59947bff614215/README.md)

> The TypeScript canonic needs 23.07 µs for `JSON.parse` plus `map` on the same server, and `orjson.loads` of the same body alone takes 20.73 µs.
>
> — [github.com/richapiai/pycanonic/blob/7fc4d2c1d557adb71c0b51725a59947…](https://github.com/richapiai/pycanonic/blob/7fc4d2c1d557adb71c0b51725a59947bff614215/README.md)

> | pycanonic `map` | 61.53 µs | 1.0x | 55.23 µs | 1.0x |
>
> — [github.com/richapiai/pycanonic/blob/7fc4d2c1d557adb71c0b51725a59947…](https://github.com/richapiai/pycanonic/blob/7fc4d2c1d557adb71c0b51725a59947bff614215/README.md)

> | jsonata-python 0.7.1 | 7848.93 µs | 127.6x | 7751.55 µs | 140.4x | | glom 25.12.0 | 6439.02 µs | 104.6x | 6330.87 µs | 114.6x |
>
> — [github.com/richapiai/pycanonic/blob/7fc4d2c1d557adb71c0b51725a59947…](https://github.com/richapiai/pycanonic/blob/7fc4d2c1d557adb71c0b51725a59947bff614215/README.md)

> | jmespath 1.1.0, without transforms | 484.24 µs | 7.9x | 451.42 µs | 8.2x |
>
> — [github.com/richapiai/pycanonic/blob/7fc4d2c1d557adb71c0b51725a59947…](https://github.com/richapiai/pycanonic/blob/7fc4d2c1d557adb71c0b51725a59947bff614215/README.md)

> | pydantic 2.14.1 | 175.85 µs | 2.9x | 129.23 µs | 2.3x |
>
> — [github.com/richapiai/pycanonic/blob/7fc4d2c1d557adb71c0b51725a59947…](https://github.com/richapiai/pycanonic/blob/7fc4d2c1d557adb71c0b51725a59947bff614215/README.md)

> | msgspec 0.22.0 Structs + hand-written py, reference | 43.53 µs | 0.7x | 37.90 µs | 0.7x |
>
> — [github.com/richapiai/pycanonic/blob/7fc4d2c1d557adb71c0b51725a59947…](https://github.com/richapiai/pycanonic/blob/7fc4d2c1d557adb71c0b51725a59947bff614215/README.md)

> | json-e 4.8.4 | 11300.08 µs | 183.7x | 11171.51 µs | 202.3x |
>
> — [github.com/richapiai/pycanonic/blob/7fc4d2c1d557adb71c0b51725a59947…](https://github.com/richapiai/pycanonic/blob/7fc4d2c1d557adb71c0b51725a59947bff614215/README.md)

> It is 17 to 142 times faster than six of the eight interpreted mapping libraries we measured.
>
> — [github.com/richapiai/pycanonic/blob/7fc4d2c1d557adb71c0b51725a59947…](https://github.com/richapiai/pycanonic/blob/7fc4d2c1d557adb71c0b51725a59947bff614215/README.md)

> On the Hetzner box (AMD EPYC-Genoa, 4 vCPUs, Ubuntu 24.04.5, Python 3.14.7, Node 26.10.0, release build), three runs of `--vs-ts` on 2026-10-24.
>
> — [github.com/richapiai/pycanonic/blob/7fc4d2c1d557adb71c0b51725a59947…](https://github.com/richapiai/pycanonic/blob/7fc4d2c1d557adb71c0b51725a59947bff614215/bench/README.md)

> AMD EPYC-Genoa, 4 vCPUs, 7.6 GB, Ubuntu 24.04.5 (`Linux 6.8.0-139-generic x86_64`), Python 3.14.7, Node 26.10.0, pycanonic 1f9d115, canonic 936d6fd, 2026-10-24.
>
> — [github.com/richapiai/pycanonic/blob/7fc4d2c1d557adb71c0b51725a59947…](https://github.com/richapiai/pycanonic/blob/7fc4d2c1d557adb71c0b51725a59947bff614215/bench/README.md)

> On the 5.9 KB benchmark body with 18 spec fields, `artifact.map(bytes)` takes 8.94 µs
>
> — [github.com/richapiai/pycanonic/blob/7fc4d2c1d557adb71c0b51725a59947…](https://github.com/richapiai/pycanonic/blob/7fc4d2c1d557adb71c0b51725a59947bff614215/README.md)

> `bench/interpreters.py` maps a 501-field nested payload with the same mapping in every library.
>
> — [github.com/richapiai/pycanonic/blob/7fc4d2c1d557adb71c0b51725a59947…](https://github.com/richapiai/pycanonic/blob/7fc4d2c1d557adb71c0b51725a59947bff614215/README.md)

</details>
