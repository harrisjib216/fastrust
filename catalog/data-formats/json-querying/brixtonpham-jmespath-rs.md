# jmespath-rs (JMESPath queries, Python package)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [JSON querying (jq filters and JSONPath)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust core (PyO3) with a Python API` · `MIT` · 🟢 active

> A Rust drop-in for Python's jmespath; 6.9-14.3x faster queries on AWS and Kubernetes payloads, and 2.9-7.4x faster on raw JSON bytes, in its own benchmark.

| | |
|---|---|
| **Beats** | jmespath 1.1.0 (jmespath.py, the pure-Python reference used by boto3, botocore and Ansible) |
| **Claimed result** | jmespath.search vs jmespath_rs.search: EC2 describe-instances 2,896 µs vs 420 µs (6.9×), S3 list-objects 3,120 µs vs 315 µs (9.9×), IAM policies 434 µs vs 30.4 µs (14.3×), Kubernetes PodList 2,568 µs vs 212 µs (12.1×), small payload 5.6 µs vs 0.7 µs (8.3×). Raw JSON, json.loads + jmespath vs search_json: 3,375 µs vs 936 µs (3.6×), 3,243 µs vs 463 µs (7.0×), 1,839 µs vs 626 µs (2.9×), 3,157 µs vs 773 µs (4.1×), 6.6 µs vs 0.9 µs (7.4×). Peak heap 9.1× lower on the EC2 raw JSON run |
| **Workload** | JMESPath filters and projections over AWS EC2 (600 instances), S3 (1,000 objects), IAM (300 policies), a Kubernetes PodList (500 pods) and a small API payload, both on parsed Python objects and on raw JSON bytes (146-227 KiB). |
| **Metric** | latency |
| **Hardware** | Apple Silicon (model not stated) |
| **Toolchain** | CPython 3.12; jmespath 1.1.0 vs jmespath-rs 0.1.0 |
| **Last commit** | 2026-12-06 |
| **Platforms** | abi3-py39 wheels for CPython 3.9-3.14 on Linux, macOS and Windows |
| **Install** | pip install jmespath-rs |
| **Links** | [repository](https://github.com/brixtonpham/jmespath-rs) · [documentation](https://pypi.org/project/jmespath-rs/) · [benchmark](https://github.com/brixtonpham/jmespath-rs/blob/b639f09fcadda100b1cf5d79dc1dd409b3e72e88/README.md) |

## Verdict

On five realistic payloads (EC2, S3, IAM, Kubernetes, a small API response) search over in-memory Python objects is 6.9x-14.3x faster than jmespath.search, and searching raw JSON bytes is 2.9x-7.4x faster than json.loads followed by jmespath. The project is young (0.1.x) and measured only on one Apple Silicon machine, but the compatibility claim is backed by running the upstream test suite.

**Why tier C:** First-party; the benchmark script is public and the Python and package versions are stated, but the machine is given only as 'Apple Silicon' with no OS.

## Use it when

- boto3, botocore or Ansible code spends time in jmespath (jmespath_rs.patch() swaps it in without changing imports)
- You query large JSON API responses and can pass the raw bytes to search_json

## Skip it when

- Queries run on tiny documents a few times per request, where microseconds do not matter
- You need a long track record: the package is at 0.1.x

## How it is fast

Expressions compile to a Rust AST that is evaluated directly against Python dicts and lists through PyO3, without jmespath.py's per-node Python visitor calls; search_json parses bytes into a borrowed DOM, evaluates with the GIL released and converts only the result to Python objects.

## What it costs

- A compiled dependency replacing a small pure-Python one
- Monkey-patching via patch() affects every user of jmespath in the process

## Problems with the evidence

- First-party numbers from one unnamed Apple Silicon machine
- The project is new (0.1.x)

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-08</summary>

> Measured locally on Apple Silicon (CPython 3.12, `jmespath==1.1.0` vs `jmespath-rs==0.1.0`) using `benchmarks/bench.py`:
>
> — [github.com/brixtonpham/jmespath-rs/blob/b639f09fcadda100b1cf5d79dc1…](https://github.com/brixtonpham/jmespath-rs/blob/b639f09fcadda100b1cf5d79dc1dd409b3e72e88/README.md)

> | AWS EC2 `describe-instances` (600 instances) | 2,896 µs | 420 µs | **6.9×** | **6.4×** |
>
> — [github.com/brixtonpham/jmespath-rs/blob/b639f09fcadda100b1cf5d79dc1…](https://github.com/brixtonpham/jmespath-rs/blob/b639f09fcadda100b1cf5d79dc1dd409b3e72e88/README.md)

> | AWS S3 `list-objects` (1,000 objects) | 3,120 µs | 315 µs | **9.9×** | **10.2×** |
>
> — [github.com/brixtonpham/jmespath-rs/blob/b639f09fcadda100b1cf5d79dc1…](https://github.com/brixtonpham/jmespath-rs/blob/b639f09fcadda100b1cf5d79dc1dd409b3e72e88/README.md)

> | AWS IAM policies (300 × 4 statements) | 434 µs | 30.4 µs | **14.3×** | **15.5×** |
>
> — [github.com/brixtonpham/jmespath-rs/blob/b639f09fcadda100b1cf5d79dc1…](https://github.com/brixtonpham/jmespath-rs/blob/b639f09fcadda100b1cf5d79dc1dd409b3e72e88/README.md)

> | Kubernetes `PodList` (500 pods) | 2,568 µs | 212 µs | **12.1×** | **7.9×** |
>
> — [github.com/brixtonpham/jmespath-rs/blob/b639f09fcadda100b1cf5d79dc1…](https://github.com/brixtonpham/jmespath-rs/blob/b639f09fcadda100b1cf5d79dc1dd409b3e72e88/README.md)

> | Small API payload (hot lookup) | 5.6 µs | 0.7 µs | **8.3×** | **9.1×** |
>
> — [github.com/brixtonpham/jmespath-rs/blob/b639f09fcadda100b1cf5d79dc1…](https://github.com/brixtonpham/jmespath-rs/blob/b639f09fcadda100b1cf5d79dc1dd409b3e72e88/README.md)

> | AWS EC2 `describe-instances` (600) | 226.9 KiB | 3,375 µs | 936 µs | **3.6×** |
>
> — [github.com/brixtonpham/jmespath-rs/blob/b639f09fcadda100b1cf5d79dc1…](https://github.com/brixtonpham/jmespath-rs/blob/b639f09fcadda100b1cf5d79dc1dd409b3e72e88/README.md)

> | AWS S3 `list-objects` (1,000) | 181.5 KiB | 3,243 µs | 463 µs | **7.0×** |
>
> — [github.com/brixtonpham/jmespath-rs/blob/b639f09fcadda100b1cf5d79dc1…](https://github.com/brixtonpham/jmespath-rs/blob/b639f09fcadda100b1cf5d79dc1dd409b3e72e88/README.md)

> | AWS IAM policies (300 × 4) | 202.7 KiB | 1,839 µs | 626 µs | **2.9×** |
>
> — [github.com/brixtonpham/jmespath-rs/blob/b639f09fcadda100b1cf5d79dc1…](https://github.com/brixtonpham/jmespath-rs/blob/b639f09fcadda100b1cf5d79dc1dd409b3e72e88/README.md)

> | Kubernetes `PodList` (500 pods) | 145.7 KiB | 3,157 µs | 773 µs | **4.1×** |
>
> — [github.com/brixtonpham/jmespath-rs/blob/b639f09fcadda100b1cf5d79dc1…](https://github.com/brixtonpham/jmespath-rs/blob/b639f09fcadda100b1cf5d79dc1dd409b3e72e88/README.md)

> | Small API payload | 0.1 KiB | 6.6 µs | 0.9 µs | **7.4×** |
>
> — [github.com/brixtonpham/jmespath-rs/blob/b639f09fcadda100b1cf5d79dc1…](https://github.com/brixtonpham/jmespath-rs/blob/b639f09fcadda100b1cf5d79dc1dd409b3e72e88/README.md)

> | EC2 raw JSON E2E (20 runs) — peak heap | 1,386.6 KiB | 153.1 KiB | **9.1× lower** |
>
> — [github.com/brixtonpham/jmespath-rs/blob/b639f09fcadda100b1cf5d79dc1…](https://github.com/brixtonpham/jmespath-rs/blob/b639f09fcadda100b1cf5d79dc1dd409b3e72e88/README.md)

</details>
