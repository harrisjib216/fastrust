# ruci (UCI chess-engine protocol messages, parsing and I/O)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Chess move generation](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `GPL-3.0` · 🟡 stale

> UCI protocol crate: parses engine info lines 3.4x faster than shakmaty-uci and 23x faster than vampirc-uci, costs that rarely matter next to search.

| | |
|---|---|
| **Beats** | vampirc-uci (the long-standing UCI crate) and shakmaty-uci, its maintained successor |
| **Claimed result** | Parse info: 972.33 ns vs 3286.8 ns (shakmaty-uci) vs 22521.56 ns (vampirc-uci); parse uciok 23.02 vs 646.16 vs 1825.8 ns; serialize go 204.67 vs 467.91 vs 492.25 ns; README: 3 or more times faster deserializing, 2 or more serializing |
| **Workload** | Converting single UCI messages (info, uciok, go, register) from and to strings, Rust #[bench] style via github-action-benchmark. |
| **Metric** | time per message (ns/iter) |
| **Hardware** | GitHub Actions runner |
| **Measured** | 2025-12-05 |
| **Last commit** | 2025-12-05 |
| **Platforms** | Any (no_std compatible) |
| **Install** | cargo add ruci |
| **Links** | [repository](https://github.com/tigerros/ruci) · [documentation](https://docs.rs/ruci) · [benchmark](https://tigerros.github.io/ruci/bench/) |

## Verdict

The README says shakmaty-uci is 3 or more times slower when deserializing and 2 or more times slower when serializing, and the project's CI benchmark dashboard backs it: at the latest commit, parsing an info message took 972.33 ns against 3286.8 ns for shakmaty-uci and 22521.56 ns for vampirc-uci, and uciok 23.02 ns against 646.16 and 1825.8 ns; serializing a go command took 204.67 ns (borrowed) against 467.91 and 492.25 ns. The gains come from a hand-written parser with borrowed (Cow) data versus nom-based parsers that build owned strings. These are nanosecond costs per message, negligible next to engine search time, and the runs are on CI runners with unstated hardware.

**Why tier C:** First-party; benches are in the repository and run on every commit in CI, but runner hardware and toolchain are not shown.

## Use it when

- Writing a chess GUI, engine wrapper or match runner that exchanges UCI messages
- Handling high volumes of info lines from many engines at once

## Skip it when

- Your project cannot accept a GPL-3.0 dependency

## How it is fast

A hand-written, dependency-free parser that borrows from the input through Cow fields, instead of nom combinators that allocate owned Strings for every message.

## What it costs

- GPL-3.0 licence, unlike the MIT/Apache alternatives

## Problems with the evidence

- Per-message costs are nanoseconds; engine search dominates real workloads
- CI runner hardware unstated

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> Is 3 or more times slower than `ruci` when deserializing, 2 or more times slower when serializing.
>
> — [github.com/tigerros/ruci/blob/452bf042cf2c945f7e05f94e2127aa3a5dc62…](https://github.com/tigerros/ruci/blob/452bf042cf2c945f7e05f94e2127aa3a5dc62409/README.md)

> "name": "from_str::info::ruci", "value": 972.33,
>
> — [tigerros.github.io/ruci/bench/data.js](https://tigerros.github.io/ruci/bench/data.js)

> "name": "from_str::info::shakmaty_uci", "value": 3286.8,
>
> — [tigerros.github.io/ruci/bench/data.js](https://tigerros.github.io/ruci/bench/data.js)

> "name": "from_str::info::vampirc", "value": 22521.56,
>
> — [tigerros.github.io/ruci/bench/data.js](https://tigerros.github.io/ruci/bench/data.js)

> "name": "from_str::uci_ok::ruci", "value": 23.02,
>
> — [tigerros.github.io/ruci/bench/data.js](https://tigerros.github.io/ruci/bench/data.js)

> "name": "from_str::uci_ok::shakmaty_uci", "value": 646.16,
>
> — [tigerros.github.io/ruci/bench/data.js](https://tigerros.github.io/ruci/bench/data.js)

> "name": "from_str::uci_ok::vampirc", "value": 1825.8,
>
> — [tigerros.github.io/ruci/bench/data.js](https://tigerros.github.io/ruci/bench/data.js)

> "name": "to_str::go::ruci_borrowed", "value": 204.67,
>
> — [tigerros.github.io/ruci/bench/data.js](https://tigerros.github.io/ruci/bench/data.js)

> "name": "to_str::go::shakmaty_uci", "value": 467.91,
>
> — [tigerros.github.io/ruci/bench/data.js](https://tigerros.github.io/ruci/bench/data.js)

> "name": "to_str::go::vampirc", "value": 492.25,
>
> — [tigerros.github.io/ruci/bench/data.js](https://tigerros.github.io/ruci/bench/data.js)

> "id": "452bf042cf2c945f7e05f94e2127aa3a5dc62409"
>
> — [tigerros.github.io/ruci/bench/data.js](https://tigerros.github.io/ruci/bench/data.js)

> - Uses [`nom`](https://crates.io/crates/nom) for parsing, whereas `ruci` doesn't pull in anything.
>
> — [github.com/tigerros/ruci/blob/452bf042cf2c945f7e05f94e2127aa3a5dc62…](https://github.com/tigerros/ruci/blob/452bf042cf2c945f7e05f94e2127aa3a5dc62409/README.md)

</details>
