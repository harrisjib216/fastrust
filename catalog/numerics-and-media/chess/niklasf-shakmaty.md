# shakmaty (chess move generation)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Chess move generation](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `GPL-3.0-or-later` · 🟢 active

> Chess and chess-variant rules library used by lichess tooling; its 2019 perft snapshot beat Stockfish 8's perft and trailed the chess crate by about 25%.

| | |
|---|---|
| **Beats** | Stockfish 8's perft (x86-64-bmi2 build), as a reference chess engine move generator; the chess crate 3.1.1 is also listed |
| **Claimed result** | Perft from the starting position, no hash tables: shakmaty 0.16.0 1.0 ms (depth 4) and 24.1 ms (depth 5); jordanbray/chess 3.1.1 0.8 ms and 18.6 ms; Stockfish 8 (x86-64-bmi2) 4 ms and 33 ms. shakmaty was 4x and 1.4x faster than Stockfish 8 and 1.25x and 1.3x slower than the chess crate (derived from page data). |
| **Workload** | Counting all legal move sequences (perft) to depth 4 (197,281 nodes) and depth 5 (4,865,609 nodes) from the initial chess position, without transposition tables |
| **Metric** | time (ms) |
| **Hardware** | Intel Core i7-6850K @ 3.60GHz |
| **Measured** | 2019-09 |
| **Last commit** | 2026-12-06 |
| **Platforms** | Any Rust target; no_std with default features disabled |
| **Install** | cargo add shakmaty |
| **Links** | [repository](https://github.com/niklasf/shakmaty) · [documentation](https://docs.rs/shakmaty) · [benchmark](https://github.com/niklasf/shakmaty/blob/a5e14dd26c20d95bf41be0bb5e9165400e345fe6/README.md) |

## Verdict

The README's claim is modest, move generation 'in the ballpark' of the best engines, and its perft table supports it: shakmaty 0.16.0 took 1.0 ms and 24.1 ms for perft 4 and 5 against Stockfish 8's 4 ms and 33 ms, while the chess crate was faster still at 0.8 ms and 18.6 ms. The README itself says perft is only a rough indication.

**Why tier C:** First-party snapshot; the CPU is named and the benchmark (perft from the start position, no hash tables) is standard, but the build flags, rustc version and timing method are not stated.

## Use it when

- You need correct legal move generation for standard chess and variants (Crazyhouse, Atomic, Antichess and others) in Rust (variants behind the variant feature)
- You process large numbers of games, for example with pgn-reader, and want move generation not to be the bottleneck

## Skip it when

- You only need standard chess and the fastest perft: the chess crate was faster in this same table
- You cannot use GPL-3.0 code

## How it is fast

Bitboard move generation with precomputed magic-bitboard attack tables for sliding pieces (the default magics feature, about 694 KiB) and legal-move generation that handles pins and checks directly, so no pseudo-legal moves are made and unmade to test legality.

## What it costs

- Supporting variants adds generality that a standard-chess-only generator can skip
- GPL-3.0-or-later license

## Problems with the evidence

- A 2019 snapshot of shakmaty 0.16.0 against Stockfish 8 (2016); shakmaty is now 0.30 and the table has not been rerun
- Perft speed is only a rough proxy: Stockfish maintains evaluation state during move making that a pure move generator does not, as the README notes
- Stockfish's times are given to whole milliseconds; no build flags, rustc version or repetition counts
- An independent perft run by the author of the competing ultrachess (README as of April 2026, Apple M4 Max, single-threaded, minimum of several trials) puts shakmaty 0.30.0 at 345 million nodes per second from the start position at depth 6, against 519 for the chess crate 3.2.0 and 600 for cozy-chess 0.3.4, and at 0.27x ultrachess's geometric mean over six positions; it does not include Stockfish.

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-10</summary>

> Expect move generation performance in the ballpark of the world's best chess engines.
>
> — [github.com/niklasf/shakmaty/blob/a5e14dd26c20d95bf41be0bb5e9165400e…](https://github.com/niklasf/shakmaty/blob/a5e14dd26c20d95bf41be0bb5e9165400e345fe6/README.md)

> Simple [perft](https://www.chessprogramming.org/Perft) speed can give a rough indication, but only that -- for example, Stockfish maintains additional data structures for evaluation (and newer Stockfish versions put even less emphasis on perft speed).
>
> — [github.com/niklasf/shakmaty/blob/a5e14dd26c20d95bf41be0bb5e9165400e…](https://github.com/niklasf/shakmaty/blob/a5e14dd26c20d95bf41be0bb5e9165400e345fe6/README.md)

> Here is a snapshot at a point in time. No hashtables. i7-6850K CPU @ 3.60GHz.
>
> — [github.com/niklasf/shakmaty/blob/a5e14dd26c20d95bf41be0bb5e9165400e…](https://github.com/niklasf/shakmaty/blob/a5e14dd26c20d95bf41be0bb5e9165400e345fe6/README.md)

> | shakmaty 0.16.0                                          | 1.0 ms | 24.1 ms | | [jordanbray/chess](https://crates.io/crates/chess) 3.1.1 | 0.8 ms | 18.6 ms | | Stockfish 8 (x86-64-bmi2)                                | 4 ms   | 33 ms   |
>
> — [github.com/niklasf/shakmaty/blob/a5e14dd26c20d95bf41be0bb5e9165400e…](https://github.com/niklasf/shakmaty/blob/a5e14dd26c20d95bf41be0bb5e9165400e345fe6/README.md)

> Apple M4 Max, single-threaded, min of N trials.
>
> — [github.com/yahorbarkouski/ultrachess/blob/ddc2e95cbf9c401ef9e25534b…](https://github.com/yahorbarkouski/ultrachess/blob/ddc2e95cbf9c401ef9e25534b00481a82fda0448/README.md)

> | [cozy-chess](https://github.com/analog-hors/cozy-chess) 0.3.4   |   600 Mnps  |  1,085 Mnps |                 0.81x |
>
> — [github.com/yahorbarkouski/ultrachess/blob/ddc2e95cbf9c401ef9e25534b…](https://github.com/yahorbarkouski/ultrachess/blob/ddc2e95cbf9c401ef9e25534b00481a82fda0448/README.md)

> | [shakmaty](https://github.com/niklasf/shakmaty) 0.30.0     |   345 Mnps  |    369 Mnps |                 0.27x |
>
> — [github.com/yahorbarkouski/ultrachess/blob/ddc2e95cbf9c401ef9e25534b…](https://github.com/yahorbarkouski/ultrachess/blob/ddc2e95cbf9c401ef9e25534b00481a82fda0448/README.md)

> | [chess](https://github.com/jordanbray/chess) 3.2.0 (jb)    |   519 Mnps  |    840 Mnps |                 0.52x |
>
> — [github.com/yahorbarkouski/ultrachess/blob/ddc2e95cbf9c401ef9e25534b…](https://github.com/yahorbarkouski/ultrachess/blob/ddc2e95cbf9c401ef9e25534b00481a82fda0448/README.md)

</details>
