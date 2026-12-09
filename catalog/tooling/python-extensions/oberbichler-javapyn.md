# javapyn (Rust Solr javabin decoder for Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3, arrow C data interface)` · `ISC` · 🟢 active

> Rust decoder for Solr's binary javabin format; on par with orjson on JSON for dict output, with lower memory and a faster Arrow path.

| | |
|---|---|
| **Beats** | Requesting Solr responses as JSON and parsing them with json.loads or orjson.loads |
| **Claimed result** | 1_000_000 Solr movie records: json.loads 0.6539 s, orjson.loads 0.3540 s (1.8x), javapyn.deserialize 0.3302 s (2.0x), deserialize_arrow 0.1694 s (4.0x). vs orjson about 1.07x for Python objects (derived from page data). Streaming 20_000_000 records: 399,780 docs/sec as objects |
| **Workload** | Decoding a 1,000,000-document Solr select response held in memory (javabin 71.42 MB vs JSON 113.38 MB), and streaming 20,000,000 documents |
| **Metric** | wall time of a single decode; peak RSS |
| **Hardware** | Apple M1 Pro |
| **OS** | macOS |
| **Toolchain** | CPython 3.14 |
| **Last commit** | 2026-08-17 |
| **Platforms** | CPython 3.10+ |
| **Install** | pip install javapyn |
| **Links** | [repository](https://github.com/oberbichler/javapyn) · [documentation](https://pypi.org/project/javapyn/) · [benchmark](https://github.com/oberbichler/javapyn/blob/c4da830927d1004143f389a3e052aa91b46c5432/scripts/bench_huge_data.py) |

## Verdict

The 2.0x headline for object output is against the stdlib json.loads. Against orjson, which the same table lists, javapyn.deserialize takes 0.3302 s vs 0.3540 s, about 1.07x (derived from page data). The 4.0x row (deserialize_arrow) returns a columnar pyarrow RecordBatch rather than Python dicts, so it is a different output. Each method is timed once on one in-memory buffer, with no repetition. The README's '2.3x smaller wire payload' does not match its own sizes (113.38 vs 71.42 MB is about 1.6x, derived from page data). The memory savings (395 vs 647 MB for orjson) are the more distinctive result.

**Why tier C:** First-party; the scripts are public and the machine is stated, but each method is timed in a single run and no raw output is committed.

## Use it when

- You fetch large Solr result sets and want lower memory, streaming /export decoding, or Arrow/Polars output

## Skip it when

- You only need Python dicts and already use orjson on wt=json: speed is about the same

## How it is fast

It decodes Solr's compact javabin tag stream in Rust, either into Python objects or straight into Arrow columns without creating per-value Python objects, and can stream documents as network chunks arrive.

## What it costs

- Solr-specific binary format; needs wt=javabin on the request

## Problems with the evidence

- Headline is vs stdlib json; vs orjson about 1.07x
- Each method is timed in a single run
- Wire-size ratio in the README is overstated

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> We measured performance on a modern system (CPython 3.14, Apple Silicon M1 Pro). The benchmarks are fully reproducible using the scripts folder.
>
> — [github.com/oberbichler/javapyn/blob/c4da830927d1004143f389a3e052aa9…](https://github.com/oberbichler/javapyn/blob/c4da830927d1004143f389a3e052aa91b46c5432/README.md)

> This benchmark parses 1_000_000 movie records (JSON = 113.38 MB, javabin = 71.42 MB, representing a 2.3x smaller wire payload):
>
> — [github.com/oberbichler/javapyn/blob/c4da830927d1004143f389a3e052aa9…](https://github.com/oberbichler/javapyn/blob/c4da830927d1004143f389a3e052aa91b46c5432/README.md)

> | json.loads (std-lib JSON)          |  0.6539 s  |    522.0 MB     | baseline speed                | | orjson.loads (Rust JSON)           |  0.3540 s  |    647.2 MB     | 1.8x faster                   | | javapyn.deserialize (Rust)         |  0.3302 s  |    395.0 MB     | 2.0x faster with 25% less RAM | | javapyn.deserialize_arrow (Polars) |  0.1694 s  |    100.2 MB     | 4.0x faster with 5x less…
>
> — [github.com/oberbichler/javapyn/blob/c4da830927d1004143f389a3e052aa9…](https://github.com/oberbichler/javapyn/blob/c4da830927d1004143f389a3e052aa91b46c5432/README.md)

> This benchmark stream-processes 20_000_000 movie records (ca. 1.43 GB javabin, equivalent to ca. 4.5 GB raw Solr JSON) on the fly.
>
> — [github.com/oberbichler/javapyn/blob/c4da830927d1004143f389a3e052aa9…](https://github.com/oberbichler/javapyn/blob/c4da830927d1004143f389a3e052aa91b46c5432/README.md)

> | StreamDecoder (Objects)     |  50.03 s   |     399,780      | flat (~523 MB)  | Streaming Python dictionary structures     |
>
> — [github.com/oberbichler/javapyn/blob/c4da830927d1004143f389a3e052aa9…](https://github.com/oberbichler/javapyn/blob/c4da830927d1004143f389a3e052aa91b46c5432/README.md)

> start_time = time.perf_counter()     data_orjson = orjson.loads(json_bytes)
>
> — [github.com/oberbichler/javapyn/blob/c4da830927d1004143f389a3e052aa9…](https://github.com/oberbichler/javapyn/blob/c4da830927d1004143f389a3e052aa91b46c5432/scripts/bench_huge_data.py)

</details>
