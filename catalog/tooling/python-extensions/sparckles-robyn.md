# Robyn (Python web framework with a Rust runtime)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust runtime (actix-web and Tokio, through PyO3) with a Python API` · `BSD-2-Clause` · 🟢 active

> Python web framework on a Rust HTTP runtime; 3.5x FastAPI in the TechEmpower round it cites, 1.3x on plaintext and slightly slower on JSON in the next one.

| | |
|---|---|
| **Beats** | FastAPI on Gunicorn with Uvicorn workers, as TechEmpower runs it (FastAPI 0.109.1 in Round 23); Flask is not in the rounds Robyn cites |
| **Claimed result** | README: a High-Performance web framework with a Rust runtime, shown with a TechEmpower Round 22 plaintext chart. TechEmpower raw totals for the best 15-second run: Round 22 plaintext Robyn 9076240 requests vs FastAPI 2581403; Round 23 plaintext Robyn 6695952 (const route 9205248) vs FastAPI 5075470 and Uvicorn 15215170; Round 23 JSON Robyn 5050236 vs FastAPI 5323486. Per second (derived from page data): Round 22 plaintext 605083 vs 172094 (3.5x), Round 23 plaintext 446397 vs 338365 (1.32x) with the const route at 613683 and Uvicorn at 1014345, Round 23 JSON 336682 vs 354899 (0.95x) |
| **Workload** | TechEmpower plaintext (pipelined 'Hello, World!' responses at 256 to 16384 connections) and JSON serialization (a small object at 16 to 512 connections) tests, 15 seconds per concurrency level, best level counted. Robyn runs its own multi-process Rust server; FastAPI runs on Gunicorn with Uvicorn workers. |
| **Metric** | throughput |
| **Hardware** | TechEmpower Citrine environment (Dell R440 servers, Intel Xeon Gold 5120, 10 GbE) |
| **OS** | Linux (Docker containers, TechEmpower toolset) |
| **Toolchain** | Robyn 0.37.0 (Round 22) and 0.62.0 (Round 23) on Python 3.12; FastAPI 0.93.0 and 0.109.1 |
| **Measured** | 2025-01-30 |
| **Last commit** | 2026-08-09 |
| **Platforms** | CPython wheels for Linux, macOS and Windows |
| **Install** | pip install robyn |
| **Links** | [repository](https://github.com/sparckles/robyn) · [documentation](https://robyn.tech/documentation) · [benchmark](https://www.techempower.com/benchmarks/#section=data-r23&test=plaintext) |

## Verdict

Robyn's README backs its high-performance claim with a chart from TechEmpower Round 22, where it served 3.5x FastAPI's plaintext throughput (derived from page data). In Round 23 the gap shrank to 1.32x on plaintext, mostly because FastAPI's result doubled, and on the JSON serialization test Robyn was 5% slower than FastAPI. A raw ASGI app on Uvicorn beat both by more than 2x on plaintext.

**Why tier B:** TechEmpower runs every framework on the same dedicated hardware and publishes raw per-concurrency results; the implementations are contributed by each project. Robyn itself publishes only a chart image of Round 22.

## Use it when

- You serve trivial or constant responses at very high rates, where keeping the HTTP layer in Rust (and const routes) pays off
- You want an all-in-one framework and server without assembling Gunicorn and Uvicorn

## Skip it when

- You expect a multiple of FastAPI's throughput for JSON APIs: in Round 23 Robyn was 5% slower on the JSON test
- You need the ASGI ecosystem (middleware, Starlette-based tooling): Robyn is not an ASGI framework

## How it is fast

Robyn runs the HTTP server, routing and response writing in Rust (actix-web on Tokio) across several processes, and calls Python only for the handler. Routes marked const have their response cached in Rust after the first call, so later requests never enter Python, which is why the const variant leads the plaintext test.

## What it costs

- Its own routing, request and middleware APIs instead of ASGI, so FastAPI or Starlette code and middleware do not carry over
- A younger and smaller ecosystem than FastAPI or Flask

## Problems with the evidence

- The README's chart is from Round 22 (October 2023, Robyn 0.37.0); Robyn is now at 0.88.0 and no later round has been published
- FastAPI's Round 22 plaintext result (172094 per second) was half its Round 23 result, which inflates the gap in the chart Robyn cites (derived from page data)
- Robyn has no JSON result in Round 22 and no database-test implementation in either round, so only plaintext and JSON can be compared
- TechEmpower tests are microbenchmarks of framework overhead; each implementation is contributed and tuned by its project

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-08</summary>

> Robyn is a High-Performance, Community-Driven, and Innovator Friendly Web Framework with a Rust runtime.
>
> — [github.com/sparckles/robyn/blob/1170748e211c2d51ac9278e126c82338bd0…](https://github.com/sparckles/robyn/blob/1170748e211c2d51ac9278e126c82338bd08ff2a/README.md)

> Source: [TechEmpower Round 22](https://www.techempower.com/benchmarks/#section=data-r22&test=plaintext)
>
> — [github.com/sparckles/robyn/blob/1170748e211c2d51ac9278e126c82338bd0…](https://github.com/sparckles/robyn/blob/1170748e211c2d51ac9278e126c82338bd08ff2a/README.md)

> "name": "Continuous Benchmarking Run 2023-10-11 08:00:48"
>
> — [techempower.com/benchmarks/results/round22/ph.json](https://www.techempower.com/benchmarks/results/round22/ph.json)

> "robyn": [ { "latencyAvg": "9.90ms", "latencyStdev": "8.94ms", "latencyMax": "81.89ms", "totalRequests": 8776032, "startTime": 1697453737, "endTime": 1697453752 }, { "latencyAvg": "21.43ms", "latencyStdev": "15.24ms", "latencyMax": "138.99ms", "totalRequests": 9037088, "startTime": 1697453754, "endTime": 1697453770 }, { "latencyAvg": "65.59ms", "latencyStdev": "39.43ms", "latencyMax": "272.90ms", …
>
> — [techempower.com/benchmarks/results/round22/ph.json](https://www.techempower.com/benchmarks/results/round22/ph.json)

> "fastapi": [ { "latencyAvg": "15.82ms", "latencyStdev": "10.69ms", "latencyMax": "88.03ms", "totalRequests": 2581403
>
> — [techempower.com/benchmarks/results/round22/ph.json](https://www.techempower.com/benchmarks/results/round22/ph.json)

> "name": "Continuous Benchmarking Run 2025-01-30 18:47:41"
>
> — [techempower.com/benchmarks/results/round23/ph.json](https://www.techempower.com/benchmarks/results/round23/ph.json)

> "robyn": [ { "latencyAvg": "5.61ms", "latencyStdev": "4.03ms", "latencyMax": "48.93ms", "totalRequests": 6659552, "startTime": 1738392655, "endTime": 1738392670 }, { "latencyAvg": "27.67ms", "latencyStdev": "21.27ms", "latencyMax": "225.96ms", "totalRequests": 6695872, "startTime": 1738392672, "endTime": 1738392687 }, { "latencyAvg": "157.26ms", "latencyStdev": "188.54ms", "latencyMax": "1.43s", "…
>
> — [techempower.com/benchmarks/results/round23/ph.json](https://www.techempower.com/benchmarks/results/round23/ph.json)

> "robyn-const": [ { "latencyAvg": "4.39ms", "latencyStdev": "3.41ms", "latencyMax": "67.98ms", "totalRequests": 9140000, "startTime": 1738392341, "endTime": 1738392356 }, { "latencyAvg": "21.67ms", "latencyStdev": "17.09ms", "latencyMax": "179.04ms", "totalRequests": 9205248
>
> — [techempower.com/benchmarks/results/round23/ph.json](https://www.techempower.com/benchmarks/results/round23/ph.json)

> "fastapi": [ { "latencyAvg": "6.51ms", "latencyStdev": "3.80ms", "latencyMax": "30.16ms", "totalRequests": 5029731, "startTime": 1738706755, "endTime": 1738706771 }, { "latencyAvg": "27.37ms", "latencyStdev": "15.07ms", "latencyMax": "108.72ms", "totalRequests": 5075470
>
> — [techempower.com/benchmarks/results/round23/ph.json](https://www.techempower.com/benchmarks/results/round23/ph.json)

> "robyn": [ { "latencyAvg": "477.06us", "latencyStdev": "156.23us", "latencyMax": "1.89ms", "totalRequests": 499225, "startTime": 1738392521, "endTime": 1738392536 }, { "latencyAvg": "404.56us", "latencyStdev": "134.20us", "latencyMax": "1.86ms", "totalRequests": 1174979, "startTime": 1738392538, "endTime": 1738392553 }, { "latencyAvg": "339.98us", "latencyStdev": "133.95us", "latencyMax": "7.36ms"…
>
> — [techempower.com/benchmarks/results/round23/ph.json](https://www.techempower.com/benchmarks/results/round23/ph.json)

> "fastapi": [ { "latencyAvg": "749.87us", "latencyStdev": "219.41us", "latencyMax": "1.96ms", "totalRequests": 319065, "startTime": 1738706256, "endTime": 1738706271 }, { "latencyAvg": "840.88us", "latencyStdev": "263.26us", "latencyMax": "2.01ms", "totalRequests": 567986, "startTime": 1738706273, "endTime": 1738706288 }, { "latencyAvg": "717.93us", "latencyStdev": "269.53us", "latencyMax": "2.75ms…
>
> — [techempower.com/benchmarks/results/round23/ph.json](https://www.techempower.com/benchmarks/results/round23/ph.json)

> "uvicorn": [ { "latencyAvg": "2.33ms", "latencyStdev": "2.06ms", "latencyMax": "60.06ms", "totalRequests": 15152002, "startTime": 1738304292, "endTime": 1738304307 }, { "latencyAvg": "9.43ms", "latencyStdev": "5.76ms", "latencyMax": "71.11ms", "totalRequests": 15215170
>
> — [techempower.com/benchmarks/results/round23/ph.json](https://www.techempower.com/benchmarks/results/round23/ph.json)

> robyn==0.37.0
>
> — [github.com/TechEmpower/FrameworkBenchmarks/blob/625684fcc442767af01…](https://github.com/TechEmpower/FrameworkBenchmarks/blob/625684fcc442767af013de2dfd1fc90dd73f1744/frameworks/Python/robyn/requirements.txt)

> robyn==0.62.0
>
> — [github.com/TechEmpower/FrameworkBenchmarks/blob/523534bb61450e3522d…](https://github.com/TechEmpower/FrameworkBenchmarks/blob/523534bb61450e3522d775a749ad060753e26e3a/frameworks/Python/robyn/requirements.txt)

> fastapi==0.109.1
>
> — [github.com/TechEmpower/FrameworkBenchmarks/blob/523534bb61450e3522d…](https://github.com/TechEmpower/FrameworkBenchmarks/blob/523534bb61450e3522d775a749ad060753e26e3a/frameworks/Python/fastapi/requirements.txt)

> CMD gunicorn app:app -k uvicorn.workers.UvicornWorker -c fastapi_conf.py
>
> — [github.com/TechEmpower/FrameworkBenchmarks/blob/523534bb61450e3522d…](https://github.com/TechEmpower/FrameworkBenchmarks/blob/523534bb61450e3522d775a749ad060753e26e3a/frameworks/Python/fastapi/fastapi.dockerfile)

</details>
