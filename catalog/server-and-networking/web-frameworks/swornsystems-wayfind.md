# wayfind (HTTP path router)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Web frameworks](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Radix-tree HTTP path router with inline and multi-segment wildcards; its own benchmarks show it beating matchit by about 1.3x, matchit's show the reverse.

| | |
|---|---|
| **Beats** | matchit (axum's router), with path-tree, xitca-router, ntex-router, route-recognizer and actix-router as further references |
| **Claimed result** | wayfind README, 130 templates / 130 paths, default mode: wayfind 89.8 µs vs matchit 121.3 µs on x86_64 (127.3 vs 162.7 µs on aarch64), actix-router 35.1 ms; 320 templates / 80 paths: 57.4 µs vs matchit 87.2 µs. matchit README (wayfind 0.8): matchit 2.4456 µs vs wayfind 4.9539 µs. |
| **Workload** | Matching every path once in a router of 130 routes (matchit's GitHub API set) and of 320 templates with 80 paths (path-tree's set), extracting parameters |
| **Metric** | time per full set of lookups; allocations and memory |
| **Hardware** | Not named (x86_64 and aarch64 columns) |
| **Last commit** | 2026-12-02 |
| **Platforms** | Any Rust target; MSRV 1.88; no unsafe |
| **Install** | cargo add wayfind |
| **Links** | [repository](https://github.com/SwornSystems/wayfind) · [documentation](https://docs.rs/wayfind) · [benchmark](https://github.com/SwornSystems/wayfind/blob/cfa603e35dd8ca7fb809e85c2e67a05a1a12a9ee/README.md) |

## Verdict

wayfind's README puts it 26-35% ahead of matchit (89.8 vs 121.3 µs for 130 lookups on x86_64), but matchit's README, measuring wayfind 0.8 in January 2025, has wayfind at 4.95 µs against matchit's 2.45 µs, half the speed. The two suites disagree by an order of magnitude on absolute times, so neither settles 'fastest Rust router'.

**Why tier C:** First-party tables backed by public benches and a live CodSpeed page, but the README names only x86_64 and aarch64, not the machines, and gives no toolchain or date; the competing first-party suite disagrees.

## Use it when

- You need routing features matchit lacks, such as inline parameters (<a>.<b>) and wildcards in the middle of a path
- You want a zero-allocation match with no unsafe code

## Skip it when

- You are on axum and matchit's routing is enough; the speed difference is unsettled and small in absolute terms
- You rely on percent-decoding in the router, which wayfind leaves to you

## How it is fast

Templates are compiled into a radix tree whose static, dynamic and wildcard nodes are tried in a fixed priority order, and matching returns parameters as slices of the path with zero allocations.

## What it costs

- Lazy parameters consume as little of the path as possible, which changes which route wins for some overlapping templates

## Problems with the evidence

- The two projects' benchmarks disagree on which router is faster, and matchit's comparison used the older wayfind 0.8
- Absolute times differ by about 18x between the two suites for the same 130-route workload
- Machines, toolchain and date are not given in wayfind's README

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-08</summary>

> `wayfind` is the fastest Rust router according to our benchmarks. It achieves this without compromising on features. In fact, it offers more routing capabilities than most Rust routers in use.
>
> — [github.com/SwornSystems/wayfind/blob/cfa603e35dd8ca7fb809e85c2e67a0…](https://github.com/SwornSystems/wayfind/blob/cfa603e35dd8ca7fb809e85c2e67a05a1a12a9ee/README.md)

> `wayfind` is competitive with the fastest Rust routers across all benchmarks we run.
>
> — [github.com/SwornSystems/wayfind/blob/cfa603e35dd8ca7fb809e85c2e67a0…](https://github.com/SwornSystems/wayfind/blob/cfa603e35dd8ca7fb809e85c2e67a05a1a12a9ee/README.md)

> See the live results at: https://app.codspeed.io/SwornSystems/wayfind/benchmarks  ### `matchit` inspired benches  In a router of 130 templates, benchmark matching 130 paths.  #### Default  | Library          | `x86_64` | `aarch64` | Allocs |   Memory | |:-----------------|---------:|----------:|-------:|---------:| | wayfind          |  89.8 µs |  127.3 µs |      0 |      0 B | | matchit          …
>
> — [github.com/SwornSystems/wayfind/blob/cfa603e35dd8ca7fb809e85c2e67a0…](https://github.com/SwornSystems/wayfind/blob/cfa603e35dd8ca7fb809e85c2e67a05a1a12a9ee/README.md)

> ### `path-tree` inspired benches  In a router of 320 templates, benchmark matching 80 paths.  #### Default  | Library          | `x86_64` | `aarch64` | Allocs |   Memory | |:-----------------|---------:|----------:|-------:|---------:| | wayfind          |  57.4 µs |   77.1 µs |      0 |      0 B | | matchit          |  87.2 µs |  113.9 µs |     81 | 10.36 KB | | xitca-router     |  95.2 µs |  125…
>
> — [github.com/SwornSystems/wayfind/blob/cfa603e35dd8ca7fb809e85c2e67a0…](https://github.com/SwornSystems/wayfind/blob/cfa603e35dd8ca7fb809e85c2e67a05a1a12a9ee/README.md)

> ```text Compare Routers/matchit  time:   [2.4451 µs 2.4456 µs 2.4462 µs]  Compare Routers/gonzales time:   [4.2618 µs 4.2632 µs 4.2646 µs]  Compare Routers/path-tree time:   [4.8666 µs 4.8696 µs 4.8728 µs]  Compare Routers/wayfind time:   [4.9440 µs 4.9539 µs 4.9668 µs]  Compare Routers/route-recognizer time:   [49.203 µs 49.214 µs 49.226 µs]  Compare Routers/routefinder time:   [70.598 µs 70.636 …
>
> — [github.com/ibraheemdev/matchit/blob/4b5a2c356022f544187d6e67325d8e9…](https://github.com/ibraheemdev/matchit/blob/4b5a2c356022f544187d6e67325d8e98dd7f11ca/README.md)

> wayfind = "0.8"
>
> — [github.com/ibraheemdev/matchit/blob/4b5a2c356022f544187d6e67325d8e9…](https://github.com/ibraheemdev/matchit/blob/4b5a2c356022f544187d6e67325d8e98dd7f11ca/Cargo.toml)

</details>
