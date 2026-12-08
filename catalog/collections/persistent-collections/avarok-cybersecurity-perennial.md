# perennial (im-compatible persistent collections)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Persistent collections](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> im-compatible persistent collections with an RRB Vector; concatenates 28.7x faster than imbl, but its HashMap inserts, lookups and removes are slower than imbl's.

| | |
|---|---|
| **Beats** | imbl 7.0.2, the maintained fork of im, and im / im-rc 15.1.0, each with its default hasher and pointer kind |
| **Claimed result** | n = 100,000 on an Apple M3 Max, ns per operation, perennial 0.1.0 vs imbl 7.0.2 (imbl ÷ perennial): Vector concat 317 ns vs 9.09 µs (28.66×), split-join 1.42 µs vs 20.2 µs (14.28×), index-random 2.72 vs 7.25 ns (2.67×), iterate 0.15 vs 0.86 ns (5.77×); HashMap insert 68.1 vs 52.1 ns (0.76×), lookup 27.1 vs 17.3 ns (0.64×), remove 93.5 vs 72.5 ns (0.77×), iterate 4.00 vs 6.37 ns (1.59×), clone-mutate 798 ns vs 1.00 µs (1.26×); OrdMap insert 91.0 vs 108 ns (1.19×), lookup 32.0 vs 42.7 ns (1.33×), iterate 0.89 vs 2.68 ns (3.01×), clone-mutate 535 vs 491 ns (0.92×). perennial-rc vs im-rc 15.1.0: Vector concat 41.49×, HashMap iterate 8.41×, HashMap lookup 0.86×. std for reference: Vec concat 33.8 ns, HashMap lookup 9.66 ns. |
| **Workload** | Shuffled u64 keys from a fixed seed at n = 1,000, 100,000 and 1,000,000 (the README tables show 100,000). insert builds a map by n inserts; lookup and remove touch every key; iterate sums all values; clone-mutate clones the map then makes 10 inserts, n/10 times, keeping every version alive. Vector concat appends 1,000 vectors of n/1,000 elements in turn; split-join splits at a random point and rejoins, 1,000 rounds. A resolver-shaped trace clones an OrdSet and a HashMap every 4 steps. One cell per process after a warm-up. |
| **Metric** | time (ns per operation; median of 5 processes, each the median of 5 runs) |
| **Hardware** | Apple M3 Max, 16 cores, 64 GB |
| **OS** | macOS (Darwin 27.2.0 arm64) |
| **Toolchain** | rustc 1.100.0 (2026-11-09); release profile with codegen-units = 1 and lto = "thin" |
| **Measured** | 2026-12-01 |
| **Last commit** | 2026-12-01 |
| **Platforms** | All Rust targets; no_std with alloc (HashMap and HashSet then need an explicit hasher); MSRV 1.85 |
| **Install** | cargo add perennial (Arc, like im) or cargo add perennial-rc (Rc, like im-rc); or keep your code and rename the dependency: im-rc = { package = "perennial-rc", version = "0.1" } |
| **Links** | [repository](https://github.com/Avarok-Cybersecurity/perennial) · [documentation](https://docs.rs/perennial) · [benchmark](https://github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff1fd249dc63b9cbd61980/README.md#benchmarks) |

## Verdict

The Vector headline holds: at 100,000 elements concatenation ran 28.66x faster than imbl and split-and-rejoin 14.28x, with indexing and iteration 2.1x to 5.8x faster, and OrdMap was 1.13x to 3.01x faster on plain operations. But against imbl, the maintained default, HashMap insert, lookup and remove were slower (0.64x to 0.77x), OrdMap clone-then-mutate was a tie, and std's collections beat all of them whenever no old version is kept. Every number is the authors' own, from one machine, for a crate published six days before this check.

**Why tier A:** First-party, but the harness, pinned contender versions and raw JSON lines are public, the README states CPU, OS and rustc version, the release profile is in the repository, and each cell is the median of 5 processes.

## Use it when

- You use im or im-rc, which RustSec now lists as unmaintained, and want a drop-in replacement with no unsafe code: one Cargo.toml line renames the dependency.
- Workloads heavy on Vector concatenation, splitting, indexing or iteration, or on OrdMap.
- Clone-then-modify patterns such as backtracking search, where many versions stay alive.

## Skip it when

- HashMap point operations dominate and you can use imbl: imbl was 1.31x faster at insert, 1.57x at lookup and 1.29x at remove at 100,000 keys.
- No old version is kept: std's Vec, HashMap and BTreeMap were faster at almost everything.
- You need a track record: 0.1.0 appeared on crates.io on 2026-12-02 and has no independent benchmarks or production users yet.

## How it is fast

Vector is an RRB tree with head and tail buffers: push_back fills an owned tail chunk and touches the tree once per chunk, nodes carry a size table only after a concatenation makes them uneven, and concatenation and splitting rebalance O(log n) nodes instead of moving elements one by one, which is where the 14x to 29x comes from. Sequential indexing and iteration cache the current leaf. OrdMap is a B+tree with 64-entry leaves and 32-way branches, and inserts and removes edit uniquely owned nodes in place. HashMap is a CHAMP-style trie with nodes sized to their populated slots. Clone is one reference-count increment for every type.

## What it costs

- The Arc flavour (perennial) pays atomic reference counts; perennial-rc avoids them but cannot cross threads.
- Deliberate behaviour differences from im 15.1: union keeps self's values, Vector::sort is stable, OrdMap::range(..).len() is the range's length, type parameters are invariant.
- No inline storage for small collections, and the pool feature is accepted but allocates normally.

## Problems with the evidence

- Every number is the authors' own, from one Apple M3 Max on one day; the raw lines record 1-minute load averages from 2.64 to 5.73 at the start of cells, and the harness only requires the load to be under 6.
- The published tables use u64 keys only; a String-key variant is described in the method but not shown.
- Concat appends 100-element vectors at n = 100,000, so std's Vec::append (33.8 ns) still beat perennial (317 ns); persistence, not raw speed, is the reason to use any of these.
- Memory use per element, Arc contention across threads and the small-collection inline storage that im and imbl have are not measured, as the README says.
- The README still says 0.1.0 is not yet on crates.io; it was published there on 2026-12-02.

## Evidence

<details>
<summary>30 quotes from the sources, checked 2026-12-08</summary>

> On an Apple M3 Max at n = 100,000, Vector concatenation is
>
> — [github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff…](https://github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff1fd249dc63b9cbd61980/README.md)

> Machine: Apple M3 Max, 16 cores, 64 GB, Darwin 27.2.0 arm64, rustc 1.100.0 (0ef1bc386 2026-11-09). Each cell is the median of 5 fresh processes; each process reports the median of 5 timed runs after a warm-up.
>
> — [github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff…](https://github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff1fd249dc63b9cbd61980/README.md)

> | workload | perennial-rc 0.1.0 | im-rc 15.1.0 | im-rc ÷ perennial-rc | perennial 0.1.0 | imbl 7.0.2 | imbl ÷ perennial | im 15.1.0 | im ÷ perennial | std |
>
> — [github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff…](https://github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff1fd249dc63b9cbd61980/README.md)

> | concat | 278 ns | 11.5 µs | 41.49× | 317 ns | 9.09 µs | 28.66× | 11.0 µs | 34.76× | 33.8 ns |
>
> — [github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff…](https://github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff1fd249dc63b9cbd61980/README.md)

> | split-join | 1.39 µs | 22.4 µs | 16.17× | 1.42 µs | 20.2 µs | 14.28× | 23.4 µs | 16.54× | 10.7 µs |
>
> — [github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff…](https://github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff1fd249dc63b9cbd61980/README.md)

> | index-random | 2.72 ns | 7.00 ns | 2.57× | 2.72 ns | 7.25 ns | 2.67× | 7.12 ns | 2.62× | 0.66 ns |
>
> — [github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff…](https://github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff1fd249dc63b9cbd61980/README.md)

> | iterate | 0.15 ns | 0.87 ns | 5.74× | 0.15 ns | 0.86 ns | 5.77× | 0.86 ns | 5.73× | 0.08 ns |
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

> | iterate | 0.88 ns | 2.35 ns | 2.66× | 0.89 ns | 2.68 ns | 3.01× | 2.35 ns | 2.63× | 3.52 ns |
>
> — [github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff…](https://github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff1fd249dc63b9cbd61980/README.md)

> | clone-mutate | 493 ns | 870 ns | 1.77× | 535 ns | 491 ns | 0.92× | 1.08 µs | 2.02× | – |
>
> — [github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff…](https://github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff1fd249dc63b9cbd61980/README.md)

> imbl 7.0.2 is faster at insert (1.31×), lookup (1.57×) and remove (1.29×) at n = 100,000,
>
> — [github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff…](https://github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff1fd249dc63b9cbd61980/README.md)

> is a tie (0.92× at 100,000, 0.97× at 1,000, 1.03× at 1,000,000).
>
> — [github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff…](https://github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff1fd249dc63b9cbd61980/README.md)

> **std is faster** whenever no version is kept:
>
> — [github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff…](https://github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff1fd249dc63b9cbd61980/README.md)

> **Status.** Version 0.1.0, not yet on crates.io.
>
> — [github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff…](https://github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff1fd249dc63b9cbd61980/README.md)

> | `Vector::sort` | unstable | stable |
>
> — [github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff…](https://github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff1fd249dc63b9cbd61980/README.md)

> and the im-rc/imbl inline-storage
>
> — [github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff…](https://github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff1fd249dc63b9cbd61980/README.md)

> "load1":5.73
>
> — [github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff…](https://github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff1fd249dc63b9cbd61980/bench/results/2026-12-01-apple-m3-max.jsonl)

> "load1":2.64
>
> — [github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff…](https://github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff1fd249dc63b9cbd61980/bench/results/2026-12-01-apple-m3-max.jsonl)

> Runs only when the 1-minute load is under 6
>
> — [github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff…](https://github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff1fd249dc63b9cbd61980/docs/design/06-bench.md)

> concat and split in O(log n)** by the RRB rebalancing rule with a bounded search error.
>
> — [github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff…](https://github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff1fd249dc63b9cbd61980/docs/design/03-speed.md)

> imbl = "=7.0.2"
>
> — [github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff…](https://github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff1fd249dc63b9cbd61980/bench/Cargo.toml)

> codegen-units = 1 lto = "thin"
>
> — [github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff…](https://github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff1fd249dc63b9cbd61980/bench/Cargo.toml)

> pub(crate) const LEAF_MAX: usize = 64;
>
> — [github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff…](https://github.com/Avarok-Cybersecurity/perennial/blob/24965dc6ce5fa2db85ff1fd249dc63b9cbd61980/crates/perennial/src/generic/ordmap/node.rs)

> The im crate is unmaintained; all versions are affected.
>
> — [rustsec.org/advisories/RUSTSEC-2026-0248.html](https://rustsec.org/advisories/RUSTSEC-2026-0248.html)

</details>
