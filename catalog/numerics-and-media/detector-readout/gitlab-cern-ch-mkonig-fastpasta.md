# fastPASTA (ALICE detector raw-data verifier)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Detector readout and raw-data verification](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟡 stale

> Rust verifier for ALICE detector readout data, about 8x faster than rawdata-parser and 480x faster than decode.py on RDH checks.

| | |
|---|---|
| **Beats** | The ALICE ITS team's existing tools: rawdata-parser and the Python decode.py |
| **Claimed result** | Verify all RDHs, 1.5 GB, 1 link: 0.195 s vs rawdata-parser 1.638 s vs decode.py 94.218 s; 3 GB, 2 links: 0.409 s vs 3.068 s; RDHs and payloads, 260 MB: 0.106 s vs decode.py 55.903 s |
| **Workload** | Verifying the RDH headers (and ITS payloads) of ALICE readout files from one or two GBT links |
| **Metric** | wall time (hyperfine mean, warm cache) |
| **Toolchain** | hyperfine with cache warmup; release build |
| **Last commit** | 2024-05-23 |
| **Platforms** | Linux (CERN CentOS Stream machines in the README); any Rust target in principle |
| **Install** | cargo install fastpasta |
| **Links** | [repository](https://gitlab.cern.ch/mkonig/fastpasta) · [documentation](https://docs.rs/fastpasta) · [benchmark](https://gitlab.cern.ch/mkonig/fastpasta/-/raw/bc0f29ab4388bfd85545597e349e73cd55b6cb25/README.md) |

## Verdict

On the same raw files, fastPASTA verifies all RDHs of a 1.5 GB single-link file in 0.195 s vs 1.638 s for rawdata-parser and 94.218 s for decode.py, a 3 GB two-link file in 0.409 s vs 3.068 s, and RDHs plus payloads of a 260 MB file in 0.106 s vs 55.903 s for decode.py; it also checks things the others cannot.

**Why tier C:** First-party hyperfine results with the commands shown, but no hardware and private detector data.

## Use it when

- Validating ALICE ITS readout data at full file sizes, or in CI against reference statistics

## Skip it when

- Data from other experiments: the checks are specific to ALICE RDH and ITS formats

## How it is fast

A compiled, multi-threaded pipeline reads the raw file, splits it by GBT link and validates headers and payloads in parallel, where decode.py is interpreted Python.

## Problems with the evidence

- No hardware or date given for the tables
- Test files are detector data that are not published with the benchmark

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> In the tables below `fastPASTA` is compared with `rawdata-parser` and `decode.py` in typical verification tasks. Hyperfine is used for benchmarking, with `cache warmup`.
>
> — [gitlab.cern.ch/mkonig/fastpasta/-/raw/bc0f29ab4388bfd85545597e349e7…](https://gitlab.cern.ch/mkonig/fastpasta/-/raw/bc0f29ab4388bfd85545597e349e73cd55b6cb25/README.md)

> | fastPASTA      | `fastpasta input.raw check all`                           |  0.195 ± 0.002 |   0.191 |   0.198 |
>
> — [gitlab.cern.ch/mkonig/fastpasta/-/raw/bc0f29ab4388bfd85545597e349e7…](https://gitlab.cern.ch/mkonig/fastpasta/-/raw/bc0f29ab4388bfd85545597e349e73cd55b6cb25/README.md)

> | rawdata-parser | `./rawdata-parser --skip-packet-counter-checks input.raw` |  1.638 ± 0.066 |   1.575 |   1.810 |
>
> — [gitlab.cern.ch/mkonig/fastpasta/-/raw/bc0f29ab4388bfd85545597e349e7…](https://gitlab.cern.ch/mkonig/fastpasta/-/raw/bc0f29ab4388bfd85545597e349e73cd55b6cb25/README.md)

> | decode.py      | `python3 decode.py -i 20522 -f input.raw --skip_data`     | 94.218 ± 0.386 |  93.914 |  94.811 |
>
> — [gitlab.cern.ch/mkonig/fastpasta/-/raw/bc0f29ab4388bfd85545597e349e7…](https://gitlab.cern.ch/mkonig/fastpasta/-/raw/bc0f29ab4388bfd85545597e349e73cd55b6cb25/README.md)

> | fastPASTA      | `fastpasta input.raw check all`                          | 0.409 ± 0.004 |   0.402 |   0.417 |
>
> — [gitlab.cern.ch/mkonig/fastpasta/-/raw/bc0f29ab4388bfd85545597e349e7…](https://gitlab.cern.ch/mkonig/fastpasta/-/raw/bc0f29ab4388bfd85545597e349e73cd55b6cb25/README.md)

> | rawdata-parser | `rawdata-parser input.raw`                               | 3.068 ± 0.028 |   3.012 |   3.105 |
>
> — [gitlab.cern.ch/mkonig/fastpasta/-/raw/bc0f29ab4388bfd85545597e349e7…](https://gitlab.cern.ch/mkonig/fastpasta/-/raw/bc0f29ab4388bfd85545597e349e73cd55b6cb25/README.md)

> | fastPASTA      | `fastpasta input.raw check all its`       |  0.106 ± 0.002 |   0.103 |   0.111 |
>
> — [gitlab.cern.ch/mkonig/fastpasta/-/raw/bc0f29ab4388bfd85545597e349e7…](https://gitlab.cern.ch/mkonig/fastpasta/-/raw/bc0f29ab4388bfd85545597e349e73cd55b6cb25/README.md)

> | decode.py      | `python3 decode.py -i 20522 -f input.raw` | 55.903 ± 0.571 |  54.561 |  56.837 |
>
> — [gitlab.cern.ch/mkonig/fastpasta/-/raw/bc0f29ab4388bfd85545597e349e7…](https://gitlab.cern.ch/mkonig/fastpasta/-/raw/bc0f29ab4388bfd85545597e349e73cd55b6cb25/README.md)

> ### Verifying all RDHs of 1.5 GB file with data from 1 GBT link
>
> — [gitlab.cern.ch/mkonig/fastpasta/-/raw/bc0f29ab4388bfd85545597e349e7…](https://gitlab.cern.ch/mkonig/fastpasta/-/raw/bc0f29ab4388bfd85545597e349e73cd55b6cb25/README.md)

> ### Verifying all RDHs in 3 GB file with data from 2 different GBT links
>
> — [gitlab.cern.ch/mkonig/fastpasta/-/raw/bc0f29ab4388bfd85545597e349e7…](https://gitlab.cern.ch/mkonig/fastpasta/-/raw/bc0f29ab4388bfd85545597e349e73cd55b6cb25/README.md)

> ### Verifying all RDHs and payloads in 260 MB file with data from 1 GBT link
>
> — [gitlab.cern.ch/mkonig/fastpasta/-/raw/bc0f29ab4388bfd85545597e349e7…](https://gitlab.cern.ch/mkonig/fastpasta/-/raw/bc0f29ab4388bfd85545597e349e73cd55b6cb25/README.md)

</details>
