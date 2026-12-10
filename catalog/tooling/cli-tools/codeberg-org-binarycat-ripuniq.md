# ripuniq (order-preserving line de-duplicator)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Single-pass uniq that needs no sorted input and keeps first-seen order; claims 5x to 15x over sort -u, but publishes no measurements.

| | |
|---|---|
| **Beats** | sort -u (GNU coreutils) |
| **Claimed result** | "up to 15x faster than sort -u" (README); "5x faster than sort -u" (forum announcement). No measurements published. |
| **Workload** | Not stated |
| **Metric** | not stated |
| **Last commit** | 2025-06-19 |
| **Platforms** | Any platform Rust supports; static x86_64 Linux binaries |
| **Install** | cargo install ripuniq |
| **Links** | [repository](https://codeberg.org/binarycat/ripuniq) · [documentation](https://crates.io/crates/ripuniq) · [benchmark](https://codeberg.org/binarycat/ripuniq/raw/commit/8921271581c6ed5fb3cd85703cd7ece3437af27a/README.md) |

## Verdict

The README says "up to 15x faster than sort -u" and the 2024 announcement said 5x, but neither gives a measurement: no input, timings, machine or command line is published, and the repository has no benchmark. The design (one pass with a hash set, no sort) makes a large gap over sorting plausible for inputs that fit in memory, and two competing deduplicators' READMEs (as of April 2026) measured 5.8x and 18.7x over sort -u on the same synthetic 5-million-line file, on unstated hardware.

**Why tier B:** Independent: the READMEs of xuniq and yuniq, both competing tools, time ripuniq against sort -u with hyperfine and published input-generation commands; the author's own 5x and 15x figures have no published data, and neither independent run states hardware or versions.

## Use it when

- You need to drop duplicate lines while keeping the original order, in a pipeline
- The set of distinct lines fits in memory

## Skip it when

- You need sorted output anyway, or inputs larger than RAM, where sort -u spills to disk
- You need set operations across several files, which zet covers with published benchmarks

## How it is fast

Reads stdin once and keeps every distinct line in a hashbrown set with aHash, printing each line the first time it appears, so it avoids sort -u's O(n log n) sort and its temporary files.

## What it costs

- Reads stdin only; one option (-z)
- Output order differs from sort -u (input order, not sorted)

## Problems with the evidence

- The author publishes no benchmark data; the two quoted speedups disagree
- Memory grows with the number of distinct lines
- Timings from the author of hist-rs, a competing tool (README as of December 2025, MacBook M3 Pro, hyperfine, a random 1M-line FASTQ file): ripuniq took 215.5 ms against 1307.1 ms for awk '!seen[$0]++' (about 6.1x) and 2338.3 ms for huniq, and was 1.19x slower than hist; sort -u, the claimed baseline, was not in that run.
- Two competing deduplicators ran ripuniq against sort -u with hyperfine on the same synthetic input, 2.5 million duplicated and 2.5 million unique short lines shuffled together: the xuniq README (as of April 2026) has 1010.3 ms vs 5870.5 ms (about 5.8x) and the yuniq README's 'Old benchmark' table (as of April 2026) 368.5 ms vs 6904.1 ms (about 18.7x); neither states the hardware, sort's locale or ripuniq's version (ratios derived from page data).

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-10</summary>

> `ripuniq` is heavily optimized, up to 15x faster than `sort -u`.
>
> — [codeberg.org/binarycat/ripuniq/raw/commit/8921271581c6ed5fb3cd85703…](https://codeberg.org/binarycat/ripuniq/raw/commit/8921271581c6ed5fb3cd85703cd7ece3437af27a/README.md)

> it does not require its input to be sorted (and unlike `sort -u`, the order of the input lines will actually be preserved).
>
> — [codeberg.org/binarycat/ripuniq/raw/commit/8921271581c6ed5fb3cd85703…](https://codeberg.org/binarycat/ripuniq/raw/commit/8921271581c6ed5fb3cd85703cd7ece3437af27a/README.md)

> use hashbrown::{HashMap, hash_map::EntryRef};
>
> — [codeberg.org/binarycat/ripuniq/raw/commit/8921271581c6ed5fb3cd85703…](https://codeberg.org/binarycat/ripuniq/raw/commit/8921271581c6ed5fb3cd85703cd7ece3437af27a/src/main.rs)

> use ahash::RandomState;
>
> — [codeberg.org/binarycat/ripuniq/raw/commit/8921271581c6ed5fb3cd85703…](https://codeberg.org/binarycat/ripuniq/raw/commit/8921271581c6ed5fb3cd85703cd7ece3437af27a/src/main.rs)

> in the process somehow made it 5x faster than sort -u
>
> — [users.rust-lang.org/t/ripuniq-fast-async-uniq/112020](https://users.rust-lang.org/t/ripuniq-fast-async-uniq/112020)

> | `hist` | 180.6 ± 5.8 | 167.2 | 188.9 | 1.00 | | `ripuniq` | 215.5 ± 4.7 | 210.4 | 226.2 | 1.19 ± 0.05 | | `awk` | 1307.1 ± 20.0 | 1289.3 | 1357.0 | 7.24 ± 0.26 | | `huniq` | 2338.3 ± 52.8 | 2257.4 | 2402.7 | 12.95 ± 0.51 |
>
> — [raw.githubusercontent.com/noamteyssier/hist-rs/f475ea916b0a6faf0150…](https://raw.githubusercontent.com/noamteyssier/hist-rs/f475ea916b0a6faf01507bdbf2417853ec6cee4b/README.md)

> I use [`nucgen`](https://crates.io/crates/nucgen) to generate a random 1M line [FASTQ file](https://en.wikipedia.org/wiki/FASTQ_format) and pipe it into different tools to compare their throughput with [`hyperfine`](https://lib.rs/crates/hyperfine).
>
> — [raw.githubusercontent.com/noamteyssier/hist-rs/f475ea916b0a6faf0150…](https://raw.githubusercontent.com/noamteyssier/hist-rs/f475ea916b0a6faf01507bdbf2417853ec6cee4b/README.md)

> > Measured on MacBook M3 Pro
>
> — [raw.githubusercontent.com/noamteyssier/hist-rs/f475ea916b0a6faf0150…](https://raw.githubusercontent.com/noamteyssier/hist-rs/f475ea916b0a6faf01507bdbf2417853ec6cee4b/README.md)

> -n "ripuniq" "ripuniq <{{input_file}} >{{output_file}}"
>
> — [raw.githubusercontent.com/noamteyssier/hist-rs/f475ea916b0a6faf0150…](https://raw.githubusercontent.com/noamteyssier/hist-rs/f475ea916b0a6faf01507bdbf2417853ec6cee4b/justfile)

> | `ripuniq < data.txt > /dev/null`                        |  1010.3 ± 17.1 |    984.0 |   1042.0 |  1.88 ± 0.09 |
>
> — [raw.githubusercontent.com/lalitshankarch/xuniq/24c77aacaa7dd441ccfa…](https://raw.githubusercontent.com/lalitshankarch/xuniq/24c77aacaa7dd441ccfab8166913bb29f814256b/README.md)

> | `sort -u data.txt > /dev/null`                          |  5870.5 ± 52.8 |   5816.8 |   5967.5 | 10.95 ± 0.52 |
>
> — [raw.githubusercontent.com/lalitshankarch/xuniq/24c77aacaa7dd441ccfa…](https://raw.githubusercontent.com/lalitshankarch/xuniq/24c77aacaa7dd441ccfab8166913bb29f814256b/README.md)

> {   seq 1 1250000 | awk '{print "dup_"$1; print "dup_"$1}'; # Duplicated lines   seq 1250001 3750000 | awk '{print "uniq_"$1}';          # Unique lines } | shuf > data.txt
>
> — [raw.githubusercontent.com/lalitshankarch/xuniq/24c77aacaa7dd441ccfa…](https://raw.githubusercontent.com/lalitshankarch/xuniq/24c77aacaa7dd441ccfab8166913bb29f814256b/README.md)

> | `ripuniq < data.txt > /dev/null` | 368.5 ± 4.8 | 363.2 | 377.2 | 4.23 ± 0.24 |
>
> — [raw.githubusercontent.com/wyfo/yuniq/fbb1a014a8ac8f38d5a95eb2afe00b…](https://raw.githubusercontent.com/wyfo/yuniq/fbb1a014a8ac8f38d5a95eb2afe00b1531b2c8f5/README.md)

> | `sort -u data.txt > /dev/null` | 6904.1 ± 52.1 | 6862.5 | 7024.8 | 79.18 ± 4.48 |
>
> — [raw.githubusercontent.com/wyfo/yuniq/fbb1a014a8ac8f38d5a95eb2afe00b…](https://raw.githubusercontent.com/wyfo/yuniq/fbb1a014a8ac8f38d5a95eb2afe00b1531b2c8f5/README.md)

> {   seq 1 1250000 | awk '{print "dup_"$1; print "dup_"$1}'; # Duplicated lines   seq 1250001 3750000 | awk '{print "uniq_"$1}';          # Unique lines } | shuf > data.txt
>
> — [raw.githubusercontent.com/wyfo/yuniq/fbb1a014a8ac8f38d5a95eb2afe00b…](https://raw.githubusercontent.com/wyfo/yuniq/fbb1a014a8ac8f38d5a95eb2afe00b1531b2c8f5/README.md)

</details>
