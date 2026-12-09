# Cedar (authorization policy language and Rust evaluation engine)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Authorization policy engines](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (with Java, Go, Python and WebAssembly bindings maintained separately)` · `Apache-2.0` · 🟢 active

> Rust authorization engine for the Cedar policy language; 29-35x faster median decisions than OpenFGA and 43-81x faster than OPA's Rego in its 2024 paper, with flat scaling.

| | |
|---|---|
| **Beats** | Open Policy Agent's Rego (OPA 0.61.0, Go) and OpenFGA (commit bbb4a07, Go, in-memory datastore), each evaluating an equivalent authorization model |
| **Claimed result** | Median authorization time averaged over input sizes: Cedar 28.7x, 34.4x and 35.2x faster than OpenFGA and 60.4x, 80.8x and 42.8x faster than Rego (GDrive, GitHub, TinyTodo). GDrive medians: Cedar 4.0 to 5.0 us, Rego 76 to 676 us, OpenFGA 89 to 219 us (5 to 50 entities per type); Rego p99 391 to 1933 us; Cedar p99 under 10 us (GDrive) and 20 us (GitHub) |
| **Workload** | Three authorization models (GDrive and GitHub from OpenFGA's examples, TinyTodo) encoded in Cedar, Rego and OpenFGA; 200 random datastores with 500 random is_authorized requests each per data point, timing only the decision call (no parsing, entity loading or HTTP). |
| **Metric** | latency (median and p99 per authorization request) |
| **Hardware** | Amazon EC2 m5.4xlarge |
| **OS** | Amazon Linux 2 |
| **Toolchain** | Cedar 3.0.1, OPA/Rego 0.61.0, OpenFGA commit bbb4a07; Rust and Go versions not stated |
| **Measured** | 2024-03 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Any Rust target; WebAssembly |
| **Install** | cargo add cedar-policy |
| **Links** | [repository](https://github.com/cedar-policy/cedar) · [documentation](https://docs.cedarpolicy.com/) · [benchmark](https://arxiv.org/html/2403.04651v2) |

## Verdict

In the Cedar paper's in-process benchmark (100,000 random requests per data point, only the is_authorized call timed), Cedar's median was 28.7x, 34.4x and 35.2x faster than OpenFGA and 60.4x, 80.8x and 42.8x faster than Rego on the GDrive, GitHub and TinyTodo models. Absolute numbers make the gap concrete: Cedar's GDrive median stayed at 4.0-5.0 us as entities grew tenfold, while Rego went from 76 to 676 us and OpenFGA from 89 to 219 us. Scaling is the main story: Cedar's policies are indexed by scope so evaluation stays flat. Caveats are that the Cedar team wrote the Rego encodings, OpenFGA's in-memory store is described by its developers as unoptimized, and the comparison is OPA's Go evaluator, not newer Rego engines.

**Why tier C:** First-party (Cedar's authors at AWS). The paper names the EC2 instance, OS and every engine's version and says the code and data are public, but gives no Rust toolchain and the baselines' policies were written by the Cedar team.

## Use it when

- In-process authorization in a Rust (or bound-language) service where per-request latency matters
- RBAC/ABAC policies that should be statically validated and analyzable

## Skip it when

- You already run OPA across a fleet and need Rego's general-purpose data querying
- Relationship-heavy (Zanzibar-style) models whose relationships live in a database, where OpenFGA or SpiceDB fit better

## How it is fast

Cedar policies are scoped to principal, action and resource, so the authorizer can index and select only relevant policies; the language has no unbounded loops or general recursion, and entity hierarchy membership is precomputed, so evaluation is a short bounded walk rather than Datalog-style search (Rego) or graph traversal through a datastore (OpenFGA).

## What it costs

- Cedar is deliberately less expressive than Rego (no general recursion or arbitrary data queries)
- Entities must be supplied with each request or from your own store

## Problems with the evidence

- First-party benchmark; the Cedar team wrote the Rego and reused OpenFGA's own models
- OpenFGA was run with its in-memory datastore, which its developers say is not optimized
- Measured on Cedar 3.0.1 in early 2024; Cedar is now 4.x
- A separate benchmark in this catalog (Regorus RVM) reports a Rego engine faster than Cedar on the same three models

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> Averaged across all tested input sizes, and considering the median performance, Cedar is 28.7 × \times , 34.4 × \times , or 35.2 × \times faster than OpenFGA (for gdrive , github , and TinyTodo respectively). By the same measure, Cedar is 60.4 × \times , 80.8 × \times , or 42.8 × \times faster than Rego, respectively.
>
> — [arxiv.org/html/2403.04651v2](https://arxiv.org/html/2403.04651v2)

> Rego’s performance deteriorates from median 76 μ \mu s with 5 Users/Groups/Documents/Folders, to median 676 μ \mu s with 50 Users/Groups/Documents/Folders. Similarly, at p99, Rego’s performance deteriorates from 391 μ \mu s to 1933 μ \mu s.
>
> — [arxiv.org/html/2403.04651v2](https://arxiv.org/html/2403.04651v2)

> Meanwhile, OpenFGA scales well in the median case, with only a modest increase from 89 μ \mu s to 219 μ \mu s for gdrive as the number of entities increases
>
> — [arxiv.org/html/2403.04651v2](https://arxiv.org/html/2403.04651v2)

> In contrast to both Rego and OpenFGA, Cedar scales well (with our default, non-templates-based encoding): it handles gdrive authorization requests in a median 4.0 μ \mu s with 5 Users/Groups/Documents/Folders, increasing only to 5.0 μ \mu s with 50 Users/Groups/Documents/Folders.
>
> — [arxiv.org/html/2403.04651v2](https://arxiv.org/html/2403.04651v2)

> Cedar’s p99 performance is also strong and consistent, under 10 μ \mu s ( gdrive ) or 20 μ \mu s ( github ) for all tested input sizes.
>
> — [arxiv.org/html/2403.04651v2](https://arxiv.org/html/2403.04651v2)

> We conducted performance tests on an Amazon EC2 m5.4xlarge instance running Amazon Linux 2. We used Cedar version 3.0.1, Rego version 0.61.0, and OpenFGA commit bbb4a07 .
>
> — [arxiv.org/html/2403.04651v2](https://arxiv.org/html/2403.04651v2)

> Based on communication with the OpenFGA developers, the OpenFGA in-memory datastore is intended mainly for debugging and is not optimized
>
> — [arxiv.org/html/2403.04651v2](https://arxiv.org/html/2403.04651v2)

> We time the execution of the core is_authorized () operation in Cedar, OpenFGA, and Rego, not including the time required to (for instance) initialize the entity data, parse the OpenFGA authorization model or Cedar/Rego policies, or perform HTTP-related processing.
>
> — [arxiv.org/html/2403.04651v2](https://arxiv.org/html/2403.04651v2)

> comes from OpenFGA; we reimplemented it in Cedar and Rego.
>
> — [arxiv.org/html/2403.04651v2](https://arxiv.org/html/2403.04651v2)

> Cedar is fast and scalable. The policy structure is designed to be indexed for quick retrieval and to support fast and scalable real-time evaluation, with bounded latency.
>
> — [github.com/cedar-policy/cedar/blob/86da988b6ba8f0ed1c4869fdb99a8b56…](https://github.com/cedar-policy/cedar/blob/86da988b6ba8f0ed1c4869fdb99a8b561cc700b2/README.md)

</details>
