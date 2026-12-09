# fastemporal (Luxon-style datetimes with Temporal types, against Luxon)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Dates and times](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟡 stale

> Luxon-like datetime API with TC39 Temporal types for Rust; its 7-216x is measured against Luxon on Node, not against chrono or jiff.

| | |
|---|---|
| **Beats** | Luxon 3.x running on Node.js v22, the JavaScript library whose API it copies; the Rust defaults (chrono, jiff, time) are not measured |
| **Claimed result** | Linux x64, criterion vs Luxon 3.x on Node.js v22: now() 74.3 ns vs 681.3 ns (9×); from_iso 102.1 ns vs 3,823.0 ns (37×); in_timezone() 191.6 ns vs 7,875.8 ns (41×); format(yyyy-MM-dd) 19×; diff(days) 59.5 ns vs 12,831.2 ns (216×); 1 M tight loop 87.5 vs 3,526.3 ns/op (40×) |
| **Workload** | Single datetime operations (now, ISO parse, add 7 days, time-zone conversion, ISO and pattern formatting, start of day, day difference) and a 1M-iteration loop |
| **Metric** | ns per operation (Criterion for Rust, a Node timing script for Luxon) |
| **Hardware** | Unstated x86-64 Linux machine |
| **OS** | Linux |
| **Toolchain** | Criterion 0.4; Luxon 3.x on Node.js v22 |
| **Last commit** | 2026-08-21 |
| **Platforms** | Any Rust target; IANA time-zone data embedded |
| **Install** | cargo add fastemporal |
| **Links** | [repository](https://github.com/BaselAshraf81/fastemporal) · [documentation](https://docs.rs/fastemporal) · [benchmark](https://github.com/BaselAshraf81/fastemporal/blob/ceb65628c1ea664ed7013dd71a269ce67d9475f1/README.md) |

## Verdict

The 7-216x speedups are a compiled Rust library against a JavaScript library on Node, which is not the choice a Rust user faces. The benchmark file's header says it compares against chrono and jiff, but every benchmark in it times only fastemporal (jiff appears only as an optional dependency for its bundled time-zone database), so there is no evidence fastemporal is faster than the Rust date-time crates it competes with. The numbers may be accurate for what they measure; they just answer a different question. No CPU is named.

**Why tier C:** First-party; the Criterion bench, the Luxon script and the table generator are in the repository, but the hardware is only 'Linux x64' and the comparison crosses languages and runtimes.

## Use it when

- You are porting Luxon or Temporal code to Rust and want the same API shape

## Skip it when

- Choosing a Rust date-time crate on speed: there is no comparison with jiff, chrono or time
- You need a mature, widely used crate: jiff and chrono have far more users

## How it is fast

Native code with embedded time-zone tables and no heap allocation on its hot paths, compared with Luxon's object-heavy JavaScript implementation and Intl-based time-zone handling.

## What it costs

- Bundled IANA data (through jiff) increases binary size and needs crate updates to track tz changes

## Problems with the evidence

- Cross-language comparison; the Rust baselines named in the bench header were never run
- No CPU named
- Single author; one release

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> | `now()` | 74.3 ns | 681.3 ns | **9×** | | `from_iso (parse)` | 102.1 ns | 3,823.0 ns | **37×** |
>
> — [github.com/BaselAshraf81/fastemporal/blob/ceb65628c1ea664ed7013dd71…](https://github.com/BaselAshraf81/fastemporal/blob/ceb65628c1ea664ed7013dd71a269ce67d9475f1/README.md)

> | `in_timezone()` | 191.6 ns | 7,875.8 ns | **41×** |
>
> — [github.com/BaselAshraf81/fastemporal/blob/ceb65628c1ea664ed7013dd71…](https://github.com/BaselAshraf81/fastemporal/blob/ceb65628c1ea664ed7013dd71a269ce67d9475f1/README.md)

> | `format(yyyy-MM-dd)` | 100.2 ns | 1,870.4 ns | **19×** |
>
> — [github.com/BaselAshraf81/fastemporal/blob/ceb65628c1ea664ed7013dd71…](https://github.com/BaselAshraf81/fastemporal/blob/ceb65628c1ea664ed7013dd71a269ce67d9475f1/README.md)

> | `diff(days)` | 59.5 ns | 12,831.2 ns | **216×** | | `1 M tight loop` | 87.5 ns/op | 3,526.3 ns/op | **40×** |
>
> — [github.com/BaselAshraf81/fastemporal/blob/ceb65628c1ea664ed7013dd71…](https://github.com/BaselAshraf81/fastemporal/blob/ceb65628c1ea664ed7013dd71a269ce67d9475f1/README.md)

> > Measured on Linux x64, release build. Rust: `cargo bench` (criterion 0.4). JS: Luxon 3.x on Node.js v22.
>
> — [github.com/BaselAshraf81/fastemporal/blob/ceb65628c1ea664ed7013dd71…](https://github.com/BaselAshraf81/fastemporal/blob/ceb65628c1ea664ed7013dd71a269ce67d9475f1/README.md)

> //! Criterion benchmarks for fastemporal vs chrono vs jiff (and Luxon via Node).
>
> — [github.com/BaselAshraf81/fastemporal/blob/ceb65628c1ea664ed7013dd71…](https://github.com/BaselAshraf81/fastemporal/blob/ceb65628c1ea664ed7013dd71a269ce67d9475f1/benches/datetime.rs)

> # jiff provides the TZif parser + bundled IANA timezone data.
>
> — [github.com/BaselAshraf81/fastemporal/blob/ceb65628c1ea664ed7013dd71…](https://github.com/BaselAshraf81/fastemporal/blob/ceb65628c1ea664ed7013dd71a269ce67d9475f1/Cargo.toml)

</details>
