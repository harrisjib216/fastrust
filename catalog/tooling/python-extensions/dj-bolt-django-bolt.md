# Django-Bolt (Rust HTTP server and router for Django APIs)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust (PyO3, Actix-based server) with a Django-facing Python API` · `MIT` · 🟢 active

> Rust-served API layer for Django that handles small JSON routes 2.8x faster than Litestar and 5.8x faster than FastAPI per process, about 2.2x on database routes.

| | |
|---|---|
| **Beats** | FastAPI and Litestar on uvicorn, one process each |
| **Claimed result** | Requests/s, Django-Bolt vs Litestar vs FastAPI, 1 process: 1 KB JSON 43,541 / 15,477 / 7,517 (2.8× Litestar, 5.8× FastAPI); 10 rows from PostgreSQL 2,881 / 1,321 / 1,237 (2.2× and 2.3×); 20 articles page 301 / 204 / 197 |
| **Workload** | Seven API routes (JSON responses, PostgreSQL queries, JWT auth) served by one process each, loaded by bombardier with 100 connections |
| **Metric** | Requests per second (median of two starts) |
| **Hardware** | AMD Ryzen 5 5600G (6 cores, 12 threads), 16 GB RAM |
| **OS** | Linux |
| **Toolchain** | Python 3.14 |
| **Measured** | 2026-08-30 |
| **Last commit** | 2026-11-29 |
| **Platforms** | CPython 3.12+ wheels; Django 5.2+ |
| **Install** | pip install django-bolt |
| **Links** | [repository](https://github.com/dj-bolt/django-bolt) · [documentation](https://bolt.farhana.li/) · [benchmark](https://bolt.farhana.li/benchmarks/#against-litestar-and-fastapi) |

## Verdict

In a seven-route harness with each framework alone in Docker on the same Ryzen 5 5600G, Django-Bolt serves a 1 KB JSON route at 43,541 req/s against Litestar's 15,477 and FastAPI's 7,517 (2.8x and 5.8x), and 10 rows from PostgreSQL at 2,881 against 1,321 and 1,237. The page states its conditions plainly: the database routes also compare Django ORM with psycopg against SQLAlchemy with asyncpg, FastAPI encodes with Pydantic while the other two use msgspec, and the load generator shares the machine. Heavier routes narrow the gap (20 articles: 301 vs 204 vs 197 req/s).

**Why tier B:** First-party; machine, Python 3.14, method and reproduction commands are published, but framework versions are not listed on the page. Two outside runs with published harnesses and versions, one by a user of the frameworks and one by a competing framework's author, measure the same JSON and database routes against FastAPI and Litestar and find a smaller lead over Litestar.

## Use it when

- Building JSON APIs on an existing Django project where you would otherwise add DRF, Ninja or a separate FastAPI service

## Skip it when

- You need the full Django middleware stack on every route (5,996 req/s with it on)
- You need API stability: 0.x minor releases can break APIs

## How it is fast

HTTP parsing, routing, JWT checks and static files run in Rust, responses are encoded with msgspec, and Django middleware is skipped unless enabled, so Python runs only the handler.

## What it costs

- Own server (runbolt) instead of gunicorn/uvicorn

## Problems with the evidence

- Database rows compare different ORM and driver stacks
- Load generator runs on the same machine
- Two outside runs: an August 2026 run by Huy Nguyen (who later contributed one django-bolt commit; MacBook M2 Pro, each framework alone in Docker with 1 CPU and 750 MB, bombardier, median of 5 container starts, Django-Bolt 0.10.0 against FastAPI 0.141.1 and Litestar 2.24.0 on uvicorn) had Bolt at 38,576 req/s on 1 KB JSON against 31,284 and 13,845 (1.2x Litestar, 2.8x FastAPI) and 1,986 on the 10-read database route against 1,039 and 984 (about 1.9x), but behind Litestar on 10 KB JSON (19,089 against 24,547) and on 20 paginated articles (208 against 246 and 224); a November 2026 run by the author of the competing jero framework (one pinned core of an EC2 c9g.2xlarge, wrk, best of 3, Litestar and FastAPI on the peregrine server, Bolt querying with raw fastpg instead of the Django ORM) had Bolt at 91.7k req/s on a small JSON route against 50.2k and 31.5k (1.8x and 2.9x) and 37.1k on a database route against 21.6k and 14.0k (ratios derived from page data).

## Evidence

<details>
<summary>30 quotes from the sources, checked 2026-12-10</summary>

> | 1 KB JSON, 1 process, against Litestar | 2.8× | | 1 KB JSON, 1 process, against FastAPI | 5.8× | | 10 rows from PostgreSQL, 1 process, against Litestar and FastAPI | 2.2× and 2.3× |
>
> — [github.com/dj-bolt/django-bolt/blob/f42ed9e45250bf4de31aa117683aed0…](https://github.com/dj-bolt/django-bolt/blob/f42ed9e45250bf4de31aa117683aed0558c3991e/README.md)

> Measured on an AMD Ryzen 5 5600G with bombardier.
>
> — [github.com/dj-bolt/django-bolt/blob/f42ed9e45250bf4de31aa117683aed0…](https://github.com/dj-bolt/django-bolt/blob/f42ed9e45250bf4de31aa117683aed0558c3991e/README.md)

> /json-1k   1 KB JSON response   43,541   15,477   7,517
>
> — [bolt.farhana.li/benchmarks/](https://bolt.farhana.li/benchmarks/)

> /db   10 rows from PostgreSQL   2,881   1,321   1,237
>
> — [bolt.farhana.li/benchmarks/](https://bolt.farhana.li/benchmarks/)

> /articles   20 articles with author and tags, one page   301   204   197
>
> — [bolt.farhana.li/benchmarks/](https://bolt.farhana.li/benchmarks/)

> Django-Bolt uses the Django ORM with psycopg 3 on a bounded thread pool.
>
> — [bolt.farhana.li/benchmarks/](https://bolt.farhana.li/benchmarks/)

> Django-Bolt and Litestar encode with msgspec. FastAPI encodes with Pydantic.
>
> — [bolt.farhana.li/benchmarks/](https://bolt.farhana.li/benchmarks/)

> AMD Ryzen 5 5600G (6 cores, 12 threads), 16 GB RAM, Linux
>
> — [bolt.farhana.li/benchmarks/](https://bolt.farhana.li/benchmarks/)

> All of settings.MIDDLEWARE , and the messages framework   5,996
>
> — [bolt.farhana.li/benchmarks/](https://bolt.farhana.li/benchmarks/)

> **Hardware:** MacBook M2 Pro, 32GB RAM
>
> — [raw.githubusercontent.com/huynguyengl99/python-api-frameworks-bench…](https://raw.githubusercontent.com/huynguyengl99/python-api-frameworks-benchmark/4daea14765c77be9201001b98fc1103a02c44984/README.md)

> | **[Django Bolt](https://github.com/dj-bolt/django-bolt)** | 0.10.0 | msgspec 0.21.1 | Django ORM + psycopg 3 |
>
> — [raw.githubusercontent.com/huynguyengl99/python-api-frameworks-bench…](https://raw.githubusercontent.com/huynguyengl99/python-api-frameworks-benchmark/4daea14765c77be9201001b98fc1103a02c44984/README.md)

> | **[FastAPI](https://github.com/fastapi/fastapi)** | 0.141.1 | Pydantic 2.13.4 | SQLAlchemy 2.0.51 + asyncpg |
>
> — [raw.githubusercontent.com/huynguyengl99/python-api-frameworks-bench…](https://raw.githubusercontent.com/huynguyengl99/python-api-frameworks-benchmark/4daea14765c77be9201001b98fc1103a02c44984/README.md)

> | **[Litestar](https://github.com/litestar-org/litestar)** | 2.24.0 | msgspec 0.21.1 | SQLAlchemy 2.0.51 + asyncpg |
>
> — [raw.githubusercontent.com/huynguyengl99/python-api-frameworks-bench…](https://raw.githubusercontent.com/huynguyengl99/python-api-frameworks-benchmark/4daea14765c77be9201001b98fc1103a02c44984/README.md)

> four fresh starts on `/json-10k` gave 42,824 / 20,426 / 43,194 / 14,312 RPS
>
> — [raw.githubusercontent.com/huynguyengl99/python-api-frameworks-bench…](https://raw.githubusercontent.com/huynguyengl99/python-api-frameworks-benchmark/4daea14765c77be9201001b98fc1103a02c44984/README.md)

> **Date:** 2026-08-09 22:17:21
>
> — [raw.githubusercontent.com/huynguyengl99/python-api-frameworks-bench…](https://raw.githubusercontent.com/huynguyengl99/python-api-frameworks-benchmark/4daea14765c77be9201001b98fc1103a02c44984/BENCHMARK_RESULTS.md)

> **Mode:** Docker (with resource limits: 750MB RAM, 1 CPU)
>
> — [raw.githubusercontent.com/huynguyengl99/python-api-frameworks-bench…](https://raw.githubusercontent.com/huynguyengl99/python-api-frameworks-benchmark/4daea14765c77be9201001b98fc1103a02c44984/BENCHMARK_RESULTS.md)

> | Framework | /json-1k | /json-10k | /db | /articles?page=1&page_size=20 | /articles/1 | /auth/me | /auth/articles?page=1&page_size=20 |
>
> — [raw.githubusercontent.com/huynguyengl99/python-api-frameworks-bench…](https://raw.githubusercontent.com/huynguyengl99/python-api-frameworks-benchmark/4daea14765c77be9201001b98fc1103a02c44984/BENCHMARK_RESULTS.md)

> | fastapi-uvicorn | 13,845 | 2,641 | 984 | 224 | 428 | 820 | 193 |
>
> — [raw.githubusercontent.com/huynguyengl99/python-api-frameworks-bench…](https://raw.githubusercontent.com/huynguyengl99/python-api-frameworks-benchmark/4daea14765c77be9201001b98fc1103a02c44984/BENCHMARK_RESULTS.md)

> | litestar-uvicorn | 31,284 | 24,547 | 1,039 | 246 | 443 | 976 | 193 |
>
> — [raw.githubusercontent.com/huynguyengl99/python-api-frameworks-bench…](https://raw.githubusercontent.com/huynguyengl99/python-api-frameworks-benchmark/4daea14765c77be9201001b98fc1103a02c44984/BENCHMARK_RESULTS.md)

> | bolt | 38,576 | 19,089 | 1,986 | 208 | 432 | 3,024 | 196 |
>
> — [raw.githubusercontent.com/huynguyengl99/python-api-frameworks-bench…](https://raw.githubusercontent.com/huynguyengl99/python-api-frameworks-benchmark/4daea14765c77be9201001b98fc1103a02c44984/BENCHMARK_RESULTS.md)

> | **EC2 instance type** | c9g.2xlarge |
>
> — [raw.githubusercontent.com/RogerThomas/api-benchmarks/40e45bf50e868d…](https://raw.githubusercontent.com/RogerThomas/api-benchmarks/40e45bf50e868d09db18fdf3d4aa6622e4e7cda3/reports/20261130T122942/report.md)

> | **Created** | 2026-11-30 12:31:12 UTC |
>
> — [raw.githubusercontent.com/RogerThomas/api-benchmarks/40e45bf50e868d…](https://raw.githubusercontent.com/RogerThomas/api-benchmarks/40e45bf50e868d09db18fdf3d4aa6622e4e7cda3/reports/20261130T122942/report.md)

> | django-bolt | ~91.7k | x0.92 | 1.39ms |
>
> — [raw.githubusercontent.com/RogerThomas/api-benchmarks/40e45bf50e868d…](https://raw.githubusercontent.com/RogerThomas/api-benchmarks/40e45bf50e868d09db18fdf3d4aa6622e4e7cda3/reports/20261130T122942/report.md)

> | litestar | ~50.2k | x0.50 | 2.53ms |
>
> — [raw.githubusercontent.com/RogerThomas/api-benchmarks/40e45bf50e868d…](https://raw.githubusercontent.com/RogerThomas/api-benchmarks/40e45bf50e868d09db18fdf3d4aa6622e4e7cda3/reports/20261130T122942/report.md)

> | fastapi | ~31.5k | x0.32 | 4.04ms |
>
> — [raw.githubusercontent.com/RogerThomas/api-benchmarks/40e45bf50e868d…](https://raw.githubusercontent.com/RogerThomas/api-benchmarks/40e45bf50e868d09db18fdf3d4aa6622e4e7cda3/reports/20261130T122942/report.md)

> | django-bolt | ~37.1k | x0.79 | 3.45ms |
>
> — [raw.githubusercontent.com/RogerThomas/api-benchmarks/40e45bf50e868d…](https://raw.githubusercontent.com/RogerThomas/api-benchmarks/40e45bf50e868d09db18fdf3d4aa6622e4e7cda3/reports/20261130T122942/report.md)

> | litestar | ~21.6k | x0.46 | 5.93ms |
>
> — [raw.githubusercontent.com/RogerThomas/api-benchmarks/40e45bf50e868d…](https://raw.githubusercontent.com/RogerThomas/api-benchmarks/40e45bf50e868d09db18fdf3d4aa6622e4e7cda3/reports/20261130T122942/report.md)

> | fastapi | ~14.0k | x0.30 | 9.15ms |
>
> — [raw.githubusercontent.com/RogerThomas/api-benchmarks/40e45bf50e868d…](https://raw.githubusercontent.com/RogerThomas/api-benchmarks/40e45bf50e868d09db18fdf3d4aa6622e4e7cda3/reports/20261130T122942/report.md)

> > **Disclosure**: I'm also the author of [jero](https://pypi.org/project/jero/), one of > the frameworks benchmarked here
>
> — [raw.githubusercontent.com/RogerThomas/api-benchmarks/40e45bf50e868d…](https://raw.githubusercontent.com/RogerThomas/api-benchmarks/40e45bf50e868d09db18fdf3d4aa6622e4e7cda3/README.md)

> Django Bolt queries the shared `users` table with raw fastpg
>
> — [raw.githubusercontent.com/RogerThomas/api-benchmarks/40e45bf50e868d…](https://raw.githubusercontent.com/RogerThomas/api-benchmarks/40e45bf50e868d09db18fdf3d4aa6622e4e7cda3/README.md)

</details>
