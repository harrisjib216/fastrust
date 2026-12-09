# Django-Bolt (Rust HTTP server and router for Django APIs)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PyO3, Actix-based server) with a Django-facing Python API` · `MIT` · 🟢 active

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

**Why tier C:** First-party; machine, Python 3.14, method and reproduction commands are published, but framework versions are not listed on the page.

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

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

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

</details>
