# node-replication (NUMA-replicated data structures)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Concurrent maps](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟡 stale

> Turns a sequential data structure into a NUMA-aware concurrent one by replicating it per node behind an operation log; charts show big wins on a 4-socket box.

| | |
|---|---|
| **Beats** | RwLock<HashMap> (std), dashmap 4, chashmap, flurry and liburcu's lock-free hash table |
| **Claimed result** | Charts only: on 192 threads over 4 NUMA nodes with 67M 8-byte entries, NR's throughput is shown well above every baseline at 0% and 10% writes; the README says it is often better than, or competitive with, fine-grained locking or lock-free implementations |
| **Workload** | Hash table pre-filled with 67M entries (8-byte keys and values), uniform random keys, 0%, 10% and 80% write ratios, 1 to 192 threads |
| **Metric** | throughput (million elements per second) |
| **Hardware** | 4 NUMA nodes, 192 hardware threads (chart files are named skylake4x) |
| **Toolchain** | nightly Rust |
| **Last commit** | 2022-11-30 |
| **Platforms** | x86-64 Linux; no_std; nightly compiler |
| **Install** | cargo add node-replication |
| **Links** | [repository](https://github.com/vmware/node-replication) · [documentation](https://docs.rs/node-replication) · [benchmark](https://github.com/vmware/node-replication/blob/57075c3ddaaab1098d3ec0c2b7d01cb3b57e1ac7/README.md) |

## Verdict

The README's charts show a node-replicated std HashMap far ahead of RwLock<HashMap>, dashmap, chashmap, flurry and urcu on a 4-socket, 192-thread Skylake machine with 67M entries, at 0%, 10% and 80% writes. The evidence is chart-only, and the setup suits replication: every baseline table is filled by one thread, so its memory sits on one NUMA node, while NR keeps a replica per node at four times the memory. In the 80% write panel chashmap stays within reach of NR, and at low thread counts several baselines are ahead. The dashmap version is from 2021, the crate needs nightly, and nothing has been released since 0.1.1 in September 2021.

**Why tier D:** Chart-only first-party results; the benchmark harness is in the repository but no numbers are published in text.

## Use it when

- Multi-socket servers with a data structure larger than L3 and mixed read/write traffic
- Kernels or runtimes (as in NrOS) that need a sequential structure made concurrent safely

## Skip it when

- Single-socket machines, where replication buys little
- Memory is tight: footprint multiplies by the number of replicas
- You need stable Rust

## How it is fast

Each NUMA node holds its own replica; writes are batched by a flat-combining thread into a shared log and replayed per replica, so reads stay node-local and never contend on remote cache lines.

## What it costs

- Memory x replicas
- Write latency includes log combining
- Nightly-only

## Problems with the evidence

- Chart-only evidence
- Baselines populated by a single thread, so their memory is on one NUMA node
- dashmap 4.0.2 and other 2021-era baselines

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> The library often makes your single-threaded implementation work better than, or competitive with fine-grained locking or lock free implementations of the same data-structure.
>
> — [github.com/vmware/node-replication/blob/57075c3ddaaab1098d3ec0c2b7d…](https://github.com/vmware/node-replication/blob/57075c3ddaaab1098d3ec0c2b7d01cb3b57e1ac7/README.md)

> The figures show a benchmark using hash tables pre-filled with 67M entires (8 byte keys and values) and uses a uniform key distribution for operations.
>
> — [github.com/vmware/node-replication/blob/57075c3ddaaab1098d3ec0c2b7d…](https://github.com/vmware/node-replication/blob/57075c3ddaaab1098d3ec0c2b7d01cb3b57e1ac7/README.md)

> graph, we vary the write ratio (x-axis) with 192 threads. The system has 4 NUMA nodes, so it uses 4 replicas
>
> — [github.com/vmware/node-replication/blob/57075c3ddaaab1098d3ec0c2b7d…](https://github.com/vmware/node-replication/blob/57075c3ddaaab1098d3ec0c2b7d01cb3b57e1ac7/README.md)

> On the left graphs, different write ratios (0%, 10% and 80%) are shown.
>
> — [github.com/vmware/node-replication/blob/57075c3ddaaab1098d3ec0c2b7d…](https://github.com/vmware/node-replication/blob/57075c3ddaaab1098d3ec0c2b7d01cb3b57e1ac7/README.md)

> memory foot-print is multiplied with the amount of NUMA nodes in the system).
>
> — [github.com/vmware/node-replication/blob/57075c3ddaaab1098d3ec0c2b7d…](https://github.com/vmware/node-replication/blob/57075c3ddaaab1098d3ec0c2b7d01cb3b57e1ac7/README.md)

> The library works with `no_std` and currently requires a nightly rust compiler.
>
> — [github.com/vmware/node-replication/blob/57075c3ddaaab1098d3ec0c2b7d…](https://github.com/vmware/node-replication/blob/57075c3ddaaab1098d3ec0c2b7d01cb3b57e1ac7/README.md)

> let storage = dashmap::DashMap::with_capacity(INITIAL_CAPACITY);         for i in 0..INITIAL_CAPACITY {             storage.insert(i as u64, (i + 1) as u64);
>
> — [github.com/vmware/node-replication/blob/57075c3ddaaab1098d3ec0c2b7d…](https://github.com/vmware/node-replication/blob/57075c3ddaaab1098d3ec0c2b7d01cb3b57e1ac7/node-replication/benches/hashmap/hashmap_comparisons.rs)

> dashmap = "4.0.2"
>
> — [github.com/vmware/node-replication/blob/57075c3ddaaab1098d3ec0c2b7d…](https://github.com/vmware/node-replication/blob/57075c3ddaaab1098d3ec0c2b7d01cb3b57e1ac7/node-replication/Cargo.toml)

</details>
