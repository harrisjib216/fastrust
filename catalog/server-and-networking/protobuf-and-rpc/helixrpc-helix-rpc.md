# Helix RPC (multi-protocol RPC framework with Go, Rust and Python runtimes, against FastAPI)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Protocol Buffers and RPC](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · No open-source license · `Go (benchmarked runtime), with Rust (helix-rt), Python, Java, C++ and Node runtimes` · `MIT` · 🟡 stale

> Multi-protocol RPC framework whose 16.8x-over-FastAPI claim benchmarks its Go runtime against one Uvicorn worker; the Rust crate is never measured.

| | |
|---|---|
| **Beats** | FastAPI on Uvicorn, the usual Python JSON REST stack, and Go net/http as a grpc-gateway stand-in |
| **Claimed result** | autocannon, 100 connections, 10 seconds, GET /v1/users/42: FastAPI + Uvicorn 7,811 req/s (12.3 ms avg latency); Go net/http 133,545 (17.1×); Helix RPC (Go runtime) 130,993 (16.8×, 0.10 ms) |
| **Workload** | A no-op JSON REST route returning a constant user profile, load-tested over loopback with autocannon at 100 concurrent connections for 10 seconds |
| **Metric** | requests per second (average) and latency |
| **Toolchain** | Uvicorn 0.50, Python 3.14 (single worker); Go runtime via go run |
| **Last commit** | 2026-07-12 |
| **Platforms** | Go module, Rust crate helix-rt, Python package helix-rt |
| **Install** | cargo add helix-rt / pip install helix-rt / go install .../helix-gen |
| **Links** | [repository](https://github.com/helixrpc/helix-rpc) · [benchmark](https://github.com/helixrpc/helix-rpc/blob/da774187c5d8bbe14fd2f03b4d74ee0227f1113e/docs/benchmarks.md) |

## Verdict

The 16.8x-over-FastAPI figure (130,993 vs 7,811 req/s) is the project's Go runtime, started with go run, not its Rust crate (helix-rt) or its Python package, which is plain setuptools Python. Against that, FastAPI runs as a single Uvicorn worker with a synchronous handler, so the comparison is one Python worker against a multi-core Go server; the Go result is within 2% of bare net/http, which is what any Go server would show. Nothing in the benchmark exercises Rust.

**Why tier C:** First-party; the script, server sources and raw autocannon output are in the repository, but no machine is stated and the measured server is the Go runtime.

## Skip it when

- You want evidence for the Rust or Python runtimes: none is published

## How it is fast

The measured server is compiled Go handling a no-op route on all cores; FastAPI runs Python routing, Pydantic validation and a threadpool hop for a sync handler on one worker. No Rust code is on the measured path.

## What it costs

- Early 0.1.0 runtimes across many languages

## Problems with the evidence

- Benchmarked server is the Go runtime
- FastAPI was a single Uvicorn worker with a synchronous route
- No-op handler over loopback; no hardware stated

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> - **16.8× faster than FastAPI** (130,993 req/sec vs 7,811 req/sec)
>
> — [github.com/helixrpc/helix-rpc/blob/da774187c5d8bbe14fd2f03b4d74ee02…](https://github.com/helixrpc/helix-rpc/blob/da774187c5d8bbe14fd2f03b4d74ee0227f1113e/README.md)

> | **FastAPI + Uvicorn (Python)** | 7,811 | 1.0× (baseline) | | **Go net/http** *(gRPC-Gateway model)* | 133,545 | **17.1×** | | **Helix RPC (Go runtime)** | 130,993 | **16.8×** |
>
> — [github.com/helixrpc/helix-rpc/blob/da774187c5d8bbe14fd2f03b4d74ee02…](https://github.com/helixrpc/helix-rpc/blob/da774187c5d8bbe14fd2f03b4d74ee0227f1113e/docs/benchmarks.md)

> | **FastAPI + Uvicorn (Python)** | 12 ms | 17 ms | 12.3 ms |
>
> — [github.com/helixrpc/helix-rpc/blob/da774187c5d8bbe14fd2f03b4d74ee02…](https://github.com/helixrpc/helix-rpc/blob/da774187c5d8bbe14fd2f03b4d74ee0227f1113e/docs/benchmarks.md)

> | **Helix RPC (Go runtime)** | 0 ms | 1 ms | **0.10 ms** |
>
> — [github.com/helixrpc/helix-rpc/blob/da774187c5d8bbe14fd2f03b4d74ee02…](https://github.com/helixrpc/helix-rpc/blob/da774187c5d8bbe14fd2f03b4d74ee0227f1113e/docs/benchmarks.md)

> | **FastAPI server** | Uvicorn 0.50, Python 3.14, single worker |
>
> — [github.com/helixrpc/helix-rpc/blob/da774187c5d8bbe14fd2f03b4d74ee02…](https://github.com/helixrpc/helix-rpc/blob/da774187c5d8bbe14fd2f03b4d74ee0227f1113e/docs/benchmarks.md)

> | **Endpoint** | `GET /v1/users/42` → JSON response |
>
> — [github.com/helixrpc/helix-rpc/blob/da774187c5d8bbe14fd2f03b4d74ee02…](https://github.com/helixrpc/helix-rpc/blob/da774187c5d8bbe14fd2f03b4d74ee0227f1113e/docs/benchmarks.md)

> All benchmarks were run locally with **100 concurrent connections over 10 seconds**
>
> — [github.com/helixrpc/helix-rpc/blob/da774187c5d8bbe14fd2f03b4d74ee02…](https://github.com/helixrpc/helix-rpc/blob/da774187c5d8bbe14fd2f03b4d74ee0227f1113e/docs/benchmarks.md)

> go run -tags=dynamicgo helix_server.go > helix.log 2>&1 &
>
> — [github.com/helixrpc/helix-rpc/blob/da774187c5d8bbe14fd2f03b4d74ee02…](https://github.com/helixrpc/helix-rpc/blob/da774187c5d8bbe14fd2f03b4d74ee0227f1113e/benchmarks/run_benchmarks.sh)

> def get_user_profile(user_id: int):
>
> — [github.com/helixrpc/helix-rpc/blob/da774187c5d8bbe14fd2f03b4d74ee02…](https://github.com/helixrpc/helix-rpc/blob/da774187c5d8bbe14fd2f03b4d74ee0227f1113e/benchmarks/fastapi_server.py)

> build-backend = "setuptools.build_meta"
>
> — [github.com/helixrpc/helix-rpc/blob/da774187c5d8bbe14fd2f03b4d74ee02…](https://github.com/helixrpc/helix-rpc/blob/da774187c5d8bbe14fd2f03b4d74ee0227f1113e/runtimes/python/pyproject.toml)

</details>
