# jaq (jq clone in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [JSON querying (jq filters and JSONPath)](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> A jq clone in Rust; its own benchmarks beat jq 1.8.1 on 23 of 30 interpreter-heavy filters, up to about 15x, but lose on 7 and match it on startup.

| | |
|---|---|
| **Beats** | jq 1.8.1, the C command-line tool, from the Arch Linux package (gojq 0.12.18 also in the table) |
| **Claimed result** | User CPU time in ms, jaq 3.0 vs jq 1.8.1: empty (512 starts) 410 vs 430 (gojq 270); bf-fib 530 vs 1030; reverse 30 vs 440; sort 90 vs 430; group-by 260 vs 1790; kv-update 130 vs 440; last 20 vs 150; tree-contains 90 vs 830; to-fromjson 50 vs 350; upto 0 vs 440; reduce-update 0 vs 720; defs 50 vs jq failing. jaq slower: tree-flatten 700 vs 330 (gojq 10), range-prop 370 vs 250, pyramid 300 vs 250, ack 570 vs 490, reduce 740 vs 700, try-catch 220 vs 200. README tally: jaq fastest of the three on 20 benchmarks, jq on 5, gojq on 6. Head to head jaq is faster than jq on 23 of 30 and slower on 7, from about 0.47x to about 15x (derived from page data) |
| **Workload** | bench.sh runs each tool on 30 jq programs: 512 launches of `empty` (startup), a Brainfuck interpreter written in jq, 100,000 function definitions, and 27 filters fed a single number n (up to 1,048,576) that build their own arrays, objects and trees and then reverse, sort, group, update, reduce, recurse or round-trip them through tojson/fromjson. Time is /usr/bin/time %U (user CPU seconds), the minimum of three runs for the 27 filters and one run otherwise, with a 10 s timeout. |
| **Metric** | time |
| **Hardware** | AMD Ryzen 5 5500U |
| **OS** | Linux (jq from the Arch Linux package) |
| **Toolchain** | cargo build --release with the workspace profile (codegen-units = 1, strip = true) and the default mimalloc feature; rustc version not stated |
| **Measured** | 2026-03-26 |
| **Last commit** | 2026-12-01 |
| **Platforms** | Linux, macOS and Windows binaries; the jaq-core, jaq-std and jaq-json libraries are no_std-capable and build for wasm (the jaq playground) |
| **Install** | cargo install --locked jaq (or release binaries, or brew install jaq); as a library, cargo add jaq-core jaq-std jaq-json |
| **Links** | [repository](https://github.com/01mf02/jaq) · [documentation](https://docs.rs/jaq-core) · [benchmark](https://github.com/01mf02/jaq/blob/6b2abf3e833c9fc224a431d8999a16499f6d8b08/README.md) |

## Verdict

In the README's March 2026 run jaq 3.0 beats jq 1.8.1 on 23 of 30 filters, by up to about 15x on reverse and about 9x on tree-contains (derived from page data), and loses on 7, by up to 2.1x on tree-flatten. But every case is an interpreter microbenchmark on data the filter generates from a number, timed as user CPU time in 10 ms steps; startup, jaq's original reason to exist, is now at parity (410 vs 430 ms for 512 runs), and the everyday job of parsing a large JSON file and picking fields out of it is not measured.

**Why tier A:** First-party, but bench.sh and the filters are in the repository, the CPU and the jq and gojq builds are stated, and jaq is built with the repository's release profile; the rustc version is not given.

## Use it when

- jq programs that do real computation: updates with |= or reduce, sorting and grouping large arrays, recursive definitions
- Embedding jq filters in a Rust program through jaq-core, jaq-std and jaq-json, where there is no jq library to link
- You want jq semantics in a single static binary with no C dependencies

## Skip it when

- Your scripts are dominated by startup or by tiny filters: 512 launches took 410 ms against jq's 430 ms
- You rely on filters jaq defines in jq rather than natively, such as flatten (700 ms vs jq's 330 ms on tree-flatten) or on deep recursion like ack and range-prop, where jq was faster
- You depend on exact jq behaviour: jaq preserves compatibility 'in most cases', and differs in places

## How it is fast

Filters are compiled to an intermediate form and run as lazy Rust iterators. Arrays and objects are reference-counted (Rc) and updated through Rc::make_mut, so updates, reductions and path assignments mutate in place when the value isn't shared instead of copying it, which is where the largest wins (reduce-update, kv-update, tree-update) are. Objects are IndexMaps with foldhash, sort and reverse run natively, and the CLI uses mimalloc as its global allocator by default.

## What it costs

- Not a drop-in jq: some behaviour differs, and some built-ins jq implements in C are defined in jq here and run slower
- The CLI links mimalloc by default (a C allocator); disable the feature for a pure-Rust build
- Reference counting is single-threaded (Rc), so values can't be shared across threads in the library API

## Problems with the evidence

- First-party benchmark on a laptop CPU; every case generates its data from a number, so parsing and printing large JSON files, the common jq workload, is only touched by to-fromjson
- /usr/bin/time %U counts user CPU time only, in 10 ms steps: the 0 ms results for upto and reduce-update mean under the timer's resolution, and system time and wall-clock time are not measured
- The minimum of three runs is reported for most cases and a single run for empty, bf-fib and defs; there is no variance
- The README's command line names gojq-0.12.17 while the table and footnote say 0.12.18
- Measured with jaq 3.0 in March 2026; jaq is now at 3.2.0 and the table has not been rerun
- The tally of fastest-of-three counts bf-fib's tie for both jaq and gojq

## Evidence

<details>
<summary>17 quotes from the sources, checked 2026-12-08</summary>

> `bench.sh target/release/jaq jq-1.8.1 gojq-0.12.17 | tee bench.json` on a Linux system with an AMD Ryzen 5 5500U.
>
> — [github.com/01mf02/jaq/blob/6b2abf3e833c9fc224a431d8999a16499f6d8b08…](https://github.com/01mf02/jaq/blob/6b2abf3e833c9fc224a431d8999a16499f6d8b08/README.md)

> jq-1.8.1 was installed from the official Arch Linux package and gojq-0.12.18 was retrieved from its GitHub release page.
>
> — [github.com/01mf02/jaq/blob/6b2abf3e833c9fc224a431d8999a16499f6d8b08…](https://github.com/01mf02/jaq/blob/6b2abf3e833c9fc224a431d8999a16499f6d8b08/README.md)

> | Benchmark       |       n | jaq-3.0 | jq-1.8.1 | gojq-0.12.18 |
>
> — [github.com/01mf02/jaq/blob/6b2abf3e833c9fc224a431d8999a16499f6d8b08…](https://github.com/01mf02/jaq/blob/6b2abf3e833c9fc224a431d8999a16499f6d8b08/README.md)

> | `empty`         |     512 |     410 |      430 |      **270** | | `bf-fib`        |      13 | **530** |     1030 |      **530** | | `defs`          |  100000 |  **50** |      N/A |          960 | | `upto`          |    8192 |   **0** |      440 |          450 | | `reduce-update` |   16384 |   **0** |      720 |         1320 | | `reverse`       | 1048576 |  **30** |      440 |          300 | | `s…
>
> — [github.com/01mf02/jaq/blob/6b2abf3e833c9fc224a431d8999a16499f6d8b08…](https://github.com/01mf02/jaq/blob/6b2abf3e833c9fc224a431d8999a16499f6d8b08/README.md)

> | `kv-update`     |  131072 | **130** |      440 |          550 |
>
> — [github.com/01mf02/jaq/blob/6b2abf3e833c9fc224a431d8999a16499f6d8b08…](https://github.com/01mf02/jaq/blob/6b2abf3e833c9fc224a431d8999a16499f6d8b08/README.md)

> | `reduce`        | 1048576 |     740 |  **700** |          N/A | | `try-catch`     | 1048576 |     220 |  **200** |          390 |
>
> — [github.com/01mf02/jaq/blob/6b2abf3e833c9fc224a431d8999a16499f6d8b08…](https://github.com/01mf02/jaq/blob/6b2abf3e833c9fc224a431d8999a16499f6d8b08/README.md)

> | `last`          | 1048576 |  **20** |      150 |          170 | | `pyramid`       |  524288 |     300 |  **250** |          470 | | `tree-contains` |      23 |  **90** |      830 |          230 | | `tree-flatten`  |      17 |     700 |      330 |       **10** |
>
> — [github.com/01mf02/jaq/blob/6b2abf3e833c9fc224a431d8999a16499f6d8b08…](https://github.com/01mf02/jaq/blob/6b2abf3e833c9fc224a431d8999a16499f6d8b08/README.md)

> | `to-fromjson`   |   65536 |  **50** |      350 |          100 | | `ack`           |       7 |     570 |  **490** |          540 | | `range-prop`    |     128 |     370 |      250 |      **210** |
>
> — [github.com/01mf02/jaq/blob/6b2abf3e833c9fc224a431d8999a16499f6d8b08…](https://github.com/01mf02/jaq/blob/6b2abf3e833c9fc224a431d8999a16499f6d8b08/README.md)

> jaq-3.0 is fastest on 20 benchmarks, whereas jq-1.8.1 is fastest on 5 benchmarks and gojq-0.12.18 is fastest on 6 benchmarks. gojq is much faster on `tree-flatten` because it implements the filter `flatten` natively instead of by definition.
>
> — [github.com/01mf02/jaq/blob/6b2abf3e833c9fc224a431d8999a16499f6d8b08…](https://github.com/01mf02/jaq/blob/6b2abf3e833c9fc224a431d8999a16499f6d8b08/README.md)

> Although the startup time has been vastly improved in jq 1.7,   jaq is still faster than jq on many other [benchmarks](#performance).
>
> — [github.com/01mf02/jaq/blob/6b2abf3e833c9fc224a431d8999a16499f6d8b08…](https://github.com/01mf02/jaq/blob/6b2abf3e833c9fc224a431d8999a16499f6d8b08/README.md)

> jaq aims to provide a more correct and predictable implementation of jq,   while preserving compatibility with jq in most cases.
>
> — [github.com/01mf02/jaq/blob/6b2abf3e833c9fc224a431d8999a16499f6d8b08…](https://github.com/01mf02/jaq/blob/6b2abf3e833c9fc224a431d8999a16499f6d8b08/README.md)

> TIME='timeout 10 /usr/bin/time -f %U'
>
> — [github.com/01mf02/jaq/blob/6b2abf3e833c9fc224a431d8999a16499f6d8b08…](https://github.com/01mf02/jaq/blob/6b2abf3e833c9fc224a431d8999a16499f6d8b08/bench.sh)

> [range(.) | tojson] | join(",") | "[" + . + "]" | fromjson
>
> — [github.com/01mf02/jaq/blob/6b2abf3e833c9fc224a431d8999a16499f6d8b08…](https://github.com/01mf02/jaq/blob/6b2abf3e833c9fc224a431d8999a16499f6d8b08/examples/benches/to-fromjson.jq)

> [profile.release] strip = true codegen-units = 1
>
> — [github.com/01mf02/jaq/blob/6b2abf3e833c9fc224a431d8999a16499f6d8b08…](https://github.com/01mf02/jaq/blob/6b2abf3e833c9fc224a431d8999a16499f6d8b08/Cargo.toml)

> default = ["mimalloc"]
>
> — [github.com/01mf02/jaq/blob/6b2abf3e833c9fc224a431d8999a16499f6d8b08…](https://github.com/01mf02/jaq/blob/6b2abf3e833c9fc224a431d8999a16499f6d8b08/jaq/Cargo.toml)

> Arr(Rc<Vec<Val>>),
>
> — [github.com/01mf02/jaq/blob/6b2abf3e833c9fc224a431d8999a16499f6d8b08…](https://github.com/01mf02/jaq/blob/6b2abf3e833c9fc224a431d8999a16499f6d8b08/jaq-json/src/lib.rs)

> pub type Map<K = Val, V = K> = indexmap::IndexMap<K, V, foldhash::fast::RandomState>;
>
> — [github.com/01mf02/jaq/blob/6b2abf3e833c9fc224a431d8999a16499f6d8b08…](https://github.com/01mf02/jaq/blob/6b2abf3e833c9fc224a431d8999a16499f6d8b08/jaq-json/src/lib.rs)

</details>
