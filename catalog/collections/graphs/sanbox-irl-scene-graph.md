# scene-graph (arena-backed scene graph)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Graph data structures and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Parent/child scene graph on a thunderdome arena that iterates about 1.4x faster than a petgraph DFS but adds and removes nodes 6x slower.

| | |
|---|---|
| **Beats** | petgraph 0.6 StableGraph, walked with petgraph::visit::depth_first_search |
| **Claimed result** | scene-graph vs petgraph: iterate 50k nodes 217 µs vs 299.49 µs; iterate 64 nodes 311 ns vs 456.49 ns; add and remove one node 52 ns vs 8.56 ns (petgraph faster) |
| **Workload** | Attach/remove a node at the root; iterate a flat tree of 64 or 50,000 children of the root |
| **Metric** | time per operation (criterion) |
| **Hardware** | Apple M1 Mac |
| **OS** | macOS |
| **Measured** | 2023-02-08 |
| **Last commit** | 2026-01-14 |
| **Platforms** | Any Rust target |
| **Install** | cargo add scene-graph |
| **Links** | [repository](https://github.com/sanbox-irl/scene-graph) · [documentation](https://docs.rs/scene-graph) · [benchmark](https://github.com/sanbox-irl/scene-graph/blob/80fd236ca635e940c5c9fe98398365193b319476/README.md) |

## Verdict

Iteration is 1.4x to 1.5x faster than petgraph (217 µs vs 299.49 µs for 50k nodes; derived from page data), but that compares a flat child iterator with petgraph's general DFS, adding and removing a node is 6x slower (52 ns vs 8.56 ns), and the committed 50k petgraph case has todo!() in every DFS event arm, so it would panic rather than produce the 299.49 µs shown.

**Why tier C:** First-party criterion bench in the repository; machine named (M1 Mac) but no toolchain.

## Use it when

- Game or animation scene trees that are iterated every frame and rarely restructured

## Skip it when

- Nodes are added and removed often: petgraph was 6x faster there
- You need graph algorithms, which scene-graph does not provide

## How it is fast

Nodes live in a generational arena with direct parent/child links, so iteration follows stored links without the visited-set bookkeeping of a general graph DFS.

## What it costs

- Slower node insertion and removal

## Problems with the evidence

- Flat iterator vs general DFS is not like for like
- The 50k-node petgraph case in the committed bench panics on its first event (todo!()), so that row is not reproducible from the repository
- Measured in 2023 against petgraph 0.6.2

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> SceneGraph, on an M1 Mac, is slightly faster at iterating over nodes than `petgraph`s is, but with a tradeoff for creating nodes lagging a bit.
>
> — [github.com/sanbox-irl/scene-graph/blob/80fd236ca635e940c5c9fe983983…](https://github.com/sanbox-irl/scene-graph/blob/80fd236ca635e940c5c9fe98398365193b319476/README.md)

> | adding and removing a node | `52 ns`  | `8.56 ns` |
>
> — [github.com/sanbox-irl/scene-graph/blob/80fd236ca635e940c5c9fe983983…](https://github.com/sanbox-irl/scene-graph/blob/80fd236ca635e940c5c9fe98398365193b319476/README.md)

> | iter 50k nodes             | `217 µs` | `299.49 µs` |
>
> — [github.com/sanbox-irl/scene-graph/blob/80fd236ca635e940c5c9fe983983…](https://github.com/sanbox-irl/scene-graph/blob/80fd236ca635e940c5c9fe98398365193b319476/README.md)

> | iter 64 nodes              | `311 ns` | `456.49 ns` |
>
> — [github.com/sanbox-irl/scene-graph/blob/80fd236ca635e940c5c9fe983983…](https://github.com/sanbox-irl/scene-graph/blob/80fd236ca635e940c5c9fe98398365193b319476/README.md)

> let mut group = c.benchmark_group("iter 50k");
>
> — [github.com/sanbox-irl/scene-graph/blob/80fd236ca635e940c5c9fe983983…](https://github.com/sanbox-irl/scene-graph/blob/80fd236ca635e940c5c9fe98398365193b319476/benches/benches.rs)

> petgraph::visit::DfsEvent::Discover(_, _) => todo!(),
>
> — [github.com/sanbox-irl/scene-graph/blob/80fd236ca635e940c5c9fe983983…](https://github.com/sanbox-irl/scene-graph/blob/80fd236ca635e940c5c9fe98398365193b319476/benches/benches.rs)

</details>
