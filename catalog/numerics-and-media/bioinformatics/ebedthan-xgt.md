# xgt (command-line client for the GTDB API)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Rust GTDB API client: 4.27x faster than a curl + jq loop on a 14-page query, but the task is network-bound and timings are noisy.

| | |
|---|---|
| **Beats** | curl + jq scripts (and Python + requests) paging through the GTDB REST API |
| **Claimed result** | 14 API pages: 1.50 versus 6.41 s for curl + jq (4.27x faster); 53 pages: 5.3 s vs 13.1 s (Python) and 25.2 s (curl + jq), dominated by network jitter |
| **Workload** | Fetching every genome of a GTDB genus (search --id) through the paginated GTDB REST API, three genus sizes, 10 timed runs after 3 warmups. |
| **Metric** | time (median wall clock) |
| **Hardware** | Intel Core i7-8650U laptop on residential broadband |
| **Toolchain** | hyperfine 1.20.0; Rust edition 2021 (MSRV 1.85 at publication) |
| **Measured** | 2026 |
| **Last commit** | 2026-12-02 |
| **Platforms** | Linux, macOS, Windows (self-contained binary) |
| **Install** | cargo install --git https://github.com/Ebedthan/xgt |
| **Links** | [repository](https://github.com/Ebedthan/xgt) · [documentation](https://doi.org/10.1093/gigascience/giag086) · [benchmark](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13505384/fullTextXML) |

## Verdict

In GigaScience, hyperfine runs on a laptop over residential broadband show xgt fastest on every query size: for a 14-page query, 1.50 s median against 6.41 s for curl + jq (4.27x), which the authors attribute to per-page process invocation overhead; for a 53-page query medians were 5.3 s for xgt, 13.1 s for Python and 25.2 s for curl + jq, but network jitter pushed the coefficient of variation over 100% and the authors themselves say those numbers are workflow efficiency rather than computational benchmarks. The task is network-bound, so the gain is from avoiding a process per page and handling pagination, not from Rust computation.

**Why tier C:** First-party; hyperfine settings, the GTDB release and the CPU are stated and an article repository is public, but timings depend on a home internet connection.

## Use it when

- Scripted, reproducible GTDB lookups, batch searches or cross-release taxonomy diffs

## Skip it when

- One-off small queries, where network latency dominates whatever client you use

## How it is fast

One process pages through the API with a reused HTTP connection, retries and typed JSON parsing, instead of spawning curl and jq for every page.

## Problems with the evidence

- Network-bound benchmark on residential broadband; large-query timings had over 100% coefficient of variation
- Baseline is a shell loop, not a dedicated GTDB client

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> , 14 API pages), the median completion time was 1.50 versus 6.41 s for
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13505384/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13505384/fullTextXML)

> (4.27x faster), reflecting per-page process invocation overhead. For the large query (
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13505384/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13505384/fullTextXML)

> , 53 pages), network jitter dominated; the median times of 5.3, 13.1, and 25.2 s for
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13505384/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13505384/fullTextXML)

> , respectively, should be interpreted as real-world workflow efficiency rather than isolated computational benchmarks (
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13505384/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13505384/fullTextXML)

> Values are mean, median, and standard deviation over 10 runs (3 warmup runs; GTDB release R232, residential broadband, Intel Core i7-8650 U).
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13505384/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13505384/fullTextXML)

> Here, we present xgt, an open-source command-line tool written in Rust [
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13505384/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13505384/fullTextXML)

</details>
