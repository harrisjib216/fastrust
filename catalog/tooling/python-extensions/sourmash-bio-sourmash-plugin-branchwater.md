# sourmash_plugin_branchwater (multithreaded sourmash commands)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3 extension for the sourmash Python CLI)` · `AGPL-3.0` · 🟢 active

> Multithreaded Rust versions of sourmash sketch, search and gather; the one published example is 20x faster gather on 64 cores, short of the 'hundreds to thousands of times' in its docs.

| | |
|---|---|
| **Beats** | sourmash v4 (Python CLI over its Rust core, single-threaded), e.g. sourmash gather v4.8.6 |
| **Claimed result** | gather of SRR606249 against GTDB rs214: sourmash v4.8.6 40 minutes and 14 GB vs fastgather on 64 cores 2 minutes and 2 GB (20x wall time, 7x less memory, derived from page data). Stated generally: hundreds to thousands of times faster and 10-50x lower memory (docs); 10-100x faster and 10x lower memory (README). |
| **Workload** | Metagenome decomposition (gather) of the SRR606249 mock-community metagenome against the GTDB rs214 database; the plugin also covers sketching, search and pairwise comparison, with no published numbers for those. |
| **Metric** | time |
| **Hardware** | 64 cores (machine not stated) |
| **Measured** | 2024-02 |
| **Last commit** | 2026-11-10 |
| **Platforms** | Python wheels on PyPI and packages on conda-forge |
| **Install** | conda install sourmash_plugin_branchwater (or pip install sourmash_plugin_branchwater) |
| **Links** | [repository](https://github.com/sourmash-bio/sourmash_plugin_branchwater) · [documentation](https://github.com/sourmash-bio/sourmash_plugin_branchwater/blob/4a295db28eb352470aefab7ae4e1487a165ac49d/doc/README.md) · [benchmark](https://github.com/sourmash-bio/sourmash_plugin_branchwater/blob/4a295db28eb352470aefab7ae4e1487a165ac49d/doc/README.md) |

## Verdict

The docs say the plugin commands are 'hundreds to thousands of times faster', and the README says 10-100x, but the only worked example is gather: 40 minutes with sourmash v4.8.6 vs 2 minutes with fastgather on 64 cores, 20x in wall time with less memory (14 GB to 2 GB). That is a real wall-time win, but well under the headline, and it comes mostly from using 64 cores against one.

**Why tier C:** First-party documentation with a single example; no hardware beyond the core count, no versions of the plugin, no commands and no repeated runs.

## Use it when

- You run sourmash gather, search or sketch over many metagenomes or large databases on a multi-core machine
- Memory for gather against GTDB-scale databases is a constraint

## Skip it when

- You need sourmash features or input/output formats the plugin does not support yet
- You run on one or a few cores, where the published 64-core figure says little

## How it is fast

It implements the higher-level commands in Rust on top of sourmash's Rust core and runs them across threads with rayon, instead of driving the core from single-threaded Python. Some commands also use a RocksDB inverted index for containment search.

## What it costs

- Inputs are more restricted than native sourmash commands and some outputs use a different format
- Prototype status: not all sourmash features are available
- AGPL-3.0 license

## Problems with the evidence

- One example only, with no command lines, hardware or plugin version
- The 20x compares 64 cores with a single-threaded baseline, so per core it is not faster
- The README (10-100x) and the docs (hundreds to thousands of times) disagree on the size of the speedup
- First-party: the plugin and sourmash have the same maintainers

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-08</summary>

> These commands are typically hundreds to thousands of times faster, and 10-50x lower memory, than the current sourmash code.
>
> — [github.com/sourmash-bio/sourmash_plugin_branchwater/blob/4a295db28e…](https://github.com/sourmash-bio/sourmash_plugin_branchwater/blob/4a295db28eb352470aefab7ae4e1487a165ac49d/doc/README.md)

> For example, a `gather` of SRR606249 with sourmash v4.8.6 against GTDB rs214 takes 40 minutes and 14 GB of RAM, while `fastgather` with 64 cores takes only 2 minutes and 2 GB of RAM.
>
> — [github.com/sourmash-bio/sourmash_plugin_branchwater/blob/4a295db28e…](https://github.com/sourmash-bio/sourmash_plugin_branchwater/blob/4a295db28eb352470aefab7ae4e1487a165ac49d/doc/README.md)

> The main *drawback* to these plugin commands is that their inputs are more restricted than the native sourmash commands, and in some cases their outputs are in a different format.
>
> — [github.com/sourmash-bio/sourmash_plugin_branchwater/blob/4a295db28e…](https://github.com/sourmash-bio/sourmash_plugin_branchwater/blob/4a295db28eb352470aefab7ae4e1487a165ac49d/doc/README.md)

> As a result it provides some of the same functionality as sourmash, but 10-100x faster and in 10x lower memory.
>
> — [github.com/sourmash-bio/sourmash_plugin_branchwater/blob/4a295db28e…](https://github.com/sourmash-bio/sourmash_plugin_branchwater/blob/4a295db28eb352470aefab7ae4e1487a165ac49d/README.md)

> sourmash v4 and lower work in single-threaded mode with Python containers.
>
> — [github.com/sourmash-bio/sourmash_plugin_branchwater/blob/4a295db28e…](https://github.com/sourmash-bio/sourmash_plugin_branchwater/blob/4a295db28eb352470aefab7ae4e1487a165ac49d/README.md)

> This code is still in prototype mode, and does not have all of the features of sourmash.
>
> — [github.com/sourmash-bio/sourmash_plugin_branchwater/blob/4a295db28e…](https://github.com/sourmash-bio/sourmash_plugin_branchwater/blob/4a295db28eb352470aefab7ae4e1487a165ac49d/README.md)

</details>
