# imbl (maintained fork of the im persistent collections)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Persistent collections](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MPL-2.0+` · 🟢 active

> Maintained fork of im; its HashMap is 1.4x-5.6x faster than im's, but its OrdMap only wins on clone-then-mutate and std still beats both when nothing is shared.

| | |
|---|---|
| **Beats** | im 15.1.0 (and im-rc), the persistent-collection crate imbl forked from; imbl's docs also compare its maps with std's HashMap and BTreeMap |
| **Claimed result** | imbl's claim: significant performance improvements for HashMap/HashSet and OrdMap/OrdSet over im. Measured at n = 100,000 on an Apple M3 Max, ns per operation, imbl 7.0.2 vs im 15.1.0: HashMap insert 52.1 vs 91.4, lookup 17.3 vs 23.5, remove 72.5 vs 164, iterate 6.37 vs 35.8, clone-mutate 1.00 µs vs 1.50 µs; OrdMap insert 108 vs 115, lookup 42.7 vs 38.0, remove 114 vs 117, iterate 2.68 vs 2.35, clone-mutate 491 ns vs 1.08 µs; Vector concat 9.09 µs vs 11.0 µs, push-back 5.25 vs 4.88; resolver-shaped trace 391 vs 652 ns per step. std for reference: HashMap lookup 9.66 ns, BTreeMap lookup 70.0 ns. imbl's HashMap is 1.36x to 5.6x faster than im's, its OrdMap 0.88x to 2.2x (derived from page data). |
| **Workload** | The perennial project's suite: shuffled u64 keys from a fixed seed at n = 1,000, 100,000 and 1,000,000 (tables show 100,000). insert builds a map by n inserts; lookup and remove touch every key; iterate sums all values; clone-mutate clones then makes 10 inserts, n/10 times, keeping every version alive; Vector concat appends 1,000 vectors of n/1,000 elements; a resolver-shaped trace clones an OrdSet and a HashMap every 4 steps. Each collection with its default hasher and Arc pointers. |
| **Metric** | time (ns per operation; median of 5 processes, each the median of 5 runs) |
| **Hardware** | Apple M3 Max, 16 cores, 64 GB |
| **OS** | macOS (Darwin 27.2.0 arm64) |
| **Toolchain** | rustc 1.100.0 (2026-11-09); release profile with codegen-units = 1 and lto = "thin" |
| **Measured** | 2026-12-01 |
| **Last commit** | 2026-09-10 |
| **Platforms** | All Rust targets with std; MSRV 1.85 |
| **Install** | cargo add imbl |
| **Links** | [repository](https://github.com/jneem/imbl) · [documentation](https://docs.rs/imbl) · [benchmark](https://github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff1fd249dc63b9cbd61980/README.md#benchmarks) |

## Verdict

In an independent December 2026 run at 100,000 u64 keys, imbl 7.0.2's HashMap was 1.36x to 5.6x faster than im 15.1.0 on every operation, so the HashMap claim holds. The OrdMap claim holds only for clone-then-mutate (2.2x): insert and remove were within 7% of im, and lookup and iteration were 12-14% slower. imbl's docs are also off against std: its HashMap is not neck and neck with std's (lookups 1.8x slower), and its OrdMap looked up faster than BTreeMap rather than 2-3x slower.

**Why tier A:** Measured by the perennial project, independent of imbl's authors, with a public harness, pinned versions, raw JSON lines, and CPU, OS and rustc version stated. imbl publishes no numbers of its own.

## Use it when

- You need cheap snapshots of maps, sets or vectors: clone is O(1) and later changes copy only the touched path.
- You are on im or im-rc, which RustSec lists as unmaintained: imbl started as an API-compatible fork of im 15 and is maintained.
- HashMap-heavy persistent workloads: it was the fastest of imbl, im and perennial on HashMap insert, lookup and remove at 100,000 keys.

## Skip it when

- No old version is ever kept: std's HashMap looked up 1.8x faster and removed 3.9x faster.
- Vector concatenation or splitting is hot: perennial did both 14x to 29x faster than imbl.
- MPL-2.0's file-level copyleft is a problem for your project.

## How it is fast

All imbl collections clone in O(1) by sharing nodes behind reference counts and copy only the nodes a change touches; a node owned by one handle is edited in place. Since 2025 its HashMap trie uses linear probing inside nodes and half-width small nodes, which cuts memory and pointer chasing, and its iterators no longer allocate; these are the changes its changelog credits for the speed-up over im. OrdMap was rewritten as a B+tree with node sizes tuned for persistent updates, which shows in clone-then-mutate rather than in plain lookups.

## What it costs

- Values must be Clone, and every update of a shared node copies it.
- Arc reference counts by default (an Rc pointer kind and triomphe::Arc are options).
- Uses unsafe internally: 7.0.1 fixed an off-by-one index check that could lead to invalid memory accesses.

## Problems with the evidence

- The only measurement found is by the perennial project, a competing crate, on one Apple M3 Max; imbl's README and changelog claim significant improvements but publish no numbers.
- The gap depends on size: at 1,000 keys imbl's HashMap lookup was slower than im's and at 1,000,000 keys level with it (from the raw JSON lines), so the 1.36x lookup lead is specific to 100,000 keys.
- u64 keys only; memory use, String keys and the small-collection inline storage are not measured.
- imbl's docs still say HashMap is almost neck and neck with std and OrdMap 2-3x slower than BTreeMap; this run puts its HashMap lookup 1.8x behind std and its OrdMap lookup 1.6x ahead of BTreeMap.

## Evidence

<details>
<summary>26 quotes from the sources, checked 2026-12-08</summary>

> * Significant performance improvements for HashMap/HashSet
>
> — [github.com/jneem/imbl/blob/834c67f1e08c63a4d662a4132425026a4cea7b25…](https://github.com/jneem/imbl/blob/834c67f1e08c63a4d662a4132425026a4cea7b25/README.md)

> * Significant performance improvements for OrdMap/OrdSet
>
> — [github.com/jneem/imbl/blob/834c67f1e08c63a4d662a4132425026a4cea7b25…](https://github.com/jneem/imbl/blob/834c67f1e08c63a4d662a4132425026a4cea7b25/README.md)

> This is originally a fork of the [`im`](https://github.com/bodil/im-rs) crate, which is unmaintained.
>
> — [github.com/jneem/imbl/blob/834c67f1e08c63a4d662a4132425026a4cea7b25…](https://github.com/jneem/imbl/blob/834c67f1e08c63a4d662a4132425026a4cea7b25/README.md)

> neck and neck with its counterpart, while
>
> — [github.com/jneem/imbl/blob/834c67f1e08c63a4d662a4132425026a4cea7b25…](https://github.com/jneem/imbl/blob/834c67f1e08c63a4d662a4132425026a4cea7b25/src/lib.rs)

> currently tends to run 2-3x slower). On
>
> — [github.com/jneem/imbl/blob/834c67f1e08c63a4d662a4132425026a4cea7b25…](https://github.com/jneem/imbl/blob/834c67f1e08c63a4d662a4132425026a4cea7b25/src/lib.rs)

> - Optimize HashMap and HashSet iteration speed (#129)
>
> — [github.com/jneem/imbl/blob/834c67f1e08c63a4d662a4132425026a4cea7b25…](https://github.com/jneem/imbl/blob/834c67f1e08c63a4d662a4132425026a4cea7b25/CHANGELOG.md)

> - OrdMap and OrdSet implementation rewritten as a B+Tree with significant performance improvements (#109)
>
> — [github.com/jneem/imbl/blob/834c67f1e08c63a4d662a4132425026a4cea7b25…](https://github.com/jneem/imbl/blob/834c67f1e08c63a4d662a4132425026a4cea7b25/CHANGELOG.md)

> - Fixed off-by-one index check that could lead to invalid memory accesses. (#164)
>
> — [github.com/jneem/imbl/blob/834c67f1e08c63a4d662a4132425026a4cea7b25…](https://github.com/jneem/imbl/blob/834c67f1e08c63a4d662a4132425026a4cea7b25/CHANGELOG.md)

> On an Apple M3 Max at n = 100,000, Vector concatenation is
>
> — [github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff…](https://github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff1fd249dc63b9cbd61980/README.md)

> Machine: Apple M3 Max, 16 cores, 64 GB, Darwin 27.2.0 arm64, rustc 1.100.0 (0ef1bc386 2026-11-09). Each cell is the median of 5 fresh processes; each process reports the median of 5 timed runs after a warm-up.
>
> — [github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff…](https://github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff1fd249dc63b9cbd61980/README.md)

> | workload | perennial-rc 0.1.0 | im-rc 15.1.0 | im-rc ÷ perennial-rc | perennial 0.1.0 | imbl 7.0.2 | imbl ÷ perennial | im 15.1.0 | im ÷ perennial | std |
>
> — [github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff…](https://github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff1fd249dc63b9cbd61980/README.md)

> | insert | 68.6 ns | 89.6 ns | 1.31× | 68.1 ns | 52.1 ns | 0.76× | 91.4 ns | 1.34× | 36.5 ns |
>
> — [github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff…](https://github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff1fd249dc63b9cbd61980/README.md)

> | lookup | 27.1 ns | 23.4 ns | 0.86× | 27.1 ns | 17.3 ns | 0.64× | 23.5 ns | 0.87× | 9.66 ns |
>
> — [github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff…](https://github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff1fd249dc63b9cbd61980/README.md)

> | remove | 92.2 ns | 136 ns | 1.47× | 93.5 ns | 72.5 ns | 0.77× | 164 ns | 1.75× | 18.5 ns |
>
> — [github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff…](https://github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff1fd249dc63b9cbd61980/README.md)

> | iterate | 3.94 ns | 33.1 ns | 8.41× | 4.00 ns | 6.37 ns | 1.59× | 35.8 ns | 8.96× | 1.33 ns |
>
> — [github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff…](https://github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff1fd249dc63b9cbd61980/README.md)

> | clone-mutate | 777 ns | 1.47 µs | 1.89× | 798 ns | 1.00 µs | 1.26× | 1.50 µs | 1.88× | – |
>
> — [github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff…](https://github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff1fd249dc63b9cbd61980/README.md)

> | insert | 90.6 ns | 116 ns | 1.28× | 91.0 ns | 108 ns | 1.19× | 115 ns | 1.27× | 81.2 ns |
>
> — [github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff…](https://github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff1fd249dc63b9cbd61980/README.md)

> | lookup | 31.9 ns | 38.6 ns | 1.21× | 32.0 ns | 42.7 ns | 1.33× | 38.0 ns | 1.19× | 70.0 ns |
>
> — [github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff…](https://github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff1fd249dc63b9cbd61980/README.md)

> | remove | 101 ns | 114 ns | 1.13× | 100 ns | 114 ns | 1.13× | 117 ns | 1.16× | 84.9 ns |
>
> — [github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff…](https://github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff1fd249dc63b9cbd61980/README.md)

> | iterate | 0.88 ns | 2.35 ns | 2.66× | 0.89 ns | 2.68 ns | 3.01× | 2.35 ns | 2.63× | 3.52 ns |
>
> — [github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff…](https://github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff1fd249dc63b9cbd61980/README.md)

> | clone-mutate | 493 ns | 870 ns | 1.77× | 535 ns | 491 ns | 0.92× | 1.08 µs | 2.02× | – |
>
> — [github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff…](https://github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff1fd249dc63b9cbd61980/README.md)

> | concat | 278 ns | 11.5 µs | 41.49× | 317 ns | 9.09 µs | 28.66× | 11.0 µs | 34.76× | 33.8 ns |
>
> — [github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff…](https://github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff1fd249dc63b9cbd61980/README.md)

> | push-back | 2.28 ns | 2.98 ns | 1.31× | 2.77 ns | 5.25 ns | 1.90× | 4.88 ns | 1.76× | 1.53 ns |
>
> — [github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff…](https://github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff1fd249dc63b9cbd61980/README.md)

> | backtrack | 339 ns | 494 ns | 1.46× | 340 ns | 391 ns | 1.15× | 652 ns | 1.92× | 15.2 µs |
>
> — [github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff…](https://github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff1fd249dc63b9cbd61980/README.md)

> im = "=15.1.0"
>
> — [github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff…](https://github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff1fd249dc63b9cbd61980/bench/Cargo.toml)

> Recommended alternative: imbl is a maintained fork of this crate
>
> — [rustsec.org/advisories/RUSTSEC-2026-0248.html](https://rustsec.org/advisories/RUSTSEC-2026-0248.html)

</details>
