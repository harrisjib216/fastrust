# tldextract-rs (tldextract crate, registered-domain extraction)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [HTTP, DNS and wire-protocol parsing](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Rust port of Python's tldextract; an independent user cut a day-long Python job to 33 minutes, though a hand-tuned extractor was about 8x faster again.

| | |
|---|---|
| **Beats** | Python tldextract (john-kurkowski), which the crate ports |
| **Claimed result** | Python tldextract 'took a day'; tldextract-rs 33 minutes and 3 seconds on 4 processes, 43x overall; on 1 million records tldextract-rs 11.062 seconds vs 1.409 seconds for a hand-written extractor (about 7.9x, derived from page data) and 14.336 seconds for a Go port |
| **Workload** | Extract the registered domain from each PTR name in Rapid7's July 2021 reverse-DNS dataset (1,242,695,760 JSON lines, 125 GB uncompressed), split into four files processed in parallel |
| **Metric** | Wall-clock time for the whole dataset; seconds for a one-million-record sample |
| **Hardware** | Intel Core i5 4670K (4 cores, 3.4 GHz), 16 GB RAM, SSD |
| **OS** | Ubuntu 20.04 LTS |
| **Toolchain** | rustc 1.54.0 (1.56.1 for the follow-up sample), RUSTFLAGS='-Ctarget-cpu=native', cargo build --release |
| **Measured** | 2021-08-25 |
| **Last commit** | 2025-01-02 |
| **Platforms** | Any Rust target with std |
| **Install** | cargo add tldextract |
| **Links** | [repository](https://github.com/dovahcrow/tldextract-rs) · [documentation](https://docs.rs/tldextract) · [benchmark](https://tech.marksblogg.com/rdns-domain-name-tld-extract-rust.html) |

## Verdict

An independent user cut a 1.24-billion-record reverse-DNS extraction from about a day with Python tldextract to 33 minutes 3 seconds with the crate (his '43x'), but the Python figure is a year-older run on a slightly larger dataset, and the Rust run used four processes. His follow-up showed the crate itself was the bottleneck: on one million records a hand-written ASCII fast path took 1.409 s against 11.062 s for tldextract-rs, cutting the full job to about 3.5 minutes. Rust beats the Python library by a wide margin, but this crate leaves most of the available speed unused.

**Why tier B:** Measured and published by a user independent of the crate author (Mark Litwintschik), with CPU, OS, Rust version, build flags and the full program shown; the Python baseline is a recollection of an earlier run, not a same-day measurement.

## Use it when

- You are porting a Python tldextract pipeline and want the same subdomain/domain/suffix split from Rust
- Throughput needs are moderate and a drop-in API matters more than the last 5-10x

## Skip it when

- You process billions of hostnames: a hand-written ASCII fast path was about 8x faster than the crate in the follow-up
- You need an actively released crate; the last release is from 2022

## How it is fast

Native code with the Public Suffix List loaded once into in-memory tables instead of interpreted Python per record; the follow-up shows its URL parsing and Unicode handling, not suffix lookup, set the remaining cost.

## What it costs

- Takes a full URL rather than a bare hostname, so each record is parsed as a URL first
- Optionally fetches and caches the Public Suffix List at runtime

## Problems with the evidence

- The Python baseline is the author's 2020 run on a dataset about 30 million records larger, not a side-by-side measurement
- The Rust run used four processes on four cores; whether the Python run was parallel is not stated
- Implementations in the follow-up used different copies of the Public Suffix List

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-09</summary>

> A rust implementation of tldExtract.
>
> — [github.com/dovahcrow/tldextract-rs/blob/6d94a20ffd0288cf1c5fb281b11…](https://github.com/dovahcrow/tldextract-rs/blob/6d94a20ffd0288cf1c5fb281b1111a321e6bc99a/README.md)

> The extraction process took a day.
>
> — [tech.marksblogg.com/rdns-domain-name-tld-extract-rust.html](https://tech.marksblogg.com/rdns-domain-name-tld-extract-rust.html)

> The CPU is still the same, a 4-core, Intel Core i5 4670K clocked at 3.4 GHz.
>
> — [tech.marksblogg.com/rdns-domain-name-tld-extract-rust.html](https://tech.marksblogg.com/rdns-domain-name-tld-extract-rust.html)

> It has been upgraded to Ubuntu 20.04 LTS with 16 GB of RAM and 1 TB of SSD capacity.
>
> — [tech.marksblogg.com/rdns-domain-name-tld-extract-rust.html](https://tech.marksblogg.com/rdns-domain-name-tld-extract-rust.html)

> I'll use Rustup to install Rust version 1.54.0.
>
> — [tech.marksblogg.com/rdns-domain-name-tld-extract-rust.html](https://tech.marksblogg.com/rdns-domain-name-tld-extract-rust.html)

> contains 1,242,695,760 lines and just over 125 GB of uncompressed data. Note, this is an updated dataset containing ~30M fewer records than the one I used in 2019.
>
> — [tech.marksblogg.com/rdns-domain-name-tld-extract-rust.html](https://tech.marksblogg.com/rdns-domain-name-tld-extract-rust.html)

> I'll split the JSON file up into four separate files so that I can run four processes, one for each file, at the same time.
>
> — [tech.marksblogg.com/rdns-domain-name-tld-extract-rust.html](https://tech.marksblogg.com/rdns-domain-name-tld-extract-rust.html)

> The above finished in 33 minutes and 3 seconds.
>
> — [tech.marksblogg.com/rdns-domain-name-tld-extract-rust.html](https://tech.marksblogg.com/rdns-domain-name-tld-extract-rust.html)

> speeding up the process 43x over what it took to do this last year is fantastic.
>
> — [tech.marksblogg.com/rdns-domain-name-tld-extract-rust.html](https://tech.marksblogg.com/rdns-domain-name-tld-extract-rust.html)

> My Go code originally took 14.336 seconds to process all one million records, my Rust version took 11.062 seconds and Vincent's took 1.409 seconds.
>
> — [tech.marksblogg.com/rdns-domain-name-tld-extract-golang.html](https://tech.marksblogg.com/rdns-domain-name-tld-extract-golang.html)

> Vincent was able to bring the processing time down to around 3.5 minutes
>
> — [tech.marksblogg.com/rdns-domain-name-tld-extract-golang.html](https://tech.marksblogg.com/rdns-domain-name-tld-extract-golang.html)

> This was done with Rust's newer stable channel version 1.56.1.
>
> — [tech.marksblogg.com/rdns-domain-name-tld-extract-golang.html](https://tech.marksblogg.com/rdns-domain-name-tld-extract-golang.html)

> None of these pieces of code share the same public suffixes database
>
> — [tech.marksblogg.com/rdns-domain-name-tld-extract-golang.html](https://tech.marksblogg.com/rdns-domain-name-tld-extract-golang.html)

</details>
