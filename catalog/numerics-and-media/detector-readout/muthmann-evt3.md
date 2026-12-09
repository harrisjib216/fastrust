# evt3 (Rust decoder for Prophesee/Metavision EVT 3.0 event-camera files, with Python bindings)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Detector readout and raw-data verification](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (CLI, core crate and PyO3 bindings returning NumPy arrays)` · `MIT` · 🟢 active

> A Rust EVT 3.0 event-camera decoder that converts recordings to CSV 1.6x faster than Prophesee's sample C++ decoder, mostly through faster output formatting.

| | |
|---|---|
| **Beats** | Prophesee's OpenEB sample decoder metavision_evt3_raw_file_decoder.cpp, built with -O3 -DNDEBUG |
| **Claimed result** | Full decode to CSV of 116,300,447 events: Rust CLI 7.414 s (15.69M/s) vs C++ sample decoder 12.028 s (9.67M/s), 1.62x; RSS 63.3 MB vs 28.3 MB |
| **Workload** | Decode a 325 MB EVT 3.0 RAW recording and write CSV to /dev/null |
| **Metric** | mean of five alternating runs after one warm-up |
| **Hardware** | Apple Silicon Mac (model not stated) |
| **OS** | macOS |
| **Toolchain** | C++ reference built with c++ -O3 -DNDEBUG -std=c++17 |
| **Last commit** | 2026-10-25 |
| **Platforms** | CLI binaries for macOS and Linux; CPython wheels |
| **Install** | pip install evt3 |
| **Links** | [repository](https://github.com/muthmann/evt3) · [documentation](https://pypi.org/project/evt3/) · [benchmark](https://github.com/muthmann/evt3/blob/cc15144e8937283e61884c44377d536f97b30d92/README.md#benchmarks) |

## Verdict

The 1.62x is real for the stated task: decoding a 325 MB, 116,300,447-event file to CSV in 7.414 s vs 12.028 s, five alternating runs after warm-up. But calling the baseline 'optimized C++' overstates it. The C++ reference is the vendor's sample program, which builds each CSV line with std::to_string and string concatenation and writes through an ofstream. The Rust CLI writes through a 1 MiB BufWriter, so much of the gain is formatting. The C++ program uses less memory (28.3 MB vs 63.3 MB RSS). Output equality was checked on an 8-MiB input prefix, not the whole file. The hardware is 'Apple Silicon macOS' only. For Python users there is no comparison against another Python reader, only an absolute 55M events/s decode rate.

**Why tier C:** First-party with the committed C++ source, build command and harness, but no CPU model and no raw results.

## Use it when

- You convert Prophesee RAW recordings to CSV or NumPy without installing OpenEB

## Skip it when

- You already use OpenEB's optimized SDK readers (not compared)

## How it is fast

Decodes the 16-bit EVT3 words in a tight loop and writes formatted rows through a large buffered writer.

## What it costs

- About 2x the C++ sample's peak RSS

## Problems with the evidence

- Baseline is a vendor sample program, not OpenEB's SDK decoder
- Output checked on an 8-MiB prefix
- Higher memory than the C++ sample

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> | **Rust CLI** | **7.414 s** | **15.69M/s** | **1.62x** | | C++ reference (`-O3 -DNDEBUG`) | 12.028 s | 9.67M/s | 1.00x |
>
> — [github.com/muthmann/evt3/blob/cc15144e8937283e61884c44377d536f97b30…](https://github.com/muthmann/evt3/blob/cc15144e8937283e61884c44377d536f97b30d92/README.md)

> Tested on Apple Silicon macOS with `laser.raw` (325 MB, 116,300,447 events).
>
> — [github.com/muthmann/evt3/blob/cc15144e8937283e61884c44377d536f97b30…](https://github.com/muthmann/evt3/blob/cc15144e8937283e61884c44377d536f97b30d92/README.md)

> An instrumented run measured 63.3 MB maximum RSS for Rust and 28.3 MB for C++.
>
> — [github.com/muthmann/evt3/blob/cc15144e8937283e61884c44377d536f97b30…](https://github.com/muthmann/evt3/blob/cc15144e8937283e61884c44377d536f97b30d92/README.md)

> The CSV outputs had the same SHA-256 hash on an 8-MiB input prefix.
>
> — [github.com/muthmann/evt3/blob/cc15144e8937283e61884c44377d536f97b30…](https://github.com/muthmann/evt3/blob/cc15144e8937283e61884c44377d536f97b30d92/README.md)

> cd_str += std::to_string(ev_addr_x->x) + "," + std::to_string(current_ev_addr_y) + "," +
>
> — [github.com/muthmann/evt3/blob/cc15144e8937283e61884c44377d536f97b30…](https://github.com/muthmann/evt3/blob/cc15144e8937283e61884c44377d536f97b30d92/cpp_reference/metavision_evt3_raw_file_decoder.cpp)

>  * Copyright (c) Prophesee S.A.
>
> — [github.com/muthmann/evt3/blob/cc15144e8937283e61884c44377d536f97b30…](https://github.com/muthmann/evt3/blob/cc15144e8937283e61884c44377d536f97b30d92/cpp_reference/metavision_evt3_raw_file_decoder.cpp)

> writer: BufWriter::with_capacity(1024 * 1024, writer),
>
> — [github.com/muthmann/evt3/blob/cc15144e8937283e61884c44377d536f97b30…](https://github.com/muthmann/evt3/blob/cc15144e8937283e61884c44377d536f97b30d92/evt3-core/src/output.rs)

</details>
