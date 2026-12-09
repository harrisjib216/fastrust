# otadump (Android OTA payload extractor)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Extracts partitions from Android OTA payloads in parallel with input and output verification; a chart shows 2x-5x faster than payload-dumper-go, but with otadump's verification turned off.

| | |
|---|---|
| **Beats** | payload-dumper-go (ssut), the usual fast payload.bin extractor; vm03/payload_dumper (Python) also charted |
| **Claimed result** | Time to extract all partitions, otadump / payload-dumper-go / payload_dumper: SD2A.220601.003 (bluejay) 8s / 40s / 69s; ColorOS 13 F.13 21s / 44s / FAILED. |
| **Workload** | Extracting every partition image from two Android OTA zip files (a Pixel 6a factory OTA and a OnePlus ColorOS 13 OTA) with 12 concurrent workers |
| **Metric** | wall time (s) |
| **Hardware** | AMD Ryzen 5 5600X (12) @ 3.700GHz, 16 GiB RAM, Samsung 970 EVO 250GB |
| **OS** | Pop!_OS 22.04 / Linux 6.0.6 |
| **Last commit** | 2026-06-05 |
| **Platforms** | Linux, macOS, Windows; MSRV 1.85 |
| **Install** | cargo install --locked otadump (needs liblzma, protobuf and pkg-config) |
| **Links** | [repository](https://github.com/crazystylus/otadump) · [documentation](https://github.com/crazystylus/otadump/blob/c0f86affd19cd36df17f9a85451b1cf7e11cf980/README.md) · [benchmark](https://github.com/crazystylus/otadump/blob/c0f86affd19cd36df17f9a85451b1cf7e11cf980/README.md) |

## Verdict

The README's bar chart shows otadump extracting all partitions in 8s against 40s for payload-dumper-go on a Pixel OTA (SD2A.220601.003) and 21s against 44s on a ColorOS 13 OTA, with the Python payload_dumper at 69s and failing on the second. But otadump was run with --no-verify while payload-dumper-go, which verifies its input by default, was not, so the comparison skips the very verification the README advertises; only two files, on a 2022-era setup.

**Why tier D:** First-party chart with bar labels only (no table or run counts); machine stated (Ryzen 5 5600X, Pop!_OS 22.04), tool versions not.

## Use it when

- You extract images from Android OTA zips regularly and want verified output files

## Skip it when

- You choose it for speed alone: the published comparison ran otadump without verification against a verifying payload-dumper-go

## How it is fast

Parallel extraction of partition operations straight from the .zip, using rayon and memory-mapped (memmap2) I/O.

## What it costs

- Needs LZMA and Protobuf libraries to build from source

## Problems with the evidence

- The chart labels bars but not their series; the tool for each value is read from bar order and legend (otadump, payload-dumper-go, payload_dumper)
- otadump ran with --no-verify, payload-dumper-go with default input verification
- Chart-only results from two OTA files, single runs implied
- Tool versions not stated; measured on a 2022-era system (Pop!_OS 22.04, Linux 6.0.6)

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> **Note:** `otadump` was run with args `--no-verify -c 12` and `payload-dumper-go` was run with args `-c 12`
>
> — [github.com/crazystylus/otadump/blob/c0f86affd19cd36df17f9a85451b1cf…](https://github.com/crazystylus/otadump/blob/c0f86affd19cd36df17f9a85451b1cf7e11cf980/README.md)

> - Processor: AMD Ryzen 5 5600X (12) @ 3.700GHz - RAM: 16 GiB - OS: Pop!_OS 22.04 / Linux 6.0.6 - SSD: Samsung 970 EVO 250GB
>
> — [github.com/crazystylus/otadump/blob/c0f86affd19cd36df17f9a85451b1cf…](https://github.com/crazystylus/otadump/blob/c0f86affd19cd36df17f9a85451b1cf7e11cf980/README.md)

> | Input file verification      | ✔                     | ✔                        |                                           |
>
> — [github.com/crazystylus/otadump/blob/c0f86affd19cd36df17f9a85451b1cf…](https://github.com/crazystylus/otadump/blob/c0f86affd19cd36df17f9a85451b1cf7e11cf980/README.md)

> 8s 21s 40s 44s 69s FAILED
>
> — [github.com/crazystylus/otadump/blob/c0f86affd19cd36df17f9a85451b1cf…](https://github.com/crazystylus/otadump/blob/c0f86affd19cd36df17f9a85451b1cf7e11cf980/contrib/benchmarks.svg)

> SD2A.220601.003
>
> — [github.com/crazystylus/otadump/blob/c0f86affd19cd36df17f9a85451b1cf…](https://github.com/crazystylus/otadump/blob/c0f86affd19cd36df17f9a85451b1cf7e11cf980/contrib/benchmarks.svg)

> ColorOS 13 F.13
>
> — [github.com/crazystylus/otadump/blob/c0f86affd19cd36df17f9a85451b1cf…](https://github.com/crazystylus/otadump/blob/c0f86affd19cd36df17f9a85451b1cf7e11cf980/contrib/benchmarks.svg)

> crazystylus/otadump
>
> — [github.com/crazystylus/otadump/blob/c0f86affd19cd36df17f9a85451b1cf…](https://github.com/crazystylus/otadump/blob/c0f86affd19cd36df17f9a85451b1cf7e11cf980/contrib/benchmarks.svg)

> ssut/payload-dumper-go
>
> — [github.com/crazystylus/otadump/blob/c0f86affd19cd36df17f9a85451b1cf…](https://github.com/crazystylus/otadump/blob/c0f86affd19cd36df17f9a85451b1cf7e11cf980/contrib/benchmarks.svg)

</details>
