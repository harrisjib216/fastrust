# Pyscan (Python dependency vulnerability scanner)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Security scanning and forensics](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> A Rust scanner for vulnerable Python dependencies that queries OSV in one batch request and peaks near 50 MB, several times less than pip-audit or Safety, while matching or beating their run time.

| | |
|---|---|
| **Beats** | pip-audit 2.10.0 (PyPA's scanner, the usual default for auditing Python dependencies against OSV), and Safety 3.7.0 |
| **Claimed result** | Committed report (hyperfine, 5 runs): 15 deps 6.2357 s vs pip-audit 6.7312 s (1.08x) and Safety 8.4675 s; 88 deps 6.9403 s vs 62.241 s (8.97x) and 10.387 s (1.5x); 714 deps 5.3706 s vs 18.944 s (3.53x) and 8.189 s (1.52x). Peak RSS 42-53 MB vs pip-audit 80-433 MB and Safety 320-321 MB. BENCHMARKS.md prose: 5.25x vs pip-audit and 2.30x vs Safety on the medium set |
| **Workload** | Scan a requirements list of 15, 88 or 714 pinned dependencies for known vulnerabilities through the OSV database, end to end from the command line, with 3 warm-ups and 5 timed runs each. |
| **Metric** | wall-clock time and peak memory |
| **Hardware** | 12th Gen Intel Core i5-12450H, 15 GiB RAM; OSV API latency about 764 ms, 83.5 Mbit/s download |
| **OS** | Arch Linux (kernel 6.19.11) |
| **Toolchain** | pyscan 2.0.0 binary; rustc and build flags not stated |
| **Measured** | 2026-04-19 |
| **Last commit** | 2026-06-03 |
| **Platforms** | Linux, macOS and Windows (crates.io and a PyPI wheel) |
| **Install** | pipx install pyscan-rs, pip install pyscan-rs, or cargo install pyscan |
| **Links** | [repository](https://github.com/ohaswin/pyscan) · [benchmark](https://github.com/ohaswin/pyscan/blob/1521110254fab2b0c03d7176f807f2ed880ba5f6/BENCHMARKS.md) |

## Verdict

Memory holds up: 42-53 MB peak against 80-433 MB for pip-audit and about 320 MB for Safety. Speed only partly: the committed report has Pyscan 1.08x faster than pip-audit on 15 dependencies, 8.97x on 88 and 3.53x on 714, and 1.36-1.52x faster than Safety, while BENCHMARKS.md quotes 5.25x and 2.30x that the report does not contain; every run is bounded by OSV API round trips of about 0.76 s.

**Why tier C:** First-party, with the hyperfine script, dependency lists and a JSON report recording the CPU, OS and tool versions committed; but the scans run against the live OSV API over the author's home connection, so results depend on the network, and the prose figures disagree with the report.

## Use it when

- CI jobs where pip-audit's memory or run time on large requirement sets is a problem
- Scanning SBOMs (CycloneDX, SPDX), uv.lock or pyproject files without creating an environment

## Skip it when

- You need pip-audit's dependency resolution of unpinned requirements or its fix suggestions
- Small projects: on 15 dependencies it was within 8% of pip-audit

## How it is fast

It sends every dependency to OSV's batch query endpoint in a single HTTP request and fetches the details of each vulnerability found concurrently with reqwest, so run time tracks the number of vulnerabilities rather than dependencies; there is no Python interpreter or resolver in the process.

## What it costs

- Uses heuristics for reachability (where an import appears), not a full call graph
- The author notes it has not been battle-tested across every edge case and recommends layering it with other scanners

## Problems with the evidence

- Every tool waits on the OSV API, so timings depend on network latency (about 0.76 s per round trip in the run) and on how many vulnerabilities are found: the 714-dependency set ran faster than the 15-dependency one
- pip-audit's 62 s on the 88-dependency set is far slower than its 19 s on 714 dependencies, so the 8.97x figure looks dataset-specific
- The 5.25x and 2.30x in BENCHMARKS.md do not match the committed benchmark_report.json
- One machine on a home connection; no other runs published

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-08</summary>

> "cpu_model": "12th Gen Intel(R) Core(TM) i5-12450H"
>
> — [github.com/ohaswin/pyscan/blob/1521110254fab2b0c03d7176f807f2ed880b…](https://github.com/ohaswin/pyscan/blob/1521110254fab2b0c03d7176f807f2ed880ba5f6/benchmarks/benchmark_report.json)

> "tool_versions": {       "pyscan": "pyscan 2.0.0", "pip_audit": "pip-audit 2.10.0", "safety": "safety, version 3.7.0", "hyperfine": "hyperfine 1.20.0"     }
>
> — [github.com/ohaswin/pyscan/blob/1521110254fab2b0c03d7176f807f2ed880b…](https://github.com/ohaswin/pyscan/blob/1521110254fab2b0c03d7176f807f2ed880ba5f6/benchmarks/benchmark_report.json)

> "osv_api_latency_ms": {       "mean": 763.8
>
> — [github.com/ohaswin/pyscan/blob/1521110254fab2b0c03d7176f807f2ed880b…](https://github.com/ohaswin/pyscan/blob/1521110254fab2b0c03d7176f807f2ed880ba5f6/benchmarks/benchmark_report.json)

> "dependency_count": 15,       "pyscan_mean_s": 6.235738013540001,       "pip_audit_mean_s": 6.73128645534,       "safety_mean_s": 8.46756604914,
>
> — [github.com/ohaswin/pyscan/blob/1521110254fab2b0c03d7176f807f2ed880b…](https://github.com/ohaswin/pyscan/blob/1521110254fab2b0c03d7176f807f2ed880ba5f6/benchmarks/benchmark_report.json)

> "speedup_factor": 1.08,       "speedup_vs_safety": 1.36,
>
> — [github.com/ohaswin/pyscan/blob/1521110254fab2b0c03d7176f807f2ed880b…](https://github.com/ohaswin/pyscan/blob/1521110254fab2b0c03d7176f807f2ed880ba5f6/benchmarks/benchmark_report.json)

> "dependency_count": 88,       "pyscan_mean_s": 6.940392254,       "pip_audit_mean_s": 62.241246221000004,       "safety_mean_s": 10.387434041800002,
>
> — [github.com/ohaswin/pyscan/blob/1521110254fab2b0c03d7176f807f2ed880b…](https://github.com/ohaswin/pyscan/blob/1521110254fab2b0c03d7176f807f2ed880ba5f6/benchmarks/benchmark_report.json)

> "speedup_factor": 8.97,       "speedup_vs_safety": 1.5,
>
> — [github.com/ohaswin/pyscan/blob/1521110254fab2b0c03d7176f807f2ed880b…](https://github.com/ohaswin/pyscan/blob/1521110254fab2b0c03d7176f807f2ed880ba5f6/benchmarks/benchmark_report.json)

> "dependency_count": 714,       "pyscan_mean_s": 5.37062894166,       "pip_audit_mean_s": 18.944299657259997,       "safety_mean_s": 8.189016012660002,
>
> — [github.com/ohaswin/pyscan/blob/1521110254fab2b0c03d7176f807f2ed880b…](https://github.com/ohaswin/pyscan/blob/1521110254fab2b0c03d7176f807f2ed880ba5f6/benchmarks/benchmark_report.json)

> "speedup_factor": 3.53,       "speedup_vs_safety": 1.52,
>
> — [github.com/ohaswin/pyscan/blob/1521110254fab2b0c03d7176f807f2ed880b…](https://github.com/ohaswin/pyscan/blob/1521110254fab2b0c03d7176f807f2ed880ba5f6/benchmarks/benchmark_report.json)

> "pyscan_peak_rss_mb": 53,       "pip_audit_peak_rss_mb": 433,       "safety_peak_rss_mb": 320
>
> — [github.com/ohaswin/pyscan/blob/1521110254fab2b0c03d7176f807f2ed880b…](https://github.com/ohaswin/pyscan/blob/1521110254fab2b0c03d7176f807f2ed880ba5f6/benchmarks/benchmark_report.json)

> "pyscan_peak_rss_mb": 42,       "pip_audit_peak_rss_mb": 80,       "safety_peak_rss_mb": 320
>
> — [github.com/ohaswin/pyscan/blob/1521110254fab2b0c03d7176f807f2ed880b…](https://github.com/ohaswin/pyscan/blob/1521110254fab2b0c03d7176f807f2ed880ba5f6/benchmarks/benchmark_report.json)

> "pyscan_peak_rss_mb": 42,       "pip_audit_peak_rss_mb": 117,       "safety_peak_rss_mb": 321
>
> — [github.com/ohaswin/pyscan/blob/1521110254fab2b0c03d7176f807f2ed880b…](https://github.com/ohaswin/pyscan/blob/1521110254fab2b0c03d7176f807f2ed880ba5f6/benchmarks/benchmark_report.json)

> "kernel": "6.19.11-arch1-1", "os": "Arch Linux"
>
> — [github.com/ohaswin/pyscan/blob/1521110254fab2b0c03d7176f807f2ed880b…](https://github.com/ohaswin/pyscan/blob/1521110254fab2b0c03d7176f807f2ed880ba5f6/benchmarks/benchmark_report.json)

> "generated_at": "2026-04-19T03:33:28Z"
>
> — [github.com/ohaswin/pyscan/blob/1521110254fab2b0c03d7176f807f2ed880b…](https://github.com/ohaswin/pyscan/blob/1521110254fab2b0c03d7176f807f2ed880ba5f6/benchmarks/benchmark_report.json)

> *Note: Pyscan achieves a massive **5.25x speedup** against pip-audit and a **2.30x speedup** against safety on medium datasets.*
>
> — [github.com/ohaswin/pyscan/blob/1521110254fab2b0c03d7176f807f2ed880b…](https://github.com/ohaswin/pyscan/blob/1521110254fab2b0c03d7176f807f2ed880ba5f6/BENCHMARKS.md)

</details>
