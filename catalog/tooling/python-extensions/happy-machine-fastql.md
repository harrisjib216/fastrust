# FastQL (fastqlapi, Rust GraphQL front end for Python model servers)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Python package that starts an actix-web GraphQL server in Rust in front of Python model code, claimed to be about 2x faster than FastAPI with Ariadne, with no numbers published.

| | |
|---|---|
| **Beats** | A FastAPI + Ariadne GraphQL server in Python with the same schema |
| **Claimed result** | about a 2x speed up across the example schema vs a FastAPI/Ariadne Python GraphQL server with identical schema |
| **Workload** | GraphQL queries against a flat example schema whose resolver calls Python model code over ZeroMQ |
| **Metric** | unspecified (request throughput or latency) |
| **Last commit** | 2023-01-24 |
| **Platforms** | Python 3.7+ on Linux, macOS (including Apple Silicon) and Windows |
| **Install** | pip install fastqlapi |
| **Links** | [repository](https://github.com/happy-machine/FastQL) · [benchmark](https://github.com/happy-machine/FastQL/blob/eef8a82cd5a04513da0d2b0d06a3e4c0178669a8/README.md) |

## Verdict

The only evidence is the README's "about a 2x speed up" over a FastAPI/Ariadne server on its example schema, with no numbers, hardware or harness. For its stated use, serving diffusion models, inference time dominates request time, so the gain applies only to the GraphQL layer; the project is a self-described prototype with no commits since January 2023.

**Why tier D:** A single directional multiplier from the authors; no measurements, setup or benchmark code are published.

## Use it when

- Quick prototypes exposing a single-query, flat GraphQL schema around a Python model

## Skip it when

- Production use: the README calls it a prototype, without auth, nested types or mutations
- Model inference dominates request time, as it does for diffusion models: a faster API layer changes little

## How it is fast

The HTTP and GraphQL handling run in a Rust actix-web process (shipped as a PyO3 extension); only the resolver's model call crosses over to Python, via ZeroMQ.

## What it costs

- Only flat schemas and a single query are supported

## Problems with the evidence

- No figures, hardware or benchmark code behind the 2x
- Unmaintained since January 2023

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> We've observed about a **2x speed up** across the example schema vs a FastAPI/Ariadne Python GraphQL server with identical schema. This is because although the model code is in Python, the API is actually a Rust process running
>
> — [github.com/happy-machine/FastQL/blob/eef8a82cd5a04513da0d2b0d06a3e4…](https://github.com/happy-machine/FastQL/blob/eef8a82cd5a04513da0d2b0d06a3e4c0178669a8/README.md)

> This is currently a prototype and should not be used in production.
>
> — [github.com/happy-machine/FastQL/blob/eef8a82cd5a04513da0d2b0d06a3e4…](https://github.com/happy-machine/FastQL/blob/eef8a82cd5a04513da0d2b0d06a3e4c0178669a8/README.md)

> Can only create flat / non-nested schema and currently only a single query
>
> — [github.com/happy-machine/FastQL/blob/eef8a82cd5a04513da0d2b0d06a3e4…](https://github.com/happy-machine/FastQL/blob/eef8a82cd5a04513da0d2b0d06a3e4c0178669a8/README.md)

</details>
