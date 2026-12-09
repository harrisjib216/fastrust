# fast-sugiyama (Python bindings for rust-sugiyama hierarchical graph layout)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PyO3) with a Python API` · `MIT` · 🟢 active

> Dot-like layered layouts for networkx graphs with no Graphviz install; 89x-410x faster than pydot_layout for graphs of 100-1,000 nodes, 16x at 10,000.

| | |
|---|---|
| **Beats** | networkx's nx_pydot.pydot_layout(g, prog='dot'), which writes the graph through pydot and runs Graphviz dot |
| **Claimed result** | networkx gn_graph, seed 42: n=100 786 μs vs 325 ms (410x); n=500 10.9 ms vs 1.57 s (140x); n=1000 35.8 ms vs 3.2 s (89x); n=5000 855 ms vs 18.7 s (21x); n=10000 3.1 s vs 49.6 s (16x) |
| **Workload** | Layered layout of random directed networkx gn_graph graphs with 100 to 10,000 nodes, from edge list to a dict of node positions |
| **Metric** | time per call (IPython %timeit mean of 7 runs) |
| **Measured** | 2025-10 |
| **Last commit** | 2026-03-13 |
| **Platforms** | Python 3.11+ wheels for Linux, Windows and macOS on x86 and ARM |
| **Install** | pip install fast-sugiyama |
| **Links** | [repository](https://github.com/austinorr/fast-sugiyama) · [documentation](https://pypi.org/project/fast-sugiyama/) · [benchmark](https://github.com/austinorr/fast-sugiyama/blob/07273fb38731d0cf4ef1c5ec78fe93e570c51c50/README.md) |

## Verdict

The README's IPython %timeit runs back the ~100-400x claim for graphs up to 1,000 nodes: 786 μs vs 325 ms at 100 nodes (410x), 10.9 ms vs 1.57 s at 500 and 35.8 ms vs 3.2 s at 1,000, falling to 21x and 16x at 5,000 and 10,000 nodes. Much of the small-graph gap is pydot's serialization and the dot subprocess rather than layout work, and the author says dot's layouts usually look nicer.

**Why tier C:** First-party %timeit output with the loop shown in the README; no hardware, OS, Python, Graphviz or Rust versions stated.

## Use it when

- You need hierarchical layouts of many small or medium graphs inside a Python app
- You cannot install Graphviz, or want wheels with no third-party runtime dependencies

## Skip it when

- Layout quality matters most and Graphviz is available, which the author recommends
- You need dot's full feature set (clusters, ports, edge routing)

## How it is fast

The Sugiyama layering, crossing reduction and coordinate assignment run in-process in a forked rust-sugiyama crate, so there is no DOT text to write and parse and no dot subprocess to start for every layout.

## What it costs

- Layouts differ from dot's and can be less tidy; the README notes occasional node overlaps in related implementations

## Problems with the evidence

- The baseline includes pydot's DOT serialization and starting the dot process, which dominate at small sizes
- Author-run %timeit on an unstated machine; no versions given

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> for reasonable graph sizes, say, under 1000, this package is ~100-400x faster than using `pydot`.
>
> — [github.com/austinorr/fast-sugiyama/blob/07273fb38731d0cf4ef1c5ec78f…](https://github.com/austinorr/fast-sugiyama/blob/07273fb38731d0cf4ef1c5ec78fe93e570c51c50/README.md)

> NOTE: `pydot` will typically yield a nicer looking layout
>
> — [github.com/austinorr/fast-sugiyama/blob/07273fb38731d0cf4ef1c5ec78f…](https://github.com/austinorr/fast-sugiyama/blob/07273fb38731d0cf4ef1c5ec78fe93e570c51c50/README.md)

> %timeit _ = nx.nx_pydot.pydot_layout(g, prog='dot')
>
> — [github.com/austinorr/fast-sugiyama/blob/07273fb38731d0cf4ef1c5ec78f…](https://github.com/austinorr/fast-sugiyama/blob/07273fb38731d0cf4ef1c5ec78fe93e570c51c50/README.md)

> <b>786 μs ± 6.88 μs per loop (mean ± std. dev. of 7 runs, 1,000 loops each) <-- ours @ n==100 (410x faster)</b> 325 ms ± 9.01 ms per loop (mean ± std. dev. of 7 runs, 1 loop each)
>
> — [github.com/austinorr/fast-sugiyama/blob/07273fb38731d0cf4ef1c5ec78f…](https://github.com/austinorr/fast-sugiyama/blob/07273fb38731d0cf4ef1c5ec78fe93e570c51c50/README.md)

> <b>10.9 ms ± 112 μs per loop (mean ± std. dev. of 7 runs, 100 loops each) <-- ours @ n==500 (140x faster)</b> 1.57 s ± 27.7 ms per loop
>
> — [github.com/austinorr/fast-sugiyama/blob/07273fb38731d0cf4ef1c5ec78f…](https://github.com/austinorr/fast-sugiyama/blob/07273fb38731d0cf4ef1c5ec78fe93e570c51c50/README.md)

> <b>35.8 ms ± 48.2 μs per loop (mean ± std. dev. of 7 runs, 10 loops each) <-- ours @ n==1000 (89x faster)</b> 3.2 s ± 8.41 ms per loop
>
> — [github.com/austinorr/fast-sugiyama/blob/07273fb38731d0cf4ef1c5ec78f…](https://github.com/austinorr/fast-sugiyama/blob/07273fb38731d0cf4ef1c5ec78fe93e570c51c50/README.md)

> <b>855 ms ± 5.84 ms per loop (mean ± std. dev. of 7 runs, 1 loop each) <-- ours @ n==5000 (21x faster)</b> 18.7 s ± 234 ms per loop
>
> — [github.com/austinorr/fast-sugiyama/blob/07273fb38731d0cf4ef1c5ec78f…](https://github.com/austinorr/fast-sugiyama/blob/07273fb38731d0cf4ef1c5ec78fe93e570c51c50/README.md)

> <b>3.1 s ± 23.8 ms per loop (mean ± std. dev. of 7 runs, 1 loop each) <-- ours @ n==10000 (16x faster)</b> 49.6 s ± 1.07 s per loop
>
> — [github.com/austinorr/fast-sugiyama/blob/07273fb38731d0cf4ef1c5ec78f…](https://github.com/austinorr/fast-sugiyama/blob/07273fb38731d0cf4ef1c5ec78fe93e570c51c50/README.md)

> g = nx.gn_graph(n, seed=42)
>
> — [github.com/austinorr/fast-sugiyama/blob/07273fb38731d0cf4ef1c5ec78f…](https://github.com/austinorr/fast-sugiyama/blob/07273fb38731d0cf4ef1c5ec78fe93e570c51c50/README.md)

</details>
