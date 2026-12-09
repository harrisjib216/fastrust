# midly (MIDI file parser)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Audio](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `Unlicense` · 🟡 stale

> Zero-copy MIDI file parser that read medium and large files 3x to 4x faster than nom-midi and augmented-midi, and the only one of four that parsed every test file.

| | |
|---|---|
| **Beats** | Other Rust MIDI file parsers: rimd 0.0.1, nom-midi 0.5.1 and augmented-midi 1.3.0 |
| **Claimed result** | Parse time: Clementi.mid 4 KB rimd 4 ms, nom-midi Error, augmented-midi 0.06 ms, midly 0.07 ms; CrabRave.mid 53 KB 4 ms, 0.48 ms, 0.53 ms, 0.15 ms; Beethoven.rmi 90 KB only midly succeeds (0.48 ms); Pi.mid 24 MB 20575 ms, 253 ms, 214 ms, 60 ms; PiDamaged.mid 64 KB rimd Freeze, others Error, midly 0.41 ms. midly is 3.2x-3.5x faster on CrabRave and 3.6x-4.2x on Pi.mid than nom-midi and augmented-midi, and 0.86x augmented-midi's speed on Clementi (derived from page data). |
| **Workload** | Parsing five .mid/.rmi files from 4 KB to 24 MB, including a damaged file, with a warm file cache |
| **Metric** | time |
| **Hardware** | Linux x64 machine (CPU not named) |
| **OS** | Linux |
| **Measured** | 2023-01 |
| **Last commit** | 2024-06-15 |
| **Platforms** | Any Rust target; no_std without the alloc/std features |
| **Install** | cargo add midly |
| **Links** | [repository](https://github.com/kovaxis/midly) · [documentation](https://docs.rs/midly) · [benchmark](https://github.com/kovaxis/midly/blob/0f652b5880248a62c3cafeaa6b084f8ea02e5ac4/README.md) |

## Verdict

On a 24 MB file midly parsed in 60 ms against 214 ms for augmented-midi and 253 ms for nom-midi (3.6x and 4.2x), and on a 53 KB file in 0.15 ms against 0.48-0.53 ms; on a 4 KB file augmented-midi was marginally faster (0.06 vs 0.07 ms). midly was also the only parser that read all five files. Its default parallel feature parses tracks on several threads, which helps the large-file result, and the table is from 2023 on an unnamed Linux machine.

**Why tier C:** First-party; the benchmark program is in the repository, but the machine is only described as Linux x64 and no rustc version is given.

## Use it when

- Reading Standard MIDI Files in Rust, especially large or slightly malformed ones
- no_std or embedded MIDI handling with the default features off

## Skip it when

- You only parse tiny files, where the published times are a tenth of a millisecond for every working parser
- You need to avoid the rayon dependency but still want the large-file speed, which comes partly from parallel track parsing

## How it is fast

Events borrow from the input buffer instead of being copied into owned structures, allocations are kept minimal, and with the default parallel feature each track of a large file is parsed on its own rayon thread.

## What it costs

- Borrowed events tie parsed data to the input buffer's lifetime unless converted to owned (static) form
- The parallel feature pulls in rayon

## Problems with the evidence

- Benchmarks from 2023-01 on an unnamed Linux x64 machine; the README calls them only referential
- midly's default parallel feature uses several threads on large files; the other parsers are single-threaded
- Older versions of the competing crates (rimd 0.0.1, nom-midi 0.5.1, augmented-midi 1.3.0)

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-08</summary>

> The following chart presents benchmark results against other MIDI libraries in the ecosystem capable of reading `.mid` files.
>
> — [github.com/kovaxis/midly/blob/0f652b5880248a62c3cafeaa6b084f8ea02e5…](https://github.com/kovaxis/midly/blob/0f652b5880248a62c3cafeaa6b084f8ea02e5ac4/README.md)

> | File name       | File size | `rimd 0.0.1` | `nom-midi 0.5.1` | `augmented-midi 1.3.0` | `midly 0.5.3` |
>
> — [github.com/kovaxis/midly/blob/0f652b5880248a62c3cafeaa6b084f8ea02e5…](https://github.com/kovaxis/midly/blob/0f652b5880248a62c3cafeaa6b084f8ea02e5ac4/README.md)

> | `Clementi.mid`  | 4 KB      | 4 ms         | Error            | **0.06 ms**            | 0.07 ms       | | `CrabRave.mid`  | 53 KB     | 4 ms         | 0.48 ms          | 0.53 ms                | **0.15 ms**   | | `Beethoven.rmi` | 90 KB     | Error        | Error            | Error                  | **0.48 ms**   | | `Pi.mid`        | 24 MB     | 20575 ms     | 253 ms           | 214 ms       …
>
> — [github.com/kovaxis/midly/blob/0f652b5880248a62c3cafeaa6b084f8ea02e5…](https://github.com/kovaxis/midly/blob/0f652b5880248a62c3cafeaa6b084f8ea02e5ac4/README.md)

> The benchmarks were done on a Linux x64 machine with a warm file cache.
>
> — [github.com/kovaxis/midly/blob/0f652b5880248a62c3cafeaa6b084f8ea02e5…](https://github.com/kovaxis/midly/blob/0f652b5880248a62c3cafeaa6b084f8ea02e5ac4/README.md)

> providing automatic multithreading for large files and minimal allocations.
>
> — [github.com/kovaxis/midly/blob/0f652b5880248a62c3cafeaa6b084f8ea02e5…](https://github.com/kovaxis/midly/blob/0f652b5880248a62c3cafeaa6b084f8ea02e5ac4/README.md)

> default = ["alloc", "std", "parallel"]
>
> — [github.com/kovaxis/midly/blob/0f652b5880248a62c3cafeaa6b084f8ea02e5…](https://github.com/kovaxis/midly/blob/0f652b5880248a62c3cafeaa6b084f8ea02e5ac4/Cargo.toml)

> rimd = "0.0" nom-midi = "0.5" augmented-midi = "1"
>
> — [github.com/kovaxis/midly/blob/0f652b5880248a62c3cafeaa6b084f8ea02e5…](https://github.com/kovaxis/midly/blob/0f652b5880248a62c3cafeaa6b084f8ea02e5ac4/benchmark/Cargo.toml)

</details>
