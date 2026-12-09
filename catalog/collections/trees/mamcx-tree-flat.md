# tree-flat (pre-order tree stored in flat vectors)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Tree data structures](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT/Apache-2.0` · 🟡 stale

> A tree stored as three pre-order Vecs; its one published 5x over ego-tree comes from a benchmark where only the ego-tree side does a linear search and both clone the tree.

| | |
|---|---|
| **Beats** | ego-tree 0.6.2 (a Vec-backed tree addressed by NodeId) |
| **Claimed result** | Blog post, tree of 47.370 nodes with 10 levels, 'Iter Tree children': ego-tree 176.36 us vs tree-flat 33.451 us per iteration (567.01 Kelem/s vs 2.9894 Melem/s) on a MacBook Air (M1, 2020) with 16GB. About 5.3x (derived from page data) |
| **Workload** | benches/benchmark.rs builds the same pre-order hierarchy in both crates, then for each criterion iteration clones the tree, locates a node around the middle and iterates its children; the post shows the largest of several input sizes. |
| **Metric** | time per iteration |
| **Hardware** | MacBook Air (M1, 2020), 16 GB |
| **OS** | macOS |
| **Toolchain** | cargo bench with criterion (the default bench profile); rustc version not stated |
| **Measured** | 2022-03-01 |
| **Last commit** | 2023-04-24 |
| **Platforms** | Any (no dependencies) |
| **Install** | cargo add tree-flat |
| **Links** | [repository](https://github.com/mamcx/tree-flat) · [documentation](https://docs.rs/tree-flat) · [benchmark](https://www.elmalabarista.com/blog/2022-flat-tree/) |

## Verdict

The published 5x on 'Iter Tree children' doesn't compare the two trees doing the same thing. In the benchmark, the ego-tree side finds its start node with a linear .find() over every node's value while the tree-flat side indexes straight to it, both sides clone the whole tree inside the timed closure, and the two children() iterators differ (ego-tree yields direct children, tree-flat every descendant). The author calls them 'silly benchmarks made by an amateur'; no fair comparison has been published since.

**Why tier C:** First-party: the criterion benchmark is in the repository and the machine is stated, but no rustc version, a single published result, and the harness is flawed as described.

## Skip it when

- You need to insert or move subtrees anywhere but at the end: the tree depends on build order and cannot be re-ordered
- You need a maintained crate: it is an alpha release with no commits since April 2023
- You are choosing on the published numbers: they measure a linear search and a tree clone on the ego-tree side

## How it is fast

Nodes are pushed in pre-order into three vectors (data, level, parent), so a node's descendants are the contiguous run of entries after it with a deeper level, and iterating them is a linear scan of adjacent memory with no pointer or id chasing. Lookup by NodeId is a direct index.

## What it costs

- Append-only in pre-order: no re-parenting, no insertion in the middle
- Parents and siblings are found by scanning levels, not by stored links

## Problems with the evidence

- In the benchmark, ego::iter_children finds its start node with t.nodes().into_iter().find(...) on the value, a scan over all nodes, while flat::iter_children uses t.node(idx) directly; ego-tree can also look nodes up by NodeId
- Both sides call i.clone() inside b.iter, so every iteration copies the whole tree and the timing includes the clone
- tree-flat's children() yields every descendant (all following nodes deeper than the start), ego-tree's yields direct children only
- flat::iter_parent iterates node.children(), not the parents, so the 'Iter Tree parents' group compares different operations too
- Single machine, single published result, March 2022

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-08</summary>

> (All this is still some silly benchmarks made by an amateur, so check yourself before believing!).
>
> — [elmalabarista.com/blog/2022-flat-tree/](https://www.elmalabarista.com/blog/2022-flat-tree/)

> Building a tree of 47.370 nodes, with 10 levels, like:
>
> — [elmalabarista.com/blog/2022-flat-tree/](https://www.elmalabarista.com/blog/2022-flat-tree/)

> Iter Tree children/Ego/4 #5  time: [174.10 us 176.36 us 178.90 us]  thrpt: [558.98 Kelem/s 567.01 Kelem/s 574.37 Kelem/s] Iter Tree children/Flat/4 #5  time: [32.950 us 33.451 us 33.962 us]  thrpt: [2.9445 Melem/s 2.9894 Melem/s 3.0349 Melem/s] MacBook Air (M1, 2020) : 16GB
>
> — [elmalabarista.com/blog/2022-flat-tree/](https://www.elmalabarista.com/blog/2022-flat-tree/)

> I also pick the excellent crate ego-tree to compare against
>
> — [elmalabarista.com/blog/2022-flat-tree/](https://www.elmalabarista.com/blog/2022-flat-tree/)

> pub(crate) fn iter_children(run: u64, t: ETree<u64>) {         let idx = _get_child_node(run);         let node = t.nodes().into_iter().find(|x| *x.value() == idx).unwrap();
>
> — [github.com/mamcx/tree-flat/blob/36a428f9ae023aa144d5fe65acb89aa834b…](https://github.com/mamcx/tree-flat/blob/36a428f9ae023aa144d5fe65acb89aa834b16b76/benches/benchmark.rs)

> pub(crate) fn iter_children(run: u64, t: Tree<u64>) {         let idx = _get_child_node(run);         let node = t.node((idx as usize).into()).unwrap();
>
> — [github.com/mamcx/tree-flat/blob/36a428f9ae023aa144d5fe65acb89aa834b…](https://github.com/mamcx/tree-flat/blob/36a428f9ae023aa144d5fe65acb89aa834b16b76/benches/benchmark.rs)

> b.iter(|| f_ego(runs, i.clone()))
>
> — [github.com/mamcx/tree-flat/blob/36a428f9ae023aa144d5fe65acb89aa834b…](https://github.com/mamcx/tree-flat/blob/36a428f9ae023aa144d5fe65acb89aa834b16b76/benches/benchmark.rs)

> pub(crate) fn iter_parent(run: u64, t: Tree<u64>) {         let idx = _get_parent_node(run);         let node = t.node((idx as usize).into()).unwrap();          for _x in node.children() {}
>
> — [github.com/mamcx/tree-flat/blob/36a428f9ae023aa144d5fe65acb89aa834b…](https://github.com/mamcx/tree-flat/blob/36a428f9ae023aa144d5fe65acb89aa834b16b76/benches/benchmark.rs)

> ego-tree = "0.6.2"
>
> — [github.com/mamcx/tree-flat/blob/36a428f9ae023aa144d5fe65acb89aa834b…](https://github.com/mamcx/tree-flat/blob/36a428f9ae023aa144d5fe65acb89aa834b16b76/Cargo.toml)

> if level_child > level_parent {                 Some(self.tree._make_node(node))
>
> — [github.com/mamcx/tree-flat/blob/36a428f9ae023aa144d5fe65acb89aa834b…](https://github.com/mamcx/tree-flat/blob/36a428f9ae023aa144d5fe65acb89aa834b16b76/src/iter.rs)

> Note: The tree depends on the build order, so is not possible to re-order the tree (changing parents or levels) in a different order.
>
> — [github.com/mamcx/tree-flat/blob/36a428f9ae023aa144d5fe65acb89aa834b…](https://github.com/mamcx/tree-flat/blob/36a428f9ae023aa144d5fe65acb89aa834b16b76/README.md)

</details>
