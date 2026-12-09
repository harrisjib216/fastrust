# stdiorpc (Rust framed stdio and JSON-RPC 2.0 core for Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3)` · `MIT` · 🟢 active

> A Rust stdio framing and JSON-RPC core for Python agent/LSP-style tooling whose 2-10x wins over a pure-Python connection are measured with tracemalloc on and a handicapped baseline writer.

| | |
|---|---|
| **Beats** | aclientp.Connection, a pure-Python asyncio/anyio JSON-RPC connection over stdio pipes |
| **Claimed result** | Pipelined JSON-RPC 2k round-trips: 143.9 ms vs 1,530.4 ms (10.64×); 10k streamed notifications: 124.0 ms vs 608.4 ms (4.91×); 16 × 500 subprocess fan-out: 2.19×; 25 MB of large payloads: 1.22× |
| **Workload** | JSON-RPC 2.0 over stdio pipes: notification bursts, 512 KiB payloads, 2,000 pipelined request/response round-trips, 16 concurrent subprocesses |
| **Metric** | single-run wall time with tracemalloc enabled; Python peak heap via tracemalloc |
| **Toolchain** | Python 3.14.10; maturin release build |
| **Last commit** | 2026-12-06 |
| **Platforms** | CPython wheels |
| **Install** | pip install stdiorpc |
| **Links** | [repository](https://github.com/phil65/stdiorpc) · [documentation](https://pypi.org/project/stdiorpc/) · [benchmark](https://github.com/phil65/stdiorpc/blob/b324ec2668ced76525a511d61f1702c43d1ba084/benchmarks/bench_vs_aclientp.py) |

## Verdict

Every timed region runs with tracemalloc tracing on, which slows Python allocations but cannot see the Rust core's allocations, so it inflates the speedups against the pure-Python baseline and makes the 'Python Peak Heap' column (e.g. '17.5× less') a count of Python-side memory only. In the 10.64x pipelined-RPC case the benchmark's own adapter makes aclientp send every write through run_in_executor (a thread hop per message). Each workload runs once with no warm-up, aclientp is loaded from an unversioned sibling checkout, and no hardware is given. The large-payload case, where framing overhead matters least, is 1.22x.

**Why tier C:** First-party script over real OS pipes and subprocesses with Pydantic on both sides; single runs, tracemalloc active during timing, no hardware or baseline version.

## Use it when

- You drive many stdio JSON-RPC subprocesses (agents, language servers) from asyncio and per-message overhead dominates

## Skip it when

- Your messages are few and large: the measured gain was 1.22x
- You need independent numbers: these are single runs under tracemalloc

## How it is fast

Reads and frames NDJSON or Content-Length messages in Rust and hands Python raw bytes, so per-message parsing, id matching and pipe I/O happen outside the asyncio event loop.

## What it costs

- Handlers receive raw bytes; validation is left to the caller (Pydantic model_validate_json)

## Problems with the evidence

- tracemalloc active during all timings
- Baseline writer uses run_in_executor per write in the pipelined case
- No hardware, no warm-up, single run

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> | Pipelined JSON-RPC 2k RTT (Pydantic both sides) | 143.9 ms (13,902/s) | 1,530.4 ms (1,307/s) | **10.64×** | 2.60 MB vs 4.59 MB (1.8× less) |
>
> — [github.com/phil65/stdiorpc/blob/b324ec2668ced76525a511d61f1702c43d1…](https://github.com/phil65/stdiorpc/blob/b324ec2668ced76525a511d61f1702c43d1ba084/README.md)

> | Stream 10k notifications (pull batch) | 124.0 ms (80,669/s) | 608.4 ms (16,438/s) | **4.91×** | 0.86 MB vs 1.36 MB (1.6× less) |
>
> — [github.com/phil65/stdiorpc/blob/b324ec2668ced76525a511d61f1702c43d1…](https://github.com/phil65/stdiorpc/blob/b324ec2668ced76525a511d61f1702c43d1ba084/README.md)

> | Large payloads (50 × 512 KiB = 25 MB) | 45.2 ms (553 MB/s) | 54.9 ms (455 MB/s) | **1.22×** | 1.07 MB vs 2.79 MB (2.6× less) |
>
> — [github.com/phil65/stdiorpc/blob/b324ec2668ced76525a511d61f1702c43d1…](https://github.com/phil65/stdiorpc/blob/b324ec2668ced76525a511d61f1702c43d1ba084/README.md)

> | Swarm fan-out (16 × 500 concurrent procs) | 336.0 ms (23,807/s) | 735.1 ms (10,883/s) | **2.19×** | 1.06 MB vs 15.41 MB (**14.5× less**) |
>
> — [github.com/phil65/stdiorpc/blob/b324ec2668ced76525a511d61f1702c43d1…](https://github.com/phil65/stdiorpc/blob/b324ec2668ced76525a511d61f1702c43d1ba084/README.md)

> ## Benchmarks vs `aclientp.Connection` (Python 3.14.10)
>
> — [github.com/phil65/stdiorpc/blob/b324ec2668ced76525a511d61f1702c43d1…](https://github.com/phil65/stdiorpc/blob/b324ec2668ced76525a511d61f1702c43d1ba084/README.md)

>     gc.collect()     tracemalloc.start()     t0 = time.perf_counter()
>
> — [github.com/phil65/stdiorpc/blob/b324ec2668ced76525a511d61f1702c43d1…](https://github.com/phil65/stdiorpc/blob/b324ec2668ced76525a511d61f1702c43d1ba084/benchmarks/bench_vs_aclientp.py)

>             loop = asyncio.get_running_loop()             await loop.run_in_executor(None, os.write, self._fd, item)
>
> — [github.com/phil65/stdiorpc/blob/b324ec2668ced76525a511d61f1702c43d1…](https://github.com/phil65/stdiorpc/blob/b324ec2668ced76525a511d61f1702c43d1ba084/benchmarks/bench_vs_aclientp.py)

> ACLIENTP_SRC = Path(__file__).resolve().parents[2] / "aclientp" / "src"
>
> — [github.com/phil65/stdiorpc/blob/b324ec2668ced76525a511d61f1702c43d1…](https://github.com/phil65/stdiorpc/blob/b324ec2668ced76525a511d61f1702c43d1ba084/benchmarks/bench_vs_aclientp.py)

</details>
