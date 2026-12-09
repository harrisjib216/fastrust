# ffroute (Rust segment-trie route matcher for Starlette and FastAPI)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3)` · `MIT` · 🟢 active

> A Rust trie router that drops into Starlette/FastAPI: about 29x faster route matching on weighted traffic, 100x+ only when every route is probed equally.

| | |
|---|---|
| **Beats** | Starlette's router (linear scan of compiled path regexes, starlette>=0.40) |
| **Claimed result** | OpenAPI specs (ns per match): Stripe 95 vs 11 418 (120×), GitHub 112 vs 23 501 (210×), Kubernetes 127 vs 15 496 (122×); misses up to 1022×. Weighted 740-route table: 101 vs 2971 ns/req (29×); pure-Python trie 4.4×. Build: Stripe 0.13 ms vs 8.3 ms |
| **Workload** | Matching URL paths against route tables from public OpenAPI specs (one hit and one miss probe per route) and a synthetic 740-route table with 50k weighted URLs |
| **Metric** | ns per match (best of 3 or 5) |
| **Toolchain** | Python 3.14.0rc2 (weighted benchmark) |
| **Last commit** | 2026-06-19 |
| **Platforms** | CPython 3.10-3.14 wheels for Linux, macOS and Windows |
| **Install** | pip install 'ffroute[fastapi]' |
| **Links** | [repository](https://github.com/jirikuncar/ffroute) · [documentation](https://pypi.org/project/ffroute/) · [benchmark](https://github.com/jirikuncar/ffroute/blob/bcf2c75f9c0f4813530b509e576da810780352f5/README.md#performance) |

## Verdict

The '100-200x faster' headline comes from probing every route of Stripe/GitHub/Kubernetes specs once (120-210x on hits, up to 1022x on misses), which puts the average match halfway down Starlette's linear scan. The README's own weighted-traffic test on a 740-route table gives 29x against Starlette's real Router, and shows a pure-Python trie already reaches 4.4x, so most of the gain is the trie algorithm and Rust adds about 7x on top. Route matching is a share of request time (about 13% in the motivating app), so end-to-end gains are far smaller.

**Why tier C:** First-party; the OpenAPI benchmark script is public and fetches real specs, but no hardware is stated and the weighted 740-route benchmark has no script in the repository.

## Use it when

- Apps with hundreds of routes or heavy 404 traffic from scanners
- Cold starts where building hundreds of route regexes is noticeable

## Skip it when

- Fewer than about 50 routes: the absolute saving is tiny
- Routes use custom Starlette Convertor subclasses, which fall off the trie fast path

## How it is fast

Routes are compiled into a min-index segment trie that keeps Starlette's first-registered-wins order, so a lookup walks path segments instead of trying every compiled regex in turn and fails fast on the first non-matching segment.

## What it costs

- Patches the app's router class; relies on Starlette routing internals

## Problems with the evidence

- Uniform one-probe-per-route workloads exaggerate the gain over a linear scan
- Most of the gain comes from the trie, not from Rust (a pure-Python trie is 4.4x)
- No hardware stated

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> Replaces Starlette's linear-regex-scan with a **min-index segment trie** — **100–200× faster** on real-world OpenAPI specs (Stripe, GitHub, Kubernetes)
>
> — [github.com/jirikuncar/ffroute/blob/bcf2c75f9c0f4813530b509e576da810…](https://github.com/jirikuncar/ffroute/blob/bcf2c75f9c0f4813530b509e576da810780352f5/README.md)

> | Stripe | 414 | 95 ns | 11 418 ns | **120×** | 65 ns | 22 956 ns | **355×** | | GitHub | 788 | 112 ns | 23 501 ns | **210×** | 42 ns | 43 039 ns | **1022×** | | Kubernetes | 542 | 127 ns | 15 496 ns | **122×** | 80 ns | 31 723 ns | **398×** |
>
> — [github.com/jirikuncar/ffroute/blob/bcf2c75f9c0f4813530b509e576da810…](https://github.com/jirikuncar/ffroute/blob/bcf2c75f9c0f4813530b509e576da810780352f5/README.md)

> One-time build is **50–200×** faster too (Stripe: 0.13 ms vs 8.3 ms; GitHub: 0.22 ms vs 22.5 ms).
>
> — [github.com/jirikuncar/ffroute/blob/bcf2c75f9c0f4813530b509e576da810…](https://github.com/jirikuncar/ffroute/blob/bcf2c75f9c0f4813530b509e576da810780352f5/README.md)

> On a synthetic 740-route table with 50 k weighted URLs (best-of-5, Python 3.14.0rc2)
>
> — [github.com/jirikuncar/ffroute/blob/bcf2c75f9c0f4813530b509e576da810…](https://github.com/jirikuncar/ffroute/blob/bcf2c75f9c0f4813530b509e576da810780352f5/README.md)

> | `starlette.routing.Router` (linear regex scan) | 130 | 2971 | 0.34 M | 1.0× |
>
> — [github.com/jirikuncar/ffroute/blob/bcf2c75f9c0f4813530b509e576da810…](https://github.com/jirikuncar/ffroute/blob/bcf2c75f9c0f4813530b509e576da810780352f5/README.md)

> | pure-Python segment trie | 1.8 | 668 | 1.50 M | 4.4× |
>
> — [github.com/jirikuncar/ffroute/blob/bcf2c75f9c0f4813530b509e576da810…](https://github.com/jirikuncar/ffroute/blob/bcf2c75f9c0f4813530b509e576da810780352f5/README.md)

> | **`ffroute` (PyO3, single-call)** | **0.5** | **101** | **9.9 M** | **29×** |
>
> — [github.com/jirikuncar/ffroute/blob/bcf2c75f9c0f4813530b509e576da810…](https://github.com/jirikuncar/ffroute/blob/bcf2c75f9c0f4813530b509e576da810780352f5/README.md)

> A pure-Python trie alone already wins 4.4×, so most of the gap isn't "Rust vs Python" — it's "trie vs linear scan".
>
> — [github.com/jirikuncar/ffroute/blob/bcf2c75f9c0f4813530b509e576da810…](https://github.com/jirikuncar/ffroute/blob/bcf2c75f9c0f4813530b509e576da810780352f5/README.md)

> found routing was ~13 % of request time
>
> — [github.com/jirikuncar/ffroute/blob/bcf2c75f9c0f4813530b509e576da810…](https://github.com/jirikuncar/ffroute/blob/bcf2c75f9c0f4813530b509e576da810780352f5/README.md)

</details>
