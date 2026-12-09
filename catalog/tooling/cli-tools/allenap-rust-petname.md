# petname (random human-readable name generator, CLI and library)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Rust rewrite of the petname shell script; about 10x faster per name and far faster in batch mode, though the Go version is said to match it.

| | |
|---|---|
| **Beats** | The upstream petname command (/usr/bin/petname on Ubuntu), which is a shell script |
| **Claimed result** | One name: /usr/bin/petname real 0m0.038s vs 0m0.004s. 1,000 invocations: 0m32.058s vs 0m2.293s. --count=10000000 in 0m0.785s, which the README calls ~408,000 times faster and about 12.7 million petnames a second. Per invocation that is about 9.5x faster for one name and 14x over 1,000 runs (derived from page data) |
| **Workload** | Generating random two-word names: one per process, 1,000 processes in a shell loop, and ten million names from one process with --count |
| **Metric** | wall time (shell `time`, real) |
| **OS** | Ubuntu (implied by /usr/bin/petname; version not stated) |
| **Toolchain** | cargo build --release (rustc version not stated) |
| **Measured** | 2026-03-08 |
| **Last commit** | 2026-08-09 |
| **Platforms** | Any Rust target; library and command-line tool |
| **Install** | cargo install petname (CLI) or cargo add petname (library) |
| **Links** | [repository](https://github.com/allenap/rust-petname) · [documentation](https://docs.rs/petname) · [benchmark](https://github.com/allenap/rust-petname/blob/a80733a5b317dcb0b929a7009490927a0fb190eb/README.md) |

## Verdict

The Rust binary generated one name in 0.004 s against 0.038 s for the upstream script, and 1,000 one-name invocations took 2.293 s against 32.058 s. The baseline is a shell script, though, and the README itself says the Go version is comparable in speed; the headline ~408,000x compares a thousand separate script launches with one Rust process printing ten million names via --count.

**Why tier C:** First-party shell `time` output with no hardware, OS version or build details; the script timings date from 2020 and the Rust timings were updated in 2026, possibly on another machine.

## Use it when

- You generate many names from scripts or pipelines and process start-up cost adds up
- You want the generator as a Rust library

## Skip it when

- You name one thing at a time, where 38 ms against 4 ms makes no difference
- You already use the Go petname, which the README says is comparable in speed

## How it is fast

A compiled binary with the word lists built in starts in milliseconds, where the script spawns a shell and helper processes for every name; --count and --stream generate many names inside one process, writing them into a reused buffer.

## What it costs

- Word lists are compiled into the binary, which makes it larger than the script

## Problems with the evidence

- The baseline is a shell script, not an optimized implementation
- The ~408,000x figure compares per-process generation with batch generation in one process
- The script timings were recorded in 2020 and the Rust ones in 2026; the README does not say they share a machine

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-08</summary>

> $ time /usr/bin/petname fit-lark  real    0m0.038s
>
> — [github.com/allenap/rust-petname/blob/a80733a5b317dcb0b929a700949092…](https://github.com/allenap/rust-petname/blob/a80733a5b317dcb0b929a7009490927a0fb190eb/README.md)

> $ time target/release/petname contiguous-seriema  real    0m0.004s
>
> — [github.com/allenap/rust-petname/blob/a80733a5b317dcb0b929a700949092…](https://github.com/allenap/rust-petname/blob/a80733a5b317dcb0b929a7009490927a0fb190eb/README.md)

> $ time { for i in $(seq 1000); do /usr/bin/petname; done; } > /dev/null  real    0m32.058s
>
> — [github.com/allenap/rust-petname/blob/a80733a5b317dcb0b929a700949092…](https://github.com/allenap/rust-petname/blob/a80733a5b317dcb0b929a7009490927a0fb190eb/README.md)

> $ time { for i in $(seq 1000); do target/release/petname; done; } > /dev/null  real    0m2.293s
>
> — [github.com/allenap/rust-petname/blob/a80733a5b317dcb0b929a700949092…](https://github.com/allenap/rust-petname/blob/a80733a5b317dcb0b929a7009490927a0fb190eb/README.md)

> $ time target/release/petname --count=10000000 > /dev/null  real    0m0.785s
>
> — [github.com/allenap/rust-petname/blob/a80733a5b317dcb0b929a700949092…](https://github.com/allenap/rust-petname/blob/a80733a5b317dcb0b929a7009490927a0fb190eb/README.md)

> That's ~408,000 (four hundred and eight thousand) times faster, for about 12.7 million petnames a second on this hardware.
>
> — [github.com/allenap/rust-petname/blob/a80733a5b317dcb0b929a700949092…](https://github.com/allenap/rust-petname/blob/a80733a5b317dcb0b929a7009490927a0fb190eb/README.md)

> To be fair, `/usr/bin/petname` is a shell script. The Go command-line version (available from the golang-petname package on Ubuntu) is comparable to the Rust version for speed
>
> — [github.com/allenap/rust-petname/blob/a80733a5b317dcb0b929a700949092…](https://github.com/allenap/rust-petname/blob/a80733a5b317dcb0b929a7009490927a0fb190eb/README.md)

</details>
