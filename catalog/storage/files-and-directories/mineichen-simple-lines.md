# simple_lines (bounded, buffer-reusing line iterator)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Files and directories](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> Line iterator over any Read with a maximum line length that reuses its String buffer; 2.6x faster than BufReader::lines() on a 34 MB file, but slower than linereader and never compared with read_line.

| | |
|---|---|
| **Beats** | std::io::BufReader::lines() |
| **Claimed result** | 34.4 MB file, 845k lines: lines_rc() 49.312 ms vs std BufReader::lines() 127.73 ms (about 2.6x, derived from page data); linereader 43.480 ms |
| **Workload** | Iterate the lines of an in-memory copy of Dickens_Charles_Pickwick_Papers.xml and sum their lengths |
| **Metric** | Time per pass (Criterion) |
| **Hardware** | MacBook Pro 2019, 2.6 GHz 6-core Intel Core i7 |
| **OS** | macOS (implied) |
| **Last commit** | 2021-01-16 |
| **Platforms** | Any Rust target |
| **Install** | cargo add simple_lines |
| **Links** | [repository](https://github.com/mineichen/simple_lines) · [documentation](https://docs.rs/simple_lines) · [benchmark](https://github.com/mineichen/simple_lines/blob/0287284de7585fc3b61554586e95dd17df9e391d/README.md) |

## Verdict

On a 34.4 MB, 845k-line XML file the 0.0.1 benchmark has lines_rc() at 49.312 ms against 127.73 ms for BufReader::lines(), about 2.6x. The gain comes from reusing one Rc<String> instead of allocating a String per line, which std's read_line into a reused String also does; that baseline was not measured. The std side is wrapped in a BufReader around a Cursor, an extra buffering layer, and every variant copies the whole 34 MB input inside the timed loop. The same table has linereader faster still (43.480 ms). It is a single 0.0.1 release from January 2021 with no later commits.

**Why tier C:** Criterion harness in the repository and the laptop named; no toolchain; first-party, single run.

## Use it when

- Parsing untrusted input where a line without a newline must not exhaust memory

## Skip it when

- Raw speed: linereader or read_line into a reused String
- You want a maintained crate

## How it is fast

Hands out an Rc<String> that it reuses when the caller has dropped it, so it avoids one heap allocation per line, and caps line length to bound memory.

## What it costs

- Lines come back as Rc<String>, not String
- Incomplete last lines are returned as errors

## Problems with the evidence

- std is wrapped in an extra BufReader over a Cursor
- A 34 MB clone sits inside every timed iteration
- 0.0.1, unmaintained since 2021

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> which is 34.4 MB big and 845k lines long.
>
> — [github.com/mineichen/simple_lines/blob/0287284de7585fc3b61554586e95…](https://github.com/mineichen/simple_lines/blob/0287284de7585fc3b61554586e95dd17df9e391d/README.md)

> ### Bacbook Pro 2019 2.6 GHz 6-Core Intel Core i7
>
> — [github.com/mineichen/simple_lines/blob/0287284de7585fc3b61554586e95…](https://github.com/mineichen/simple_lines/blob/0287284de7585fc3b61554586e95dd17df9e391d/README.md)

> simple_lines::LineIterable::lines_rc() time:   [48.811 ms **49.312** ms 49.827 ms
>
> — [github.com/mineichen/simple_lines/blob/0287284de7585fc3b61554586e95…](https://github.com/mineichen/simple_lines/blob/0287284de7585fc3b61554586e95dd17df9e391d/README.md)

> std::BufReader::lines()  time:   [125.78 ms **127.73** ms 129.82 ms]
>
> — [github.com/mineichen/simple_lines/blob/0287284de7585fc3b61554586e95…](https://github.com/mineichen/simple_lines/blob/0287284de7585fc3b61554586e95dd17df9e391d/README.md)

> linereader::LineReader().next_line()  time:   [43.261 ms **43.480 ms** 43.714 ms]
>
> — [github.com/mineichen/simple_lines/blob/0287284de7585fc3b61554586e95…](https://github.com/mineichen/simple_lines/blob/0287284de7585fc3b61554586e95dd17df9e391d/README.md)

> std::io::BufReader::new(Cursor::new(black_box(input.clone())))
>
> — [github.com/mineichen/simple_lines/blob/0287284de7585fc3b61554586e95…](https://github.com/mineichen/simple_lines/blob/0287284de7585fc3b61554586e95dd17df9e391d/benches/read_lines.rs)

</details>
