# Monty (Pydantic's sandboxed Python interpreter in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Virtual machine monitors and container runtimes](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT (the monty crate on crates.io is MIT AND Python-2.0.1)` · 🟢 active

> Pydantic's Rust Python-subset sandbox: 0.8 ms to a new pooled sandbox vs 195 ms for a Docker container start, but slower than plain exec() and not full Python.

| | |
|---|---|
| **Beats** | A Docker container per run (docker run --rm python:3.14-alpine on Docker Desktop 29.6.2, macOS), CPython 3.14.7 compiled to WASI under wasmtime 48.0.0, a Daytona sandbox, and unsandboxed CPython exec() or a subprocess |
| **Claimed result** | New sandbox, time to a fresh sandbox and the result of 1 + 1: OSS Monty from an open pool 0.8 ms (median 0.77 ms over 20 runs), with a new pool 5 ms; WASI / wasmtime with precompiled CPython 16 ms; Docker container start 195 ms; existing Daytona sandbox 1500 ms; unsandboxed exec() about 0.1 ms and a subprocess about 30 ms. Ten REPL commands in an existing sandbox: Monty 0.4 ms vs 180 ms WASI, 700 ms Docker and 400 ms Daytona; ten exec calls into one namespace take 0.3 ms. Docker container start 244x slower than a pooled Monty sandbox and 39x slower than a new Monty pool; exec() 8x faster than a pooled Monty sandbox (derived from page data). The February 2026 launch article listed Monty 0.004ms vs Docker 195ms |
| **Workload** | Run 1 + 1 in a fresh sandbox (new sandbox), then ten REPL commands building a list of orders, a function, comprehensions, json and an f-string report (agent run). Monty keeps one session per checkout; the stateless baselines replay commands 1 to n for command n. |
| **Metric** | time to a new sandbox; time for ten commands |
| **Hardware** | Apple M3 Max, 96 GB |
| **OS** | macOS 26.5.2 |
| **Toolchain** | CPython 3.14.7 as the driver; pydantic-monty 1.0.0b3 (pooled checkout) and 0.0.21 (new pool) with a release build of the monty worker; Docker Desktop 29.6.2 with python:3.14-alpine; wasmtime 48.0.0 Python package; daytona SDK 0.207.0 |
| **Measured** | 2026-09-03 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux, macOS and Windows hosts; Python, JavaScript/TypeScript and Rust packages; runs a subset of Python 3 |
| **Install** | pip install pydantic-monty, npm install @pydantic/monty, or cargo add monty-pool (1.7.0) |
| **Links** | [repository](https://github.com/pydantic/monty) · [documentation](https://pydantic.dev/docs/monty/) · [benchmark](https://github.com/pydantic/monty/blob/9e91297aeee5334381aff49d917a94a3169741ab/docs/alternatives.md) |

## Verdict

Against other sandboxes the claim holds on Pydantic's numbers: a new Monty sandbox in 0.8 ms against 195 ms for a Docker container start, 16 ms for WASI CPython and 1500 ms for a Daytona sandbox. But the 0.8 ms is a checkout from a pool whose worker process already exists (a new pool is 5 ms), Monty runs only a subset of Python, and it is still about 8x slower to start than an unsandboxed exec() at about 0.1 ms (derived from page data). The launch article's 0.004ms start predates the move to worker subprocesses.

**Why tier A:** First-party, but the measuring script (scripts/startup_performance.py) is in the repository, and the page states the machine, OS, CPython, package and baseline versions and the exact commands timed. Most rows are a single sample; the OSS Monty row is a median of 20. No independent measurement found.

## Use it when

- An agent runs short model-written Python snippets that call your tools, and a container or remote sandbox per call costs hundreds of milliseconds to seconds
- You want to pause code at a host call and resume it later or elsewhere: Monty serializes the paused interpreter to a few kilobytes
- The snippets fit Monty's subset: no third-party libraries and a limited standard library

## Skip it when

- The code needs numpy, pandas or any third-party package, or full CPython semantics: use a container, WASI CPython or a microVM
- The code is trusted: exec() starts in about 0.1 ms and runs ten commands in 0.3 ms against Monty's 0.4 ms
- You need a kernel or VM boundary against escapes: an escape from OSS Monty reaches a worker process on the application host with the application's privileges

## How it is fast

Monty does not start an operating-system sandbox per run. It is a Python interpreter written in Rust, with no filesystem, network or environment access except what the host passes in, running in a pool of worker subprocesses the application starts once. A new sandbox is a fresh REPL session on a worker that already exists, one message each way, and the session keeps its state between commands, so nothing is replayed; the baselines start a container, a WASI module, a remote VM or a CPython process for each run.

## What it costs

- A subset of Python: classes cannot subclass built-in types or exceptions, limited standard library, no third-party libraries
- Isolation is the interpreter's own checks plus a separate process, not a kernel or hardware boundary; the commercial server adds container isolation and costs about 2 ms per sandbox
- Each worker costs about 2 MB baseline plus its memory limit

## Problems with the evidence

- The 0.8 ms is a checkout from a pool whose worker already exists; the baselines start from nothing. Creating the pool, once per application, takes 5 ms (4.5 ms median)
- Docker was Docker Desktop on macOS, where containers run inside a Linux VM; docker run on a Linux host can be faster. The table labels the Docker row 'docker exec', but the 195 ms new-sandbox figure is docker run --rm
- Most rows are a single sample on one laptop; the Daytona figure includes a network round trip from London and Daytona's own create time, and Pydantic says it did not reproduce Daytona's advertised sub-90 ms creation
- The February 2026 launch article listed a 0.004ms start because Monty then ran in the parent process; current releases run a worker subprocess per session, and the docs now give 0.8 ms
- All numbers are Pydantic's own; no independent measurement was found

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-08</summary>

> | OSS Monty, pool already open                 | 0.8 ms      | 0.4 ms           | 1.2 ms   | | OSS Monty, new pool                          | 5 ms        | 0.4 ms           | 5 ms     |
>
> — [github.com/pydantic/monty/blob/9e91297aeee5334381aff49d917a94a31697…](https://github.com/pydantic/monty/blob/9e91297aeee5334381aff49d917a94a3169741ab/docs/alternatives.md)

> | WASI / wasmtime, precompiled CPython         | 16 ms       | 180 ms           | 200 ms   | | Docker, running container, `docker exec`     | 195 ms      | 700 ms           | 900 ms   | | Sandboxing service, existing Daytona sandbox | 1500 ms     | 400 ms           | 1900 ms  |
>
> — [github.com/pydantic/monty/blob/9e91297aeee5334381aff49d917a94a31697…](https://github.com/pydantic/monty/blob/9e91297aeee5334381aff49d917a94a3169741ab/docs/alternatives.md)

> For OSS Monty and Commercial Support a new sandbox is a checkout from a pool the application created when it started: a fresh REPL session on a pooled worker process.
>
> — [github.com/pydantic/monty/blob/9e91297aeee5334381aff49d917a94a31697…](https://github.com/pydantic/monty/blob/9e91297aeee5334381aff49d917a94a3169741ab/docs/alternatives.md)

> Unless a section's "How it was measured" says otherwise, each was measured on 2026-09-03 on an Apple M3 Max (96 GB, macOS 26.5.2) in London, from CPython 3.14.7, with a single sample per new sandbox.
>
> — [github.com/pydantic/monty/blob/9e91297aeee5334381aff49d917a94a31697…](https://github.com/pydantic/monty/blob/9e91297aeee5334381aff49d917a94a3169741ab/docs/alternatives.md)

> New sandbox is the median of 20 `checkout()` + `feed_run()` round trips against a pool whose worker already exists, each after the pool has sat idle for a second, as it would while an agent waits on its model: 0.77 ms, measured on 2026-09-24 with `pydantic-monty` 1.0.0b3.
>
> — [github.com/pydantic/monty/blob/9e91297aeee5334381aff49d917a94a31697…](https://github.com/pydantic/monty/blob/9e91297aeee5334381aff49d917a94a3169741ab/docs/alternatives.md)

> New pool creates the pool as well, which spawns the worker subprocess and completes the protocol handshake; the median of 7 runs with `pydantic-monty` 0.0.21 is 4.5 ms.
>
> — [github.com/pydantic/monty/blob/9e91297aeee5334381aff49d917a94a31697…](https://github.com/pydantic/monty/blob/9e91297aeee5334381aff49d917a94a3169741ab/docs/alternatives.md)

> Docker Desktop 29.6.2 with the `python:3.14-alpine` image already pulled. New sandbox is `docker run --rm python:3.14-alpine python -c 'print(1 + 1)'`.
>
> — [github.com/pydantic/monty/blob/9e91297aeee5334381aff49d917a94a31697…](https://github.com/pydantic/monty/blob/9e91297aeee5334381aff49d917a94a3169741ab/docs/alternatives.md)

> Running Python directly via `exec()` (about 0.1 ms) or a subprocess (about 30 ms).
>
> — [github.com/pydantic/monty/blob/9e91297aeee5334381aff49d917a94a31697…](https://github.com/pydantic/monty/blob/9e91297aeee5334381aff49d917a94a3169741ab/docs/alternatives.md)

> Replaying the agent run through ten subprocesses takes about 180 ms; ten `exec` calls into one namespace take 0.3 ms.
>
> — [github.com/pydantic/monty/blob/9e91297aeee5334381aff49d917a94a31697…](https://github.com/pydantic/monty/blob/9e91297aeee5334381aff49d917a94a3169741ab/docs/alternatives.md)

> [`wasmtime`](https://pypi.org/project/wasmtime/) 48.0.0 Python package. The module is compiled once to a `.cwasm` file ahead of time; the timed new sandbox deserialises it (about 1.5 ms),
>
> — [github.com/pydantic/monty/blob/9e91297aeee5334381aff49d917a94a31697…](https://github.com/pydantic/monty/blob/9e91297aeee5334381aff49d917a94a3169741ab/docs/alternatives.md)

> Daytona advertises sub-90 ms sandbox creation; we used `create()` with default arguments in the EU region and did not reproduce it.
>
> — [github.com/pydantic/monty/blob/9e91297aeee5334381aff49d917a94a31697…](https://github.com/pydantic/monty/blob/9e91297aeee5334381aff49d917a94a3169741ab/docs/alternatives.md)

> - **Execution environment**: a `monty` worker subprocess per session, from a pool the application owns on its own host.     An escape gives the code that worker process, which runs on the application host with the application's OS     privileges.
>
> — [github.com/pydantic/monty/blob/9e91297aeee5334381aff49d917a94a31697…](https://github.com/pydantic/monty/blob/9e91297aeee5334381aff49d917a94a3169741ab/docs/alternatives.md)

> Approach Start latency Monty 0.004ms Docker 195ms Sandbox services ~1000ms+ Pyodide 2800ms Monty starts in microseconds because it's embedded in the parent process.
>
> — [pydantic.dev/articles/pydantic-monty](https://pydantic.dev/articles/pydantic-monty)

</details>
