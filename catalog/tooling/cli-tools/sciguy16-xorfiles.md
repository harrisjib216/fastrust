# xorfiles (XOR two files on the command line)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · No open-source license · `Rust` · `GPL-3.0-or-later` · 🔴 abandoned

> CTF file-XOR tool advertised as faster than Python and Ruby, at 6.5 MiB/s because it writes one byte per stdout call.

| | |
|---|---|
| **Beats** | Small Python and Ruby XOR scripts shipped in the repository |
| **Claimed result** | 1 GB file XORed with itself: Rust (files) 6.5 MiB/s, Rust (stdin) 6.4 MiB/s, Python 4.7 MiB/s, Ruby 2.45 MiB/s |
| **Workload** | XOR a 1 GB all-zero file with itself, output piped through pv to /dev/null |
| **Metric** | Throughput (pv) |
| **Measured** | 2020-02 |
| **Last commit** | 2020-02-28 |
| **Platforms** | Any Rust target |
| **Install** | cargo install xorfiles |
| **Links** | [repository](https://github.com/sciguy16/xorfiles) · [benchmark](https://github.com/sciguy16/xorfiles/blob/bcf2797248b6cde8f0d268a11ac8f98b53bc4d61/README.md) |

## Verdict

The 'high throughput compared to Python and Ruby' claim rests on 6.5 MiB/s for Rust against 4.7 MiB/s for Python and 2.45 MiB/s for Ruby: 1.4x over Python. 6.5 MiB/s is a few hundred times slower than memory bandwidth because the Rust code pulls one byte at a time through Bytes iterators and calls io::stdout().write for every output byte, taking the stdout lock each time. The Python side buffers 4 KiB reads but builds a str with chr() per byte. Neither side is a meaningful speed reference, and a buffered chunked XOR in any of the three languages would be far faster.

**Why tier C:** First-party pv throughput numbers with the command and the comparison scripts in the repository; no hardware or versions.

## Use it when

- Small CTF inputs where throughput does not matter

## Skip it when

- Anything over a few megabytes: a buffered chunked XOR is orders of magnitude faster

## How it is fast

It is not: it iterates bytes one at a time and issues a locked stdout write per byte; the only advantage is avoiding the scripts' per-byte string building.

## What it costs

- Stops at the end of the shorter input

## Problems with the evidence

- Per-byte io::stdout().write with the return value ignored
- Python script decodes XORed bytes through chr() and print, so its output is not the raw bytes for values above 127
- No hardware or versions stated

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> * High throughput compared to Python and Ruby implementations
>
> — [github.com/sciguy16/xorfiles/blob/bcf2797248b6cde8f0d268a11ac8f98b5…](https://github.com/sciguy16/xorfiles/blob/bcf2797248b6cde8f0d268a11ac8f98b53bc4d61/README.md)

> | Rust (files)   | 6.5 MiB/s          | | Rust (stdin)   | 6.4 MiB/s          | | Ruby           | 2.45 MiB/s         | | Python         | 4.7 MiB/s          |
>
> — [github.com/sciguy16/xorfiles/blob/bcf2797248b6cde8f0d268a11ac8f98b5…](https://github.com/sciguy16/xorfiles/blob/bcf2797248b6cde8f0d268a11ac8f98b53bc4d61/README.md)

> <implementation> big_file big_file | pv > /dev/null
>
> — [github.com/sciguy16/xorfiles/blob/bcf2797248b6cde8f0d268a11ac8f98b5…](https://github.com/sciguy16/xorfiles/blob/bcf2797248b6cde8f0d268a11ac8f98b53bc4d61/README.md)

> io::stdout().write(&[pair.0 ^ pair.1])?;
>
> — [github.com/sciguy16/xorfiles/blob/bcf2797248b6cde8f0d268a11ac8f98b5…](https://github.com/sciguy16/xorfiles/blob/bcf2797248b6cde8f0d268a11ac8f98b53bc4d61/src/main.rs)

> lambda x: chr(x[0] ^ x[1]),
>
> — [github.com/sciguy16/xorfiles/blob/bcf2797248b6cde8f0d268a11ac8f98b5…](https://github.com/sciguy16/xorfiles/blob/bcf2797248b6cde8f0d268a11ac8f98b53bc4d61/benchmarks/xorfiles.py)

</details>
