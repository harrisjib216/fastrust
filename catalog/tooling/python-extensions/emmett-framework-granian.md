# Granian (Python HTTP server for ASGI, WSGI and RSGI apps)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust core (hyper and Tokio, through PyO3) with a Python command line and API` · `BSD-3-Clause` · 🟢 active

> Rust HTTP server for Python web apps; 2.5x Uvicorn and 13.7x Gunicorn on small responses in its own benchmark, 1.2x-1.4x Uvicorn in TechEmpower.

| | |
|---|---|
| **Beats** | Uvicorn (with httptools or h11) for ASGI apps and Gunicorn (gthread or gevent workers) for WSGI apps, at their latest versions in August 2026; in TechEmpower Round 23, a raw ASGI app on Uvicorn |
| **Claimed result** | Granian's vs page (one worker each): ASGI 10 KB GET 125539 RPS vs Uvicorn httptools 51051, Uvicorn h11 14501 and Gunicorn ASGI 34532; ASGI echo 63181 vs 50665; WSGI 10 KB GET 125824 vs Gunicorn gthread 9175 and gevent 11762; with 10 ms of simulated I/O 45859 vs 43903; websockets at 32 clients 338230 vs Gunicorn ASGI 378446 messages/s. Ratios: 2.5x, 8.7x and 3.6x for ASGI GET, 1.25x echo, 13.7x and 10.7x WSGI, 1.04x with I/O (derived from page data). TechEmpower Round 23, best 15-second run: granian [asgi] plaintext 20662458 requests vs uvicorn 15215170, JSON 15169387 vs 12752606, single query 3537504 vs 3847690. Per second 1377497 vs 1014345 (1.36x), 1011292 vs 850174 (1.19x), 235834 vs 256513 (0.92x) (derived from page data) |
| **Workload** | Granian's page: oha against one server process, 10 seconds per test after warm-up, a 10 KB static plain-text GET and a 10 KB streamed echo POST, a 50 KB file, responses after 10 ms and 100 ms sleeps, and a websocket broadcast. TechEmpower: the plaintext (pipelined), JSON serialization and single database query tests on its Citrine hardware, all cores. |
| **Metric** | throughput |
| **Hardware** | AMD Ryzen 7 5700X, 16 threads (Granian's page); TechEmpower Citrine environment (Dell R440 servers, Intel Xeon Gold 5120, 10 GbE) for Round 23 |
| **OS** | Gentoo Linux, kernel 6.18.41 (Granian's page) |
| **Toolchain** | Granian 2.8.1 on Python 3.13 with uvloop for every async server; TechEmpower Round 23 at FrameworkBenchmarks commit 523534bb |
| **Measured** | 2026-08-05 |
| **Last commit** | 2026-12-03 |
| **Platforms** | CPython wheels for Linux, macOS and Windows; multi-worker respawn on Linux needs kernel 5.14+ |
| **Install** | pip install granian |
| **Links** | [repository](https://github.com/emmett-framework/granian) · [documentation](https://pypi.org/project/granian/) · [benchmark](https://github.com/emmett-framework/granian/blob/1dea08ec6331c17fbbc6ef6c4a4b92847878fc98/benchmarks/vs.md) |

## Verdict

Granian's README promises stable performance against existing servers, and its benchmark page backs that with large leads on small responses: 2.5x Uvicorn with httptools for a 10 KB ASGI GET and 13.7x Gunicorn's gthread worker for WSGI (derived from page data). TechEmpower's Round 23 confirms a lead over Uvicorn independently, but a smaller one: 1.36x on plaintext and 1.19x on JSON, while Uvicorn was 9% faster on the single-query database test. When the app waits on I/O the servers converge.

**Why tier A:** Granian's comparison is first-party but reproducible: the harness and apps are public, and the CPU, kernel, Python and Granian versions and the run date are stated (third-party server versions are only 'latest at the time'). TechEmpower Round 23 is an independent run of contributed implementations, with raw results published.

## Use it when

- You serve WSGI apps with Gunicorn's thread or gevent workers: Granian's own runs show 10x or more on small responses
- Your ASGI app returns small, CPU-light responses at high request rates, where server overhead is a large share of each request
- You want one server for ASGI, WSGI and HTTP/2 without Gunicorn plus Uvicorn workers

## Skip it when

- Your requests mostly wait on a database or other I/O: with 10 ms waits Granian and Uvicorn were within 5%, and TechEmpower's single-query test had Uvicorn 9% ahead
- You rely on Gunicorn's or Uvicorn's ecosystem of worker classes, hooks and settings, which Granian's options do not mirror

## How it is fast

Granian accepts connections and parses HTTP/1 and HTTP/2 in Rust with hyper on a Tokio runtime, and only crosses into Python to call the application, so request parsing, response writing and keep-alive handling never run in the interpreter. For WSGI it holds the GIL only while the app runs, and its RSGI interface lets an app hand over a response body without ASGI's message dicts.

## What it costs

- A compiled server with its own configuration and worker model; settings tuned for Gunicorn or Uvicorn do not carry over
- Some ASGI extensions and server features differ from Uvicorn's

## Problems with the evidence

- Granian's comparison is run by its author with one worker and one runtime thread per server and the third-party servers at unpinned versions; Gunicorn's gthread worker runs with its default single thread
- The headline rows are 10 KB static responses, close to a best case for moving work out of Python
- TechEmpower's Round 23 is from January 2025 and used older versions of both servers; its implementations are contributed by each project
- Websocket throughput did not favor Granian: at 32 clients Gunicorn's ASGI worker was ahead

## Evidence

<details>
<summary>25 quotes from the sources, checked 2026-12-08</summary>

> - Provide stable [performance](https://github.com/emmett-framework/granian/blob/master/benchmarks/vs.md) when compared to existing alternatives
>
> — [github.com/emmett-framework/granian/blob/1dea08ec6331c17fbbc6ef6c4a…](https://github.com/emmett-framework/granian/blob/1dea08ec6331c17fbbc6ef6c4a4b92847878fc98/README.md)

> Run at: Wed 05 Aug 2026, 16:51 Environment: AMD Ryzen 7 5700X @ Gentoo Linux 6.18.41 (CPUs: 16) Python version: 3.13 Granian version: 2.8.1
>
> — [github.com/emmett-framework/granian/blob/1dea08ec6331c17fbbc6ef6c4a…](https://github.com/emmett-framework/granian/blob/1dea08ec6331c17fbbc6ef6c4a4b92847878fc98/benchmarks/vs.md)

> - Using default configuration, thus:   - 1 worker   - 1 runtime thread
>
> — [github.com/emmett-framework/granian/blob/1dea08ec6331c17fbbc6ef6c4a…](https://github.com/emmett-framework/granian/blob/1dea08ec6331c17fbbc6ef6c4a4b92847878fc98/benchmarks/vs.md)

> All the reported 3rd party servers were installed using the latest available version at the time of the run.
>
> — [github.com/emmett-framework/granian/blob/1dea08ec6331c17fbbc6ef6c4a…](https://github.com/emmett-framework/granian/blob/1dea08ec6331c17fbbc6ef6c4a4b92847878fc98/benchmarks/vs.md)

> | Granian Asgi get 10KB (c128) | 1255606 | 125539 | 1.016ms | 59.463ms |
>
> — [github.com/emmett-framework/granian/blob/1dea08ec6331c17fbbc6ef6c4a…](https://github.com/emmett-framework/granian/blob/1dea08ec6331c17fbbc6ef6c4a4b92847878fc98/benchmarks/vs.md)

> | Granian Asgi echo 10KB (iter) (c128) | 631911 | 63181 | 2.02ms | 42.666ms |
>
> — [github.com/emmett-framework/granian/blob/1dea08ec6331c17fbbc6ef6c4a…](https://github.com/emmett-framework/granian/blob/1dea08ec6331c17fbbc6ef6c4a4b92847878fc98/benchmarks/vs.md)

> | Gunicorn Asgi get 10KB (c128) | 345317 | 34532 | 3.693ms | 190.026ms |
>
> — [github.com/emmett-framework/granian/blob/1dea08ec6331c17fbbc6ef6c4a…](https://github.com/emmett-framework/granian/blob/1dea08ec6331c17fbbc6ef6c4a4b92847878fc98/benchmarks/vs.md)

> | Uvicorn H11 get 10KB (c128) | 144928 | 14501 | 8.791ms | 372.552ms |
>
> — [github.com/emmett-framework/granian/blob/1dea08ec6331c17fbbc6ef6c4a…](https://github.com/emmett-framework/granian/blob/1dea08ec6331c17fbbc6ef6c4a4b92847878fc98/benchmarks/vs.md)

> | Uvicorn Httptools get 10KB (c128) | 510514 | 51051 | 2.499ms | 123.612ms |
>
> — [github.com/emmett-framework/granian/blob/1dea08ec6331c17fbbc6ef6c4a…](https://github.com/emmett-framework/granian/blob/1dea08ec6331c17fbbc6ef6c4a4b92847878fc98/benchmarks/vs.md)

> | Uvicorn Httptools echo 10KB (iter) (c128) | 506707 | 50665 | 2.519ms | 118.067ms |
>
> — [github.com/emmett-framework/granian/blob/1dea08ec6331c17fbbc6ef6c4a…](https://github.com/emmett-framework/granian/blob/1dea08ec6331c17fbbc6ef6c4a4b92847878fc98/benchmarks/vs.md)

> | Granian Wsgi get 10KB (c64) | 1258541 | 125824 | 0.507ms | 25.507ms |
>
> — [github.com/emmett-framework/granian/blob/1dea08ec6331c17fbbc6ef6c4a…](https://github.com/emmett-framework/granian/blob/1dea08ec6331c17fbbc6ef6c4a4b92847878fc98/benchmarks/vs.md)

> | Gunicorn Gthread get 10KB (c64) | 91704 | 9175 | 6.963ms | 39.026ms |
>
> — [github.com/emmett-framework/granian/blob/1dea08ec6331c17fbbc6ef6c4a…](https://github.com/emmett-framework/granian/blob/1dea08ec6331c17fbbc6ef6c4a4b92847878fc98/benchmarks/vs.md)

> | Gunicorn Gevent get 10KB (c64) | 117588 | 11762 | 5.427ms | 352.505ms |
>
> — [github.com/emmett-framework/granian/blob/1dea08ec6331c17fbbc6ef6c4a…](https://github.com/emmett-framework/granian/blob/1dea08ec6331c17fbbc6ef6c4a4b92847878fc98/benchmarks/vs.md)

> | Granian Asgi 10ms (c512) | 458393 | 45859 | 11.079ms | 131.807ms |
>
> — [github.com/emmett-framework/granian/blob/1dea08ec6331c17fbbc6ef6c4a…](https://github.com/emmett-framework/granian/blob/1dea08ec6331c17fbbc6ef6c4a4b92847878fc98/benchmarks/vs.md)

> | Uvicorn Httptools 10ms (c512) | 438800 | 43903 | 11.606ms | 117.455ms |
>
> — [github.com/emmett-framework/granian/blob/1dea08ec6331c17fbbc6ef6c4a…](https://github.com/emmett-framework/granian/blob/1dea08ec6331c17fbbc6ef6c4a4b92847878fc98/benchmarks/vs.md)

> | 32 | Granian Asgi | 3548805 | 327981 | 338230 | | 32 | Gunicorn Asgi | 3802710 | 366978 | 378446 |
>
> — [github.com/emmett-framework/granian/blob/1dea08ec6331c17fbbc6ef6c4a…](https://github.com/emmett-framework/granian/blob/1dea08ec6331c17fbbc6ef6c4a4b92847878fc98/benchmarks/vs.md)

> 'gunicorn_gthread': 'gunicorn --workers {procs} --http-protocols h{http} -k gthread app.wsgi:app',
>
> — [github.com/emmett-framework/granian/blob/1dea08ec6331c17fbbc6ef6c4a…](https://github.com/emmett-framework/granian/blob/1dea08ec6331c17fbbc6ef6c4a4b92847878fc98/benchmarks/benchmarks.py)

> "name": "Continuous Benchmarking Run 2025-01-30 18:47:41"
>
> — [techempower.com/benchmarks/results/round23/ph.json](https://www.techempower.com/benchmarks/results/round23/ph.json)

> "granian": [ { "latencyAvg": "1.90ms", "latencyStdev": "1.07ms", "latencyMax": "11.46ms", "totalRequests": 16812586, "startTime": 1738660370, "endTime": 1738660385 }, { "latencyAvg": "7.17ms", "latencyStdev": "4.27ms", "latencyMax": "40.84ms", "totalRequests": 20662458
>
> — [techempower.com/benchmarks/results/round23/ph.json](https://www.techempower.com/benchmarks/results/round23/ph.json)

> "uvicorn": [ { "latencyAvg": "2.33ms", "latencyStdev": "2.06ms", "latencyMax": "60.06ms", "totalRequests": 15152002, "startTime": 1738304292, "endTime": 1738304307 }, { "latencyAvg": "9.43ms", "latencyStdev": "5.76ms", "latencyMax": "71.11ms", "totalRequests": 15215170
>
> — [techempower.com/benchmarks/results/round23/ph.json](https://www.techempower.com/benchmarks/results/round23/ph.json)

> "granian": [ { "latencyAvg": "1.09ms", "latencyStdev": "202.52us", "latencyMax": "1.90ms", "totalRequests": 219571, "startTime": 1738659871, "endTime": 1738659886 }, { "latencyAvg": "1.11ms", "latencyStdev": "230.83us", "latencyMax": "2.22ms", "totalRequests": 430635, "startTime": 1738659888, "endTime": 1738659903 }, { "latencyAvg": "0.85ms", "latencyStdev": "296.09us", "latencyMax": "2.37ms", "to…
>
> — [techempower.com/benchmarks/results/round23/ph.json](https://www.techempower.com/benchmarks/results/round23/ph.json)

> "uvicorn": [ { "latencyAvg": "593.09us", "latencyStdev": "175.09us", "latencyMax": "1.51ms", "totalRequests": 402012, "startTime": 1738304043, "endTime": 1738304058 }, { "latencyAvg": "657.58us", "latencyStdev": "227.24us", "latencyMax": "1.68ms", "totalRequests": 726475, "startTime": 1738304060, "endTime": 1738304075 }, { "latencyAvg": "563.79us", "latencyStdev": "232.68us", "latencyMax": "2.01ms…
>
> — [techempower.com/benchmarks/results/round23/ph.json](https://www.techempower.com/benchmarks/results/round23/ph.json)

> "granian": [ { "latencyAvg": "2.68ms", "latencyStdev": "370.22us", "latencyMax": "4.89ms", "totalRequests": 89495, "startTime": 1738659738, "endTime": 1738659753 }, { "latencyAvg": "3.09ms", "latencyStdev": "569.97us", "latencyMax": "8.97ms", "totalRequests": 154931, "startTime": 1738659755, "endTime": 1738659770 }, { "latencyAvg": "3.35ms", "latencyStdev": "0.94ms", "latencyMax": "30.79ms", "tota…
>
> — [techempower.com/benchmarks/results/round23/ph.json](https://www.techempower.com/benchmarks/results/round23/ph.json)

> "uvicorn": [ { "latencyAvg": "86.19ms", "latencyStdev": "595.37ms", "latencyMax": "6.46s", "totalRequests": 106700, "startTime": 1738303909, "endTime": 1738303924 }, { "latencyAvg": "2.43ms", "latencyStdev": "469.28us", "latencyMax": "15.16ms", "totalRequests": 197337, "startTime": 1738303926, "endTime": 1738303942 }, { "latencyAvg": "2.32ms", "latencyStdev": "534.02us", "latencyMax": "17.21ms", "…
>
> — [techempower.com/benchmarks/results/round23/ph.json](https://www.techempower.com/benchmarks/results/round23/ph.json)

> "display_name": "granian [asgi]"
>
> — [github.com/TechEmpower/FrameworkBenchmarks/blob/523534bb61450e3522d…](https://github.com/TechEmpower/FrameworkBenchmarks/blob/523534bb61450e3522d775a749ad060753e26e3a/frameworks/Python/granian/benchmark_config.json)

</details>
