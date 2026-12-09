# pyroid (Rust reimplementations of PyYAML, jmespath, ftfy, dateutil, sqlparse, langdetect and other Python libraries)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (PyO3)` · `MIT AND Apache-2.0 AND BSD-2-Clause AND BSD-3-Clause AND ISC AND PSF-2.0 AND Unicode-3.0 AND Zlib` · 🟢 active

> Byte-identical Rust ports of PyYAML's safe loader, jmespath, ftfy, dateutil, sqlparse, packaging, difflib, langdetect and LLM data filters, 5-26x faster per call than the originals.

| | |
|---|---|
| **Beats** | The libraries it replaces, same API: PyYAML 6.0.3 (pure-Python SafeLoader and libyaml CSafeLoader), jmespath 1.1.0, python-dateutil 2.9.0.post0, ftfy 6.3.1, sqlparse 0.6.1, packaging 26.3, stdlib difflib, tabulate 0.10.0, langdetect 1.0.9, datatrove 0.10.1 |
| **Claimed result** | YAML (MB/s, 11,878-file corpus): safe_load_all 42.9 vs CSafeLoader 4.15 (10.3×) and SafeLoader 0.97; safe_dump_all 37.7 vs CSafeDumper 7.01 (5.4×); 1 MB file 76.5 vs 14.9 (5.1×). jmespath 1.1.0: compiled path query 4.03 µs vs 0.15 µs (26.0×); 10,000-record filter 15.89 ms vs 0.85 ms (18.7×). dateutil parse loop 27.0 vs 1.76 µs per string (15×). ftfy fix_text_batch 108× faster than ftfy 6.3.1 on one thread; FineWeb-style chain 27× faster than datatrove on 8 processes |
| **Workload** | Drop-in calls against each incumbent on real inputs: 11,878 YAML files (343 MB) plus 1-100 MB concatenations, boto3-style jmespath queries and 10,000-record filters, 608,343 real date strings, 10,000 FineWeb documents for ftfy and the cleaning chain |
| **Metric** | MB/s (YAML), best-of-N time per call (jmespath, dateutil), wall time (pipelines) |
| **Hardware** | AWS EC2 c7i.4xlarge (Intel Xeon Platinum 8488C / Sapphire Rapids, 16 vCPU), dedicated |
| **OS** | Amazon Linux 2023 |
| **Toolchain** | CPython 3.12.16 (YAML, jmespath, dateutil); CPython 3.13.18 for datatrove and free-threaded 3.15.2 for pyroid's chain; PyYAML 6.0.3 with libyaml 0.2.5; pyroid release wheels built on the instance |
| **Measured** | 2026-11-14 |
| **Last commit** | 2026-11-24 |
| **Platforms** | CPython 3.11-3.15 and free-threaded 3.14t/3.15t wheels for Linux (glibc and musl), macOS and Windows, x86-64 and ARM64 |
| **Install** | pip install pyroid |
| **Links** | [repository](https://github.com/ao/pyroid) · [documentation](https://ataiva.com/open-source/pyroid/docs/) · [benchmark](https://github.com/ao/pyroid/blob/aceb601d2621867a1995bb401d1a76523fd62580/docs/benchmarks.md#pyroidyaml) |

## Verdict

On a dedicated c7i.4xlarge, safe_load reads an 11,878-file real YAML corpus at 42.9 MB/s against 4.15 MB/s for PyYAML's libyaml-backed CSafeLoader (10.3x) and 0.97 MB/s for its default pure-Python loader; jmespath queries run 10-26x faster than jmespath 1.1.0 and dateutil's parse 15x faster in a plain loop, each with results checked identical first. The gap to libyaml narrows to 5.1x on a single 1 MB file, and the larger pipeline figures (27x, 108x) depend on free-threaded CPython and batch APIs.

**Why tier A:** First-party, but each table names the instance, CPU, CPython and incumbent versions, run counts and date, and points to the committed harness and raw result files under bench/.

## Use it when

- Code that loads lots of YAML, runs jmespath over boto3 responses, or parses many date strings
- LLM data pipelines built on datatrove, ftfy, fastText and MinHash dedup

## Skip it when

- You use YAML 1.2 or ruamel.yaml round-tripping, which this does not replace
- Options or inputs a module does not port; it falls back to the original library with a warning

## How it is fast

Each module parses and builds results in Rust instead of interpreted Python, and the batch functions release the GIL and use every core, so threads replace worker processes and one loaded model is shared.

## What it costs

- A large native package with a compound license expression covering the ported code
- Rewrites track specific upstream versions and must follow their changes

## Problems with the evidence

- Version 1.0 is a rewrite whose API is incompatible with pyroid 0.1-0.7
- The pipeline figures compare pyroid on free-threaded CPython 3.15t against datatrove on CPython 3.13
- Several modules (Trafilatura, metrics, json_repair, jieba, NLTK) were only measured in a VM or on a shared machine, as the README says

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> On an AWS EC2 c7i.4xlarge, `yaml.safe_load` is 10× faster than PyYAML's `CSafeLoader` on 11,878 real YAML files, `jmespath.search` 10 to 26× faster than jmespath 1.1.0 on single queries of a boto3-style response, and `ftfy.fix_text_batch` 108× faster than ftfy 6.3.1 on one thread over 10,000 FineWeb documents.
>
> — [github.com/ao/pyroid/blob/aceb601d2621867a1995bb401d1a76523fd62580/…](https://github.com/ao/pyroid/blob/aceb601d2621867a1995bb401d1a76523fd62580/README.md)

> On 100,000 FineWeb documents on AWS EC2 c7i.4xlarge, pyroid's version of the chain is 27× faster than datatrove on 8 processes, with the same output.
>
> — [github.com/ao/pyroid/blob/aceb601d2621867a1995bb401d1a76523fd62580/…](https://github.com/ao/pyroid/blob/aceb601d2621867a1995bb401d1a76523fd62580/README.md)

> AWS EC2 c7i.4xlarge (Intel Xeon Sapphire Rapids, 16 vCPU), dedicated, nothing else running. MB/s of YAML read (loads) or written (dumps), one process at a time, each cell in a fresh one, CPython 3.12.16 with PyYAML 6.0.3 and libyaml 0.2.5
>
> — [github.com/ao/pyroid/blob/aceb601d2621867a1995bb401d1a76523fd62580/…](https://github.com/ao/pyroid/blob/aceb601d2621867a1995bb401d1a76523fd62580/docs/benchmarks.md)

> | corpus, 11,878 files | 42.9 | 0.97 | 4.15 | 10.3× | 37.7 | 1.82 | 7.01 | 5.4× | | 1 MB file | 76.5 | 1.50 | 14.9 | 5.1× |
>
> — [github.com/ao/pyroid/blob/aceb601d2621867a1995bb401d1a76523fd62580/…](https://github.com/ao/pyroid/blob/aceb601d2621867a1995bb401d1a76523fd62580/docs/benchmarks.md)

> Source: bench/yaml/baseline_bench.py, run on 2026-11-14
>
> — [github.com/ao/pyroid/blob/aceb601d2621867a1995bb401d1a76523fd62580/…](https://github.com/ao/pyroid/blob/aceb601d2621867a1995bb401d1a76523fd62580/docs/benchmarks.md)

> | path, compiled: `Reservations[0].Instances[0].State.Name` | 4.03 µs | 0.15 µs | 26.0× |
>
> — [github.com/ao/pyroid/blob/aceb601d2621867a1995bb401d1a76523fd62580/…](https://github.com/ao/pyroid/blob/aceb601d2621867a1995bb401d1a76523fd62580/docs/benchmarks.md)

> | 10,000 records, filter: `[?age > `30`].name` | 15.89 ms | 0.85 ms | 18.7× |
>
> — [github.com/ao/pyroid/blob/aceb601d2621867a1995bb401d1a76523fd62580/…](https://github.com/ao/pyroid/blob/aceb601d2621867a1995bb401d1a76523fd62580/docs/benchmarks.md)

> | `dateutil.parser.parse`, loop | 27.0 | 1× | 26.1 | 1× |
>
> — [github.com/ao/pyroid/blob/aceb601d2621867a1995bb401d1a76523fd62580/…](https://github.com/ao/pyroid/blob/aceb601d2621867a1995bb401d1a76523fd62580/docs/benchmarks.md)

> | pyroid `parse`, loop | 1.76 | 15× | 1.95 | 13× |
>
> — [github.com/ao/pyroid/blob/aceb601d2621867a1995bb401d1a76523fd62580/…](https://github.com/ao/pyroid/blob/aceb601d2621867a1995bb401d1a76523fd62580/docs/benchmarks.md)

> AWS EC2 c7i.4xlarge (Intel Xeon Platinum 8488C, 16 vCPU), Amazon Linux 2023
>
> — [github.com/ao/pyroid/blob/aceb601d2621867a1995bb401d1a76523fd62580/…](https://github.com/ao/pyroid/blob/aceb601d2621867a1995bb401d1a76523fd62580/docs/benchmarks.md)

</details>
