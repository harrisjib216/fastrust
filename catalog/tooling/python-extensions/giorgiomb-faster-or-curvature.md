# faster-or-curvature (orcut: exact Ollivier-Ricci curvature via min cuts)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust native backend (also a numba kernel) for Python` · `MIT` · 🟢 active

> Exact Ollivier-Ricci curvature for Python, 16-23x faster than GraphRicciCurvature on real networks (2.6x with real edge lengths) by solving each edge as one min cut.

| | |
|---|---|
| **Beats** | GraphRicciCurvature 0.6.1 (exact optimal transport, method="OTD", one process) |
| **Claimed result** | Seconds on one core, orcut vs GraphRicciCurvature: Les Misérables (254 edges) 0.0043 vs 0.069; OpenFlights airports (11636 edges) 0.16 vs 3.7; OpenFlights routes (18833 edges) 5.4 vs 14.0 |
| **Workload** | Ollivier-Ricci curvature of every edge of real weighted networks, uniform and heat-kernel measures |
| **Metric** | Seconds on one core |
| **Last commit** | 2026-12-01 |
| **Platforms** | Wheels for Linux, macOS and Windows, Python 3.10+ |
| **Install** | pip install faster-or-curvature |
| **Links** | [repository](https://github.com/giorgiomb/faster-or-curvature) · [documentation](https://pypi.org/project/faster-or-curvature/) · [benchmark](https://github.com/giorgiomb/faster-or-curvature/blob/4c7bfa87153266d018c312187f5d37ef810a4709/README.md) |

## Verdict

On real weighted networks, one core each and matching values to 1e-13 on every edge, orcut takes 0.0043 s against 0.069 s on Les Misérables (about 16x), 0.16 vs 3.7 s on the 11,636-edge OpenFlights k-NN graph (about 23x) and 5.4 vs 14.0 s on the 18,833-edge routes graph with real lengths (about 2.6x) (ratios derived from page data). The gain is mostly algorithmic, replacing a general optimal-transport solve per edge with one minimum cut, and shrinks where real-valued lengths force a network simplex. No hardware or Python version is given.

**Why tier C:** First-party; the baseline's version and settings are stated and outputs are cross-checked, but no machine is named.

## Use it when

- Computing Ollivier-Ricci curvature on graphs with thousands of edges or more, e.g. for graph rewiring or community detection

## Skip it when

- You need GraphRicciCurvature's Ricci-flow utilities rather than curvature values

## How it is fast

Each edge's Kantorovich dual has integral potentials in {0,1,2,3}, so its transport problem reduces to one minimum cut built from adjacency and common neighbours, run in Rust across all cores; no distance matrix is formed.

## What it costs

- Numba backend needed for diagnostics and certificates

## Problems with the evidence

- No hardware stated
- Gap narrows with real-valued edge lengths

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> Against GraphRicciCurvature 0.6.1 (exact transport, `method="OTD"`, one process) on real weighted networks, with the same values to 1e-13 on every edge
>
> — [github.com/giorgiomb/faster-or-curvature/blob/4c7bfa87153266d018c31…](https://github.com/giorgiomb/faster-or-curvature/blob/4c7bfa87153266d018c312187f5d37ef810a4709/README.md)

> | Les Misérables (length 1/co-occurrences) | 254 | uniform / heat | 0.0043 / 0.0039 | 0.069 / 0.059 |
>
> — [github.com/giorgiomb/faster-or-curvature/blob/4c7bfa87153266d018c31…](https://github.com/giorgiomb/faster-or-curvature/blob/4c7bfa87153266d018c312187f5d37ef810a4709/README.md)

> | OpenFlights airports, 6 nearest neighbours (km) | 11636 | uniform / heat | 0.16 / 0.17 | 3.7 / 3.9 |
>
> — [github.com/giorgiomb/faster-or-curvature/blob/4c7bfa87153266d018c31…](https://github.com/giorgiomb/faster-or-curvature/blob/4c7bfa87153266d018c312187f5d37ef810a4709/README.md)

> | OpenFlights routes (great-circle km) | 18833 | uniform | 5.4 | 14.0 |
>
> — [github.com/giorgiomb/faster-or-curvature/blob/4c7bfa87153266d018c31…](https://github.com/giorgiomb/faster-or-curvature/blob/4c7bfa87153266d018c312187f5d37ef810a4709/README.md)

> A native backend (Rust) computes it on all cores with no JIT warm-up.
>
> — [github.com/giorgiomb/faster-or-curvature/blob/4c7bfa87153266d018c31…](https://github.com/giorgiomb/faster-or-curvature/blob/4c7bfa87153266d018c312187f5d37ef810a4709/README.md)

</details>
