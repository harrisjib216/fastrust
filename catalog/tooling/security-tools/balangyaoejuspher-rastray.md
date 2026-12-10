# rastray (static security scanner)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Security scanning and forensics](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Rust pattern-based security, dependency and performance scanner, timed at 10-156x faster than Semgrep in a Docker-wrapped comparison with different rule sets.

| | |
|---|---|
| **Beats** | Semgrep CE 1.165.0 with the p/owasp-top-ten registry rules, run from the returntocorp/semgrep Docker image (gitleaks v8.30.1 and bandit 1.9.4 also timed) |
| **Claimed result** | Juice Shop 7.3 s vs Semgrep 140.5 s; WebGoat 1.4 s vs 218.5 s; RailsGoat 2.0 s vs 27.8 s; django-DefectDojo 48.3 s vs 12 m 04 s (bandit 23.7 s); summarized as 10×-156× faster than Semgrep |
| **Workload** | Scan six known-vulnerable or real applications (Juice Shop, NodeGoat, DVWA, RailsGoat, WebGoat, django-DefectDojo) with each tool's default rules |
| **Metric** | wall-clock time of one scan from process launch to exit |
| **OS** | Windows 11 with Docker Desktop |
| **Measured** | 2026 |
| **Last commit** | 2026-07-22 |
| **Platforms** | Single binary for Linux, macOS and Windows |
| **Install** | cargo install rastray |
| **Links** | [repository](https://github.com/balangyaoejuspher/rastray) · [documentation](https://balangyaoejuspher.github.io/rastray/) · [benchmark](https://github.com/balangyaoejuspher/rastray/blob/db5e86b54b9f45d7bde1d7a988753bd765ab30df/BENCHMARKS.md) |

## Verdict

The 10x-156x figures time different work: rastray's regex and tree-sitter pattern rules, which by design skip the multi-step taint flow Semgrep does, against Semgrep's OWASP registry pack launched through Docker, so container startup and registry rule download sit inside Semgrep's time. The findings counts differ widely per target, the host is only described as Windows 11 with Docker Desktop, and the numbers are for rastray 0.8.0 while the crate is now at 0.19.0. Bandit was faster than rastray on the one Python target.

**Why tier C:** First-party, with the PowerShell harness and pinned tool versions in the repository, but no CPU or memory stated and one timed run per tool.

## Use it when

- You want a fast pre-commit or CI gate for OWASP-style sink patterns, secrets and vulnerable lockfile entries in one binary
- Your codebase is mixed-language and you want one scanner rather than several

## Skip it when

- You need taint tracking where the user-controlled value reaches the sink through variables or function calls
- You need a same-rules speed comparison with Semgrep before replacing it

## How it is fast

One native binary walks the tree in parallel and runs linear-time regex sinks and tree-sitter queries with no interprocedural dataflow, no Python runtime and no rule download at scan time.

## What it costs

- Single-step sink matching misses flows Semgrep and CodeQL catch

## Problems with the evidence

- Semgrep, gosec and gitleaks were run through Docker, adding roughly 1.5-3 s of container startup per run, and Semgrep fetches its registry pack at run time
- Rule sets and finding counts differ per tool; the project says the counts are not directly comparable
- One run per tool on an unspecified Windows 11 machine; measured with rastray 0.8.0

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> | target            | rastray | semgrep | gitleaks | bandit | eslint-security | |-------------------|--------:|--------:|---------:|-------:|----------------:| | Juice Shop        |   7.3 s | 140.5 s |   16.6 s |  *N/A* |           4.6 s |
>
> — [github.com/balangyaoejuspher/rastray/blob/db5e86b54b9f45d7bde1d7a98…](https://github.com/balangyaoejuspher/rastray/blob/db5e86b54b9f45d7bde1d7a988753bd765ab30df/BENCHMARKS.md)

> | RailsGoat         |   2.0 s |  27.8 s |    2.6 s |  *N/A* |          *N/A*  | | WebGoat           |   1.4 s | 218.5 s |    7.9 s |  *N/A* |          *N/A*  | | django-DefectDojo |  48.3 s | 12 m 04 s |  89.2 s | 23.7 s |          *N/A*  |
>
> — [github.com/balangyaoejuspher/rastray/blob/db5e86b54b9f45d7bde1d7a98…](https://github.com/balangyaoejuspher/rastray/blob/db5e86b54b9f45d7bde1d7a988753bd765ab30df/BENCHMARKS.md)

> rastray runs **10×-156× faster than Semgrep** on the OWASP-Top-Ten ruleset across every target.
>
> — [github.com/balangyaoejuspher/rastray/blob/db5e86b54b9f45d7bde1d7a98…](https://github.com/balangyaoejuspher/rastray/blob/db5e86b54b9f45d7bde1d7a988753bd765ab30df/BENCHMARKS.md)

> the same Windows 11 host running Docker Desktop. Docker-wrapped   tools (semgrep, gosec, gitleaks) include the container startup tax   (~1.5–3 s per run).
>
> — [github.com/balangyaoejuspher/rastray/blob/db5e86b54b9f45d7bde1d7a98…](https://github.com/balangyaoejuspher/rastray/blob/db5e86b54b9f45d7bde1d7a988753bd765ab30df/docs/src/benchmarks/methodology.md)

> are **not directly comparable**
>
> — [github.com/balangyaoejuspher/rastray/blob/db5e86b54b9f45d7bde1d7a98…](https://github.com/balangyaoejuspher/rastray/blob/db5e86b54b9f45d7bde1d7a988753bd765ab30df/docs/src/benchmarks/methodology.md)

> | **rastray**                                                     | polyglot (security + perf)     | 0.8.0                        |
>
> — [github.com/balangyaoejuspher/rastray/blob/db5e86b54b9f45d7bde1d7a98…](https://github.com/balangyaoejuspher/rastray/blob/db5e86b54b9f45d7bde1d7a988753bd765ab30df/docs/src/benchmarks/methodology.md)

> docker run --rm -v "${TargetDir}:/src" returntocorp/semgrep:latest semgrep scan --config=p/owasp-top-ten --json --quiet --metrics=off /src
>
> — [github.com/balangyaoejuspher/rastray/blob/db5e86b54b9f45d7bde1d7a98…](https://github.com/balangyaoejuspher/rastray/blob/db5e86b54b9f45d7bde1d7a988753bd765ab30df/scripts/benchmarks/run.ps1)

> It **deliberately does not** do multi-step taint flow analysis.
>
> — [github.com/balangyaoejuspher/rastray/blob/db5e86b54b9f45d7bde1d7a98…](https://github.com/balangyaoejuspher/rastray/blob/db5e86b54b9f45d7bde1d7a988753bd765ab30df/README.md)

</details>
