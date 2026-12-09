# ormsgpack (MessagePack for Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust core (PyO3) with a Python API` · `Apache-2.0 OR MIT` · 🟢 active

> orjson-derived MessagePack library for Python; independently 2.5x faster than msgpack at packing but about even at unpacking.

| | |
|---|---|
| **Beats** | msgpack (msgpack-python, the C-accelerated reference package): 1.0.7 in msgspec's independent run |
| **Claimed result** | Old README: serializes faster than msgpack-python and deserializes a bit slower; dataclass serialization median 3.5815 ms vs 141.1823 ms (39.42). msgspec: packb 0.161 ms vs msgpack 0.403 ms (2.5x), unpackb 0.746 ms vs 0.799 ms (1.07x) (derived from page data) |
| **Workload** | msgspec: encode and decode a generated directory tree of nested dicts with string and integer fields, timed with timeit (ormsgpack.packb/unpackb against msgpack.dumps/loads). ormsgpack's old table: serializing a list of dataclass instances, with msgpack given a default hook. |
| **Metric** | latency |
| **Hardware** | '~2020 x86 Linux laptop' (msgspec) |
| **OS** | Linux (msgspec) |
| **Toolchain** | msgspec run on CPython 3.11 with ormsgpack 1.4.1 and msgpack 1.0.7 |
| **Measured** | 2023-12 |
| **Last commit** | 2026-11-30 |
| **Platforms** | CPython, PyPy and GraalPy wheels for Linux, macOS and Windows |
| **Install** | pip install ormsgpack |
| **Links** | [repository](https://github.com/ormsgpack/ormsgpack) · [documentation](https://ormsgpack.readthedocs.io/) · [benchmark](https://github.com/msgspec/msgspec/blob/104820d07706903522c75d17b67ba15879afdec8/docs/benchmarks.rst) |

## Verdict

ormsgpack calls itself a fast MessagePack library, and until November 2024 its README said it 'serializes faster than msgpack-python and deserializes a bit slower'. msgspec's independent benchmark agrees on the shape: packing 2.5x faster than msgpack, unpacking only 7% faster. The README no longer publishes any numbers; the one first-party table left in its history, 39x on dataclasses, makes msgpack convert each dataclass through a Python hook.

**Why tier B:** msgspec's benchmark is independent of ormsgpack (though by the author of a competing library), with public code, library versions and CPython 3.11 stated, but only '~2020 x86 Linux laptop' for hardware. ormsgpack's own claim is a sentence, and its old table is a 2021 pytest-benchmark run with no environment given.

## Use it when

- You pack much more than you unpack, or pack dataclasses, pydantic models, datetimes or numpy arrays that msgpack can only handle through a Python hook
- You want orjson's API and options for MessagePack

## Skip it when

- Your workload is mostly unpacking: msgspec measured it only 7% faster than msgpack
- You can decode into a schema: msgspec measured its own MessagePack decoder faster than both

## How it is fast

Derived from orjson: it walks Python objects through the C API and writes into one growing buffer, and serializes dataclasses, datetimes, UUIDs, numpy arrays and pydantic models natively rather than through a Python default hook. Unpacking has to create the same Python objects msgpack's C extension creates, which is why that side gains little.

## What it costs

- Different API and options from msgpack (packb/unpackb with orjson-style flags); not every msgpack feature, such as streaming Unpacker, is offered
- A compiled Rust extension; building from source needs a Rust toolchain

## Problems with the evidence

- The current README publishes no numbers; the 'deserializes a bit slower' sentence and the dataclass table were removed in November 2024
- msgspec's run is from December 2023 with ormsgpack 1.4.1; the current release is 1.13.1
- The 39x dataclass figure compares native dataclass support with msgpack calling a Python default hook per object, and its run (2021) gives no versions or hardware
- msgspec's author makes a competing library, and only one workload was measured

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-08</summary>

> ormsgpack is a fast [MessagePack](https://msgpack.org/) serialization library for Python derived from [orjson](https://github.com/ijl/orjson), with native support for various Python types.
>
> — [github.com/ormsgpack/ormsgpack/blob/a038bfecd18bdaa66f515cd66cdc55d…](https://github.com/ormsgpack/ormsgpack/blob/a038bfecd18bdaa66f515cd66cdc55d93208c5a0/README.md)

> It serializes faster than [msgpack-python](https://github.com/msgpack/msgpack-python) and deserializes a bit slower (right now).
>
> — [github.com/ormsgpack/ormsgpack/blob/b87778947762aa2ade0eacfe5063043…](https://github.com/ormsgpack/ormsgpack/blob/b87778947762aa2ade0eacfe5063043d5c5b5e9b/README.md)

> test_dataclass_ormsgpack       3.4248 (1.0)        7.7949 (1.0)        3.6266 (1.0)      0.3293 (1.0)        3.5815 (1.0)
>
> — [github.com/ormsgpack/ormsgpack/blob/b87778947762aa2ade0eacfe5063043…](https://github.com/ormsgpack/ormsgpack/blob/b87778947762aa2ade0eacfe5063043d5c5b5e9b/README.md)

> test_dataclass_msgpack       140.2774 (40.96)    143.6087 (18.42)    141.3847 (38.99)    1.0038 (3.05)     141.1823 (39.42)
>
> — [github.com/ormsgpack/ormsgpack/blob/b87778947762aa2ade0eacfe5063043…](https://github.com/ormsgpack/ormsgpack/blob/b87778947762aa2ade0eacfe5063043d5c5b5e9b/README.md)

> benchmark(msgpack.packb, objects_as_dataclass, default=default)
>
> — [github.com/ormsgpack/ormsgpack/blob/b87778947762aa2ade0eacfe5063043…](https://github.com/ormsgpack/ormsgpack/blob/b87778947762aa2ade0eacfe5063043d5c5b5e9b/benchmarks/bench_dataclass.py)

> - msgpack_ (1.0.7) - ormsgpack_ (1.4.1)
>
> — [github.com/msgspec/msgspec/blob/104820d07706903522c75d17b67ba15879a…](https://github.com/msgspec/msgspec/blob/104820d07706903522c75d17b67ba15879afdec8/docs/benchmarks.rst)

> {"label": "msgpack", "encode": 0.00040346372400017574, "decode": 0.0007988804240012541},         {"label": "ormsgpack", "encode": 0.00016052370499983226, "decode": 0.0007458347079991654}
>
> — [github.com/msgspec/msgspec/blob/104820d07706903522c75d17b67ba15879a…](https://github.com/msgspec/msgspec/blob/104820d07706903522c75d17b67ba15879afdec8/docs/benchmarks.rst)

> ``msgspec`` is measurably faster than other Python MessagePack libraries like ``msgpack`` or ``ormsgpack``.
>
> — [github.com/msgspec/msgspec/blob/104820d07706903522c75d17b67ba15879a…](https://github.com/msgspec/msgspec/blob/104820d07706903522c75d17b67ba15879afdec8/docs/benchmarks.rst)

> In all cases benchmarks were run on my local development machine (a ~2020     x86 Linux laptop) using CPython 3.11.
>
> — [github.com/msgspec/msgspec/blob/104820d07706903522c75d17b67ba15879a…](https://github.com/msgspec/msgspec/blob/104820d07706903522c75d17b67ba15879afdec8/docs/benchmarks.rst)

> "ormsgpack", ormsgpack.__version__, ormsgpack.packb, ormsgpack.unpackb
>
> — [github.com/msgspec/msgspec/blob/104820d07706903522c75d17b67ba15879a…](https://github.com/msgspec/msgspec/blob/104820d07706903522c75d17b67ba15879afdec8/benchmarks/bench_encodings.py)

</details>
