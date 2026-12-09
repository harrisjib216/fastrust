# Windmill

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Workflow orchestrators and job schedulers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Ships with Rust · `Rust (backend and workers), Svelte frontend` · `AGPL-3.0 (backend and frontend), Apache-2.0 (clients and OpenFlow spec), proprietary enterprise features` · 🟢 active

> Rust workflow engine and script platform; vendor run shows 8.3 s vs Airflow's 54.7 s on 10 heavy tasks and 4.4 s vs 116 s on 40 light ones, but Temporal and Hatchet edge it.

| | |
|---|---|
| **Beats** | Apache Airflow 2.7.3 (also Prefect 2.14.4, Temporal 2.34.0, Kestra 0.22.3 and Hatchet 0.62.0), each from its recommended docker-compose setup |
| **Claimed result** | Launch post: 'up to 10x faster' than Airflow. 10 long-running tasks (Python): Airflow 54.668 s, Kestra 15.786 s, Prefect 15.489 s, Windmill 8.347 s (dedicated 7.701 s), Hatchet 7.793 s, Temporal 7.247 s. 40 lightweight tasks: Airflow 116.221 s, Kestra 6.044 s, Prefect 4.872 s, Windmill 4.383 s (dedicated 2.092 s), Temporal 2.967 s, Hatchet 1.222 s. About 6.5x and 26x Airflow (derived from page data) |
| **Workload** | One flow of 10 sequential long-running tasks (recursive fibo(33)) and one flow of 40 lightweight tasks (about 10 ms each), Python on every engine that supports it, single worker, on AWS m4.large instances using each orchestrator's recommended docker-compose.yml. |
| **Metric** | total flow duration (seconds), split into assignment, execution and transition time |
| **Hardware** | AWS m4.large |
| **Toolchain** | windmill 1.483.1, airflow 2.7.3, prefect 2.14.4, temporal 2.34.0, kestra 0.22.3, hatchet 0.62.0 (docker-compose) |
| **Measured** | 2025 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Self-hosted with Docker Compose, Kubernetes/Helm or binaries on Linux; Windows workers; Windmill cloud |
| **Install** | docker compose up with the repository's docker-compose.yml, or the Helm chart |
| **Links** | [repository](https://github.com/windmill-labs/windmill) · [documentation](https://www.windmill.dev/docs) · [benchmark](https://www.windmill.dev/docs/misc/benchmarks/competitors/results/python) |

## Verdict

Against Airflow the gap is large: in Windmill's own 2025 run, a 10-task fibo(33) flow took Airflow 54.668 s and Windmill 8.347 s, and a 40-task lightweight flow 116.221 s against 4.383 s (about 6.5x and 26x, derived from page data), more than the 'up to 10x' launched in November 2023. But the README's claim that Windmill is 'the most performant solution for both benchmarks' does not hold on the same results page: Temporal (7.247 s) beat it on long tasks and Hatchet (1.222 s) beat even dedicated-worker Windmill (2.092 s) on lightweight ones. Each engine ran one flow on one m4.large with default compose files, and the numbers are vendor-run.

**Why tier C:** First-party: engine versions, task code, instance type and per-phase breakdowns are published and the benchmark scripts are in the repository, but there is one run per scenario with no variance, and the competitors were configured by the vendor.

## Use it when

- You are replacing Airflow or Prefect for many short, code-defined jobs where scheduling overhead dominates
- You want scripts, flows and internal UIs on one self-hosted platform

## Skip it when

- You need the lowest per-task orchestration latency: Hatchet and Temporal matched or beat Windmill in its own benchmark
- AGPL or the proprietary enterprise split is a problem for your deployment

## How it is fast

Stateless Rust API servers and workers pull jobs straight from a Postgres queue, so starting the next step of a flow is a queue pickup rather than a scheduler loop, and transition time between tasks was about 1% of the long-task run. Python runs without per-task containers, with dependencies installed once into a shared cache, and dedicated workers keep a warm process per script to remove interpreter start-up for tiny tasks.

## What it costs

- A full platform (UI, app builder, Postgres dependency) rather than a library you embed
- Some features are proprietary; the open-source build is AGPL

## Problems with the evidence

- Vendor-run comparison with a single run per engine and scenario, on small m4.large instances
- The README still says Windmill was the most performant on both benchmarks, which its own current results page contradicts
- Airflow 2.7.3 dates from 2023; newer Airflow releases were not measured and the page notes results may differ with newer releases
- The fastest lightweight-task figure needs dedicated workers, an enterprise feature

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-09</summary>

> Nov 22, 2023
>
> — [windmill.dev/blog/launch-week-1/fastest-workflow-engine](https://www.windmill.dev/blog/launch-week-1/fastest-workflow-engine)

> We've benchmarked Windmill to be the fastest self-hostable generic workflow engine among Airflow, Prefect and even Temporal. For Airflow, there is quite a margin, up to 10x faster!
>
> — [windmill.dev/blog/launch-week-1/fastest-workflow-engine](https://www.windmill.dev/blog/launch-week-1/fastest-workflow-engine)

> airflow kestra prefect hatchet temporal windmill windmill dedicated total duration (in seconds) 54.668 15.786 15.489 7.793 7.247 8.347 7.701
>
> — [windmill.dev/docs/misc/benchmarks/competitors/results/python](https://www.windmill.dev/docs/misc/benchmarks/competitors/results/python)

> airflow kestra prefect hatchet temporal windmill windmill dedicated total duration (in seconds) 116.221 6.044 4.872 1.222 2.967 4.383 2.092
>
> — [windmill.dev/docs/misc/benchmarks/competitors/results/python](https://www.windmill.dev/docs/misc/benchmarks/competitors/results/python)

> Hatchet delivered the fastest performance, completing the flow in just 1.222 seconds, followed by Windmill in dedicated mode at 2.092 seconds, and Temporal at 2.967 seconds.
>
> — [windmill.dev/docs/misc/benchmarks/competitors/results/python](https://www.windmill.dev/docs/misc/benchmarks/competitors/results/python)

> in lightweight scenarios, where each task executes in around 10ms, orchestration overhead becomes the dominant factor.
>
> — [windmill.dev/docs/misc/benchmarks/competitors/results/python](https://www.windmill.dev/docs/misc/benchmarks/competitors/results/python)

> Windmill's transition time-the delay between finishing one task and initiating the next-was remarkably low at 1.04%
>
> — [windmill.dev/docs/misc/benchmarks/competitors/results/python](https://www.windmill.dev/docs/misc/benchmarks/competitors/results/python)

> This study was last run in 2025. The exact engine versions used (e.g. Windmill 1.483.1, Airflow 2.7.3, Prefect 2.14.4, Temporal 2.34.0, Kestra 0.22.3, Hatchet 0.62.0) are listed on each engine's dedicated page; results may differ with newer releases.
>
> — [windmill.dev/docs/misc/benchmarks/competitors](https://www.windmill.dev/docs/misc/benchmarks/competitors)

> each orchestrator was deployed using its recommended docker-compose.yml setup, running on AWS m4.large instances .
>
> — [windmill.dev/docs/misc/benchmarks/competitors](https://www.windmill.dev/docs/misc/benchmarks/competitors)

> Windmill is the most performant solution for both benchmarks: one flow composed of 40 lightweight tasks & one flow composed of 10 long-running tasks.
>
> — [github.com/windmill-labs/windmill/blob/ee2581293a07d4f933681b771025…](https://github.com/windmill-labs/windmill/blob/ee2581293a07d4f933681b771025b3e5e5b9d917/README.md)

> **Backend**: Rust - stateless API servers and workers pulling jobs from a Postgres queue
>
> — [github.com/windmill-labs/windmill/blob/ee2581293a07d4f933681b771025…](https://github.com/windmill-labs/windmill/blob/ee2581293a07d4f933681b771025b3e5e5b9d917/README.md)

> The files under backend/ are AGPLv3 Licensed, except any snippets of code under the compile flag "enterprise".
>
> — [github.com/windmill-labs/windmill/blob/ee2581293a07d4f933681b771025…](https://github.com/windmill-labs/windmill/blob/ee2581293a07d4f933681b771025b3e5e5b9d917/LICENSE)

> we developed an efficient distributed cache system that dynamically pip install once a specific pair (package, version) and creates a dynamic virtual env on the fly to execute the code.
>
> — [windmill.dev/blog/launch-week-1/fastest-workflow-engine](https://www.windmill.dev/blog/launch-week-1/fastest-workflow-engine)

> Dedicated workers / High throughput are a Cloud plans & Self-Hosted Enterprise feature.
>
> — [windmill.dev/docs/core_concepts/dedicated_workers](https://www.windmill.dev/docs/core_concepts/dedicated_workers)

</details>
