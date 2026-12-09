# armake2 (Arma 3 mod build tool)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Build systems and monorepo task runners](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `GPL-2.0-or-later` · 🟢 active

> Rust successor to the C armake; 1.12-1.56x faster full Arma 3 mod builds in its 2018 README.

| | |
|---|---|
| **Beats** | armake, the author's earlier C implementation |
| **Claimed result** | BWMod build 676.463 s vs 434.666 s (Speedup: 1.56); ACE3 build 110.083 s vs 98.190 s (Speedup: 1.12) |
| **Workload** | Building complete Arma 3 mods (BWMod and ACE3) into PBOs with binarization, 4 threads |
| **Metric** | time (mean wall time) |
| **Hardware** | 4-core VM on an Intel i5-8600K |
| **Measured** | 2018-12 |
| **Last commit** | 2026-07-17 |
| **Platforms** | Linux and Windows |
| **Install** | cargo install armake2 |
| **Links** | [repository](https://github.com/KoffeinFlummi/armake2) · [documentation](https://crates.io/crates/armake2) · [benchmark](https://github.com/KoffeinFlummi/armake2/blob/3cc3362101900ff41504db3e780dd1625634cf94/README.md) |

## Verdict

Full mod builds were 1.56x faster for BWMod (676.5 s vs 434.7 s) and 1.12x for ACE3 (110.1 s vs 98.2 s), with low variance, attributed to doing more in memory and copying less during binarization. Modest and from December 2018; feature work stopped around 2019-2021 and the Arma community has largely moved to HEMTT.

**Why tier C:** First-party hyperfine-style means on named real projects (ACE3 at a pinned commit), on a 4-core VM on an i5-8600K; no OS or toolchain.

## Use it when

- You maintain an armake-based Arma 3 build and want a drop-in with the same commands

## Skip it when

- Starting a new Arma 3 project: HEMTT is the actively developed tool
- You need PAA conversion or options the README lists as not implemented

## How it is fast

Keeps preprocessing, rapification and PBO packing in memory and avoids intermediate file copies during binarization, cutting disk I/O compared with armake.

## What it costs

- Higher memory use from in-memory processing
- Some armake options and PAA commands not implemented

## Problems with the evidence

- December 2018 numbers on a VM
- Gains depend on how asset-heavy the mod is (1.12x for ACE3)
- Development effectively stopped after 2021 apart from a 2026 dependency bump

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Time (mean ± σ):     676.463 s ± 17.609 s    [User: 1.5 ms, System: 3.9 ms]
>
> — [github.com/KoffeinFlummi/armake2/blob/3cc3362101900ff41504db3e780dd…](https://github.com/KoffeinFlummi/armake2/blob/3cc3362101900ff41504db3e780dd1625634cf94/README.md)

> Time (mean ± σ):     434.666 s ±  1.109 s    [User: 0.0 ms, System: 4.1 ms]
>
> — [github.com/KoffeinFlummi/armake2/blob/3cc3362101900ff41504db3e780dd…](https://github.com/KoffeinFlummi/armake2/blob/3cc3362101900ff41504db3e780dd1625634cf94/README.md)

> **Speedup:** 1.56
>
> — [github.com/KoffeinFlummi/armake2/blob/3cc3362101900ff41504db3e780dd…](https://github.com/KoffeinFlummi/armake2/blob/3cc3362101900ff41504db3e780dd1625634cf94/README.md)

> Time (mean ± σ):     110.083 s ±  2.772 s    [User: 4.9 ms, System: 16.8 ms]
>
> — [github.com/KoffeinFlummi/armake2/blob/3cc3362101900ff41504db3e780dd…](https://github.com/KoffeinFlummi/armake2/blob/3cc3362101900ff41504db3e780dd1625634cf94/README.md)

> Time (mean ± σ):     98.190 s ±  0.452 s    [User: 0.0 ms, System: 13.6 ms]
>
> — [github.com/KoffeinFlummi/armake2/blob/3cc3362101900ff41504db3e780dd…](https://github.com/KoffeinFlummi/armake2/blob/3cc3362101900ff41504db3e780dd1625634cf94/README.md)

> **Speedup:** 1.12
>
> — [github.com/KoffeinFlummi/armake2/blob/3cc3362101900ff41504db3e780dd…](https://github.com/KoffeinFlummi/armake2/blob/3cc3362101900ff41504db3e780dd1625634cf94/README.md)

> (all benchmarks performed with 4 threads on a 4 core VM on an i5-8600K)
>
> — [github.com/KoffeinFlummi/armake2/blob/3cc3362101900ff41504db3e780dd…](https://github.com/KoffeinFlummi/armake2/blob/3cc3362101900ff41504db3e780dd1625634cf94/README.md)

</details>
