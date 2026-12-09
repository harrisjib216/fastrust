# pipa (ES2023 JavaScript runtime)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Language interpreters and VMs](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🟢 active

> A from-scratch Rust JavaScript VM whose README claims to outperform QuickJS while its own V8-suite table shows it 2.4% slower overall.

| | |
|---|---|
| **Beats** | QuickJS (qjs, the small C engine pipa positions itself against); Node.js and boa also in the table |
| **Claimed result** | V8 benchmark suite score, higher is better (2026-06-15): total pipa 1075 vs QuickJS 1101 (-2.4%), Node 50001, boa 185. Per benchmark vs QuickJS: Richards 866 vs 881 (-1.7%), DeltaBlue 828 vs 875 (-5.4%), Crypto 985 vs 1013 (-2.8%), RayTrace 589 vs 1268 (-53.5%), EarleyBoyer 1225 vs 1831 (-33.1%), Splay 2000 vs 2206 (-9.3%), RegExp 841 vs 306 (+174.8%), NavierStokes 2087 vs 1759 (+18.6%). The May 2026 forum announcement reported 1256 vs QuickJS's 1219 |
| **Workload** | The classic V8 benchmark suite (combined.js from boa's benchmark data: Richards, DeltaBlue, Crypto, RayTrace, EarleyBoyer, RegExp, Splay, NavierStokes), run once per engine by bench-v8.sh with each engine found on PATH and pipa's release build. |
| **Metric** | V8 benchmark suite score (higher is better) |
| **Toolchain** | pipa built with cargo build --release (opt-level 3, LTO, codegen-units 1); QuickJS, Node and boa versions not stated |
| **Measured** | 2026-06-15 |
| **Last commit** | 2026-07-04 |
| **Platforms** | Native binary (~5.2 MB with the repl feature); no C dependencies |
| **Install** | Build from source with cargo build --release |
| **Links** | [repository](https://github.com/restsend/pipa) · [benchmark](https://github.com/restsend/pipa/blob/ff7f109a9083d07d64e7db145d29f943d025dfff/README.md) |

## Verdict

The README still says pipa 'outperforms QuickJS in benchmarks', but its own V8-suite table from 2026-06-15 has pipa behind QuickJS overall (1075 vs 1101, -2.4%) and on six of eight benchmarks, by up to 53.5% on RayTrace; it wins only RegExp (+174.8%) and NavierStokes (+18.6%). The May 2026 forum post's 1256 vs 1219 win is no longer what the project publishes.

**Why tier C:** First-party; the bench-v8.sh script that downloads the V8 suite and runs every engine is in the repository, but no hardware, OS or engine versions are stated.

## Skip it when

- You picked it for speed over QuickJS: the project's own table has it slower on six of eight V8 benchmarks
- You need spec completeness: the README's test262 table shows 42.3% on RegExp, 52.8% on Error and 60.6% on JSON

## How it is fast

A register-based bytecode VM with NaN-boxed values (every value a Copy u64), hidden-class shapes with lazily built property maps, variable-length instructions and fused compare-and-branch opcodes, plus its own regex engine, which is where it beats QuickJS.

## What it costs

- Built in a few weeks and young; spec coverage is still partial in several areas

## Problems with the evidence

- The README's feature list ('outperforms QuickJS in benchmarks') contradicts the benchmark table directly below it
- Single run per engine, no hardware or engine versions, and the forum post's earlier numbers (1256 vs 1219) were replaced without comment
- V8-suite scores measure an old set of microbenchmarks; Node's 50001 shows the gap to a JIT is about 45x either way

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-08</summary>

> - **Fast** — outperforms QuickJS in benchmarks
>
> — [github.com/restsend/pipa/blob/ff7f109a9083d07d64e7db145d29f943d025d…](https://github.com/restsend/pipa/blob/ff7f109a9083d07d64e7db145d29f943d025dfff/README.md)

> ## Benchmarks (2026-06-15)  V8 benchmark suite comparison (higher is better):
>
> — [github.com/restsend/pipa/blob/ff7f109a9083d07d64e7db145d29f943d025d…](https://github.com/restsend/pipa/blob/ff7f109a9083d07d64e7db145d29f943d025dfff/README.md)

> | Richards               |   881 |  44629 |   133 |   866 |  -1.7% | | DeltaBlue              |   875 |  88373 |   136 |   828 |  -5.4% | | Crypto                 |  1013 |  56374 |   118 |   985 |  -2.8% | | RayTrace               |  1268 |  70299 |   276 |   589 | -53.5% | | EarleyBoyer            |  1831 |  84585 |   341 |  1225 | -33.1% | | RegExp                 |   306 |  12316 |  58.1 |   8…
>
> — [github.com/restsend/pipa/blob/ff7f109a9083d07d64e7db145d29f943d025d…](https://github.com/restsend/pipa/blob/ff7f109a9083d07d64e7db145d29f943d025dfff/README.md)

> | JSON | 165 | **60.6%** (100/165) | Reviver, toJSON, replacer, space, wrappers | | Error | 180 | **52.8%** (95/180) | | | RegExp | 1878 | **42.3%** (794/1878) | |
>
> — [github.com/restsend/pipa/blob/ff7f109a9083d07d64e7db145d29f943d025d…](https://github.com/restsend/pipa/blob/ff7f109a9083d07d64e7db145d29f943d025dfff/README.md)

> scores 1256 on the V8 benchmark suite (beating QuickJS at 1219)
>
> — [users.rust-lang.org/t/pipa-js-a-fast-minimal-es2023-javascript-runt…](https://users.rust-lang.org/t/pipa-js-a-fast-minimal-es2023-javascript-runtime-built-in-rust/140196)

> RAW_URL="https://raw.githubusercontent.com/boa-dev/data/benchmarks/bench/bench-v8/combined.js"
>
> — [github.com/restsend/pipa/blob/ff7f109a9083d07d64e7db145d29f943d025d…](https://github.com/restsend/pipa/blob/ff7f109a9083d07d64e7db145d29f943d025dfff/bench-v8.sh)

> [profile.release] opt-level = 3 lto = true codegen-units = 1
>
> — [github.com/restsend/pipa/blob/ff7f109a9083d07d64e7db145d29f943d025d…](https://github.com/restsend/pipa/blob/ff7f109a9083d07d64e7db145d29f943d025dfff/Cargo.toml)

</details>
