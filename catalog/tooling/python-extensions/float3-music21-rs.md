# music21-rs (Rust port of music21, crate and Python wheel)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (with a PyO3 Python wheel)` · `AGPL-3.0-only` · 🟢 active

> Rust port of music21 whose analysis calls run 7-62x faster than the Python library, though whole music21 programs barely speed up.

| | |
|---|---|
| **Beats** | music21 (pure Python), 11.0.0b20 on Python 3.13 |
| **Claimed result** | Per call, music21 vs music21-rs: Chord::common_name 526 us vs 14.8 us (36x), Chord::forte_class 244 us vs 7.4 us, Pitch::get_enharmonic 22.7 us vs 0.37 us (62x), Pitch::from_name 1.55 us vs 0.22 us (7x). Report: median 70.8× from Rust, 20.4× through Python, whole programs 0.98× |
| **Workload** | 33 single operations (pitch parsing and spelling, intervals, chord naming, Forte classes, roots, transposition) on fresh objects; plus 3959 of music21's own tests run with the wheel installed in place of music21 |
| **Metric** | time per call; median speedup |
| **Hardware** | CI Linux VM (Azure kernel), CPU not stated |
| **OS** | Linux |
| **Toolchain** | Python 3.13 |
| **Measured** | 2026-12 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Any Rust target; CPython 3.13 wheels |
| **Install** | cargo add music21 |
| **Links** | [repository](https://github.com/float3/music21-rs) · [documentation](https://docs.rs/music21) · [benchmark](https://github.com/float3/music21-rs/blob/8861a59965052e4e51a23c5e46da8c3bb088f791/README.md) |

## Verdict

Per operation the port is much faster: from Rust, Chord::common_name takes 14.8 us against music21's 526 us and Pitch::get_enharmonic 0.37 us against 22.7 us (7-62x across the README's table), and the project's report gives a median of 70.8x over 33 operations from Rust and 20.4x through the same Python API, with every case checked for identical answers before timing. Installed as a drop-in wheel under music21's own test programs, though, the median whole-program speedup is 0.98x, so real scripts only gain where these analysis calls dominate.

**Why tier C:** First-party, with a public harness (xtask bench) that calls both libraries through the same Python API and skips cases whose answers differ; runs on a CI Azure VM whose CPU is not named, against the author's music21 fork.

## Use it when

- Batch harmonic analysis (chord naming, Forte classes, transposition) over many pitches or chords
- Music-theory features in a Rust program without a Python runtime

## Skip it when

- You expect an existing music21 script to speed up just by installing the wheel (median 0.98x)
- AGPL-3.0 is unacceptable
- You need music21's plotting, audio input or corpus (not ported)

## How it is fast

Pitches, intervals and chords are plain Rust structs with chord-name and scale tables compiled in, so operations that music21 performs through Python objects, dictionary lookups and string parsing become direct computation.

## What it costs

- AGPL-3.0 licence

## Problems with the evidence

- Baseline is the author's music21 fork (float3/music21)
- CI VM hardware not named
- About 82% of music21's API is ported

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> times per call, from the [benchmark](https://hilll.dev/music21-rs/reports/#speedups) against music21 11 on Python 3.13.
>
> — [github.com/float3/music21-rs/blob/8861a59965052e4e51a23c5e46da8c3bb…](https://github.com/float3/music21-rs/blob/8861a59965052e4e51a23c5e46da8c3bb088f791/README.md)

> | `Pitch::from_name("C#4")` | 1.55 us | 0.22 us | 7x |
>
> — [github.com/float3/music21-rs/blob/8861a59965052e4e51a23c5e46da8c3bb…](https://github.com/float3/music21-rs/blob/8861a59965052e4e51a23c5e46da8c3bb088f791/README.md)

> | `Chord::common_name` | 526 us | 14.8 us | 36x | | `Chord::forte_class` | 244 us | 7.4 us | 33x |
>
> — [github.com/float3/music21-rs/blob/8861a59965052e4e51a23c5e46da8c3bb…](https://github.com/float3/music21-rs/blob/8861a59965052e4e51a23c5e46da8c3bb088f791/README.md)

> | `Pitch::get_enharmonic` | 22.7 us | 0.37 us | 62x |
>
> — [github.com/float3/music21-rs/blob/8861a59965052e4e51a23c5e46da8c3bb…](https://github.com/float3/music21-rs/blob/8861a59965052e4e51a23c5e46da8c3bb088f791/README.md)

> Every case is checked for agreement before it is //! timed
>
> — [github.com/float3/music21-rs/blob/8861a59965052e4e51a23c5e46da8c3bb…](https://github.com/float3/music21-rs/blob/8861a59965052e4e51a23c5e46da8c3bb088f791/xtask/src/bench.rs)

> Median speedup 70.8× over music21 with no Python in the way, across 33 operations
>
> — [hilll.dev/music21-rs/reports/](https://hilll.dev/music21-rs/reports/)

> Median speedup 20.4× over music21 through the same Python API, across 33 operations
>
> — [hilll.dev/music21-rs/reports/](https://hilll.dev/music21-rs/reports/)

> A whole program 0.98× median over 3959 of music21's own tests, installed over it
>
> — [hilll.dev/music21-rs/reports/](https://hilll.dev/music21-rs/reports/)

> music21 11.0.0b20 from float3/music21
>
> — [hilll.dev/music21-rs/reports/](https://hilll.dev/music21-rs/reports/)

</details>
