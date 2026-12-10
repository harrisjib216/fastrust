# patricia_tree (PatriciaSet/PatriciaMap)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Maps and sets](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Radix-tree set and map that stored 13.4M Wikipedia titles in 424 MB vs 978 MB for HashSet, but took about 7x longer to build.

| | |
|---|---|
| **Beats** | std HashSet<String> and BTreeSet<String> |
| **Claimed result** | Wikipedia titles: peak RSS 424 MB vs 978 MB (HashSet) and 1,086 MB (BTreeSet); elapsed 1:12.55 vs 0:10.23 and 0:10.90. Google 5-gram: 218 MB vs 1,089 MB and 920 MB; elapsed 0:25.62 vs 0:08.36 and 0:06.85. |
| **Workload** | Insert every line of a 271 MB Wikipedia title list (13,450,823 lines) or a 331 MB Google Books 5-gram file (9,814,743 lines) into each set, measured with /usr/bin/time around cargo run --release. |
| **Metric** | peak memory (max RSS) and elapsed time |
| **Toolchain** | cargo run --release |
| **Measured** | 2017-09 |
| **Last commit** | 2026-09-19 |
| **Platforms** | All Rust targets; MSRV 1.85 |
| **Install** | cargo add patricia_tree |
| **Links** | [repository](https://github.com/sile/patricia_tree) · [documentation](https://docs.rs/patricia_tree) · [benchmark](https://github.com/sile/patricia_tree/blob/f959e447722792af0bd891a16376e1cd591f4bb9/README.md) |

## Verdict

The memory claim holds on the README's own runs: 13.45 million Wikipedia titles took 424 MB in a PatriciaSet against 978 MB in a HashSet and 1,086 MB in a BTreeSet, and Google 5-grams 218 MB against 1,089 and 920 MB. But inserting them was far slower: 1:12.55 against 0:10.23 for HashSet on the titles (about 7x), and 0:25.62 against 0:06.85 for BTreeSet on the 5-grams. The numbers date from the crate's 2017 0.1 era.

**Why tier C:** First-party; the example program and the public input files are named, so it can be rerun, but there is no hardware, compiler or date, and the timings come from /usr/bin/time around cargo run.

## Use it when

- Memory is the constraint and keys share long prefixes (paths, URLs, titles, n-grams)
- You need prefix queries (common_prefixes, iteration under a prefix) as well as membership

## Skip it when

- Insert or lookup speed matters more than memory: HashSet and BTreeSet built the same sets 3-7x faster
- Keys are short or random, so there is little prefix sharing to exploit

## How it is fast

Keys that share a prefix share one path of nodes, so a highly redundant key set (titles, URLs, n-grams) stores each common prefix once instead of once per String, and there is no hash-table slack to pay for. The cost is pointer-chasing and node splitting on every insert and lookup.

## What it costs

- Several times slower inserts than std's sets on these inputs

## Problems with the evidence

- The project's benchmark output dates from 2017 (insert_lines 0.1.0) and the project has not rerun it on current releases
- Elapsed times include cargo's startup inside /usr/bin/time and are single runs
- The project publishes no lookup benchmark, only bulk insertion
- A competing radix trie's criterion smoke run (iradix 0.3.0 benches, 2026, sample size 10, hardware not stated, patricia_tree 0.10) measured no memory but found PatriciaMap slower than BTreeMap at 10,000 keys: building took 17.1 ms against 1.53 ms on random 16-byte keys and 2.36 ms against 1.35 ms on path-like keys, and hits took 10.5 ms against 1.08 ms and 1.66 ms against 829 µs

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-10</summary>

> Memory-efficient data structures based on patricia tree (a.k.a, radix tree).
>
> — [github.com/sile/patricia_tree/blob/f959e447722792af0bd891a16376e1cd…](https://github.com/sile/patricia_tree/blob/f959e447722792af0bd891a16376e1cd591f4bb9/README.md)

> insert_lines 0.1.0
>
> — [github.com/sile/patricia_tree/blob/f959e447722792af0bd891a16376e1cd…](https://github.com/sile/patricia_tree/blob/f959e447722792af0bd891a16376e1cd591f4bb9/README.md)

> 271M    enwiki-latest-all-titles-in-ns0
>
> — [github.com/sile/patricia_tree/blob/f959e447722792af0bd891a16376e1cd…](https://github.com/sile/patricia_tree/blob/f959e447722792af0bd891a16376e1cd591f4bb9/README.md)

> --kind hash < enwiki-latest-all-titles-in-ns0 # LINES: 13450823 # ELAPSED: 0:10.23 # MEMORY: 1001548  // 978 MB
>
> — [github.com/sile/patricia_tree/blob/f959e447722792af0bd891a16376e1cd…](https://github.com/sile/patricia_tree/blob/f959e447722792af0bd891a16376e1cd591f4bb9/README.md)

> --kind btree < enwiki-latest-all-titles-in-ns0 # LINES: 13450823 # ELAPSED: 0:10.90 # MEMORY: 1112068  // 1,086 MB
>
> — [github.com/sile/patricia_tree/blob/f959e447722792af0bd891a16376e1cd…](https://github.com/sile/patricia_tree/blob/f959e447722792af0bd891a16376e1cd591f4bb9/README.md)

> --kind patricia < enwiki-latest-all-titles-in-ns0 # LINES: 13450823 # ELAPSED: 1:12.55 # MEMORY: 434340   // 424 MB
>
> — [github.com/sile/patricia_tree/blob/f959e447722792af0bd891a16376e1cd…](https://github.com/sile/patricia_tree/blob/f959e447722792af0bd891a16376e1cd591f4bb9/README.md)

> 331M    googlebooks-eng-all-5gram-20120701-0
>
> — [github.com/sile/patricia_tree/blob/f959e447722792af0bd891a16376e1cd…](https://github.com/sile/patricia_tree/blob/f959e447722792af0bd891a16376e1cd591f4bb9/README.md)

> --kind hash < googlebooks-eng-all-5gram-20120701-0 # LINES: 9814743 # ELAPSED: 0:08.36 # MEMORY: 1115544  // 1,089 MB
>
> — [github.com/sile/patricia_tree/blob/f959e447722792af0bd891a16376e1cd…](https://github.com/sile/patricia_tree/blob/f959e447722792af0bd891a16376e1cd591f4bb9/README.md)

> --kind btree < googlebooks-eng-all-5gram-20120701-0 # LINES: 9814743 # ELAPSED: 0:06.85 # MEMORY: 942236   // 920 MB
>
> — [github.com/sile/patricia_tree/blob/f959e447722792af0bd891a16376e1cd…](https://github.com/sile/patricia_tree/blob/f959e447722792af0bd891a16376e1cd591f4bb9/README.md)

> --kind patricia < googlebooks-eng-all-5gram-20120701-0 # LINES: 9814743 # ELAPSED: 0:25.62 # MEMORY: 223616   // 218 MB
>
> — [github.com/sile/patricia_tree/blob/f959e447722792af0bd891a16376e1cd…](https://github.com/sile/patricia_tree/blob/f959e447722792af0bd891a16376e1cd591f4bb9/README.md)

> Median times from a **reduced-sample smoke run** (`--sample-size 10 --measurement-time 1`), so treat them as **indicative**
>
> — [github.com/al8n/iradix/blob/9e79cbbd69b0318424027fac23f3832b1be1c1c…](https://github.com/al8n/iradix/blob/9e79cbbd69b0318424027fac23f3832b1be1c1c9/benches/README.md)

> ### `insert` — build the map
>
> — [github.com/al8n/iradix/blob/9e79cbbd69b0318424027fac23f3832b1be1c1c…](https://github.com/al8n/iradix/blob/9e79cbbd69b0318424027fac23f3832b1be1c1c9/benches/README.md)

> | patricia_tree | 1.13 ms | 17.1 ms | 193 µs | 2.36 ms |
>
> — [github.com/al8n/iradix/blob/9e79cbbd69b0318424027fac23f3832b1be1c1c…](https://github.com/al8n/iradix/blob/9e79cbbd69b0318424027fac23f3832b1be1c1c9/benches/README.md)

> | BTreeMap | **103 µs** | **1.53 ms** | **114 µs** | **1.35 ms** |
>
> — [github.com/al8n/iradix/blob/9e79cbbd69b0318424027fac23f3832b1be1c1c…](https://github.com/al8n/iradix/blob/9e79cbbd69b0318424027fac23f3832b1be1c1c9/benches/README.md)

> | patricia_tree | 792 µs | 10.5 ms | 129 µs | 1.66 ms |
>
> — [github.com/al8n/iradix/blob/9e79cbbd69b0318424027fac23f3832b1be1c1c…](https://github.com/al8n/iradix/blob/9e79cbbd69b0318424027fac23f3832b1be1c1c9/benches/README.md)

> | BTreeMap | 67 µs | 1.08 ms | 76 µs | 829 µs |
>
> — [github.com/al8n/iradix/blob/9e79cbbd69b0318424027fac23f3832b1be1c1c…](https://github.com/al8n/iradix/blob/9e79cbbd69b0318424027fac23f3832b1be1c1c9/benches/README.md)

> **`patricia_tree`** degrades ~10–50× on low-shared-prefix random keys
>
> — [github.com/al8n/iradix/blob/9e79cbbd69b0318424027fac23f3832b1be1c1c…](https://github.com/al8n/iradix/blob/9e79cbbd69b0318424027fac23f3832b1be1c1c9/benches/README.md)

> patricia_tree = "0.10"
>
> — [github.com/al8n/iradix/blob/9e79cbbd69b0318424027fac23f3832b1be1c1c…](https://github.com/al8n/iradix/blob/9e79cbbd69b0318424027fac23f3832b1be1c1c9/Cargo.toml)

</details>
