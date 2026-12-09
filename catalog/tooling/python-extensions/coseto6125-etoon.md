# etoon (Rust/PyO3 TOON encoder for Python, against toons and the official TS SDK)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PyO3 extension, Rust crate and CLI)` · `Apache-2.0` · 🟢 active

> Spec-exact TOON encoder for Python written in Rust: 2.4-7.4x faster than the toons package and 2.9-8.7x faster than the official TypeScript SDK on six payload shapes.

| | |
|---|---|
| **Beats** | toons (alesanfra/toons), which etoon's harness calls the reference Python encoder; py-rtoon and the official @toon-format/toon 4.4 TypeScript SDK alongside |
| **Claimed result** | Per-call encode: 1000 uniform objects 181 µs vs toons 802 µs (4.4×) vs TS SDK 535 µs (3.0×); deep nested 124 µs vs 302 µs (2.4×) vs 674 µs (5.4×); 1000 string records 97 µs vs 714 µs (7.4×); 500 mixed objects 141 µs vs 708 µs (5.0×) vs 1235 µs (8.7×); README: 2.4–8.7× faster than every other encoder |
| **Workload** | Encoding six generated Python payloads (uniform tabular objects, deep nesting, string records, mixed objects, nested field groups, keyed tabular rows) to TOON spec v4.4 text |
| **Metric** | best-of-7 average per-call time over 2000 calls |
| **Hardware** | Unstated |
| **Toolchain** | @toon-format/toon 4.4 (TS) on Node; Python versions unstated |
| **Last commit** | 2026-11-05 |
| **Platforms** | Python wheels and prebuilt CLI binaries for Linux, macOS and Windows (x86-64, aarch64) |
| **Install** | pip install etoon, or cargo install etoon for the CLI |
| **Links** | [repository](https://github.com/coseto6125/etoon) · [benchmark](https://github.com/coseto6125/etoon/blob/26dea20d8bf65a04689764e60b48e96f20f0a928/README.md) |

## Verdict

On six payload shapes in the repository's harness (best-of-7 x 2000 calls, output compared byte for byte), etoon encoded 2.4-7.4x faster than toons and 2.9-8.7x faster than the official TypeScript SDK, and it was the only encoder besides the TS SDK whose output matched the spec on all six. The harness is public and fair in method (in-process calls, warm-up, best-of rounds); the TS SDK is timed in a Node sidecar, so that column compares runtimes as well as code, and no machine is named.

**Why tier C:** First-party; the comparison script and Node sidecar are in the repository and check output parity, but no CPU, OS or Python/Node versions are given.

## Use it when

- You convert JSON-like data to TOON in Python to cut LLM prompt tokens, at volume

## Skip it when

- You only encode occasionally: a few hundred microseconds per call will not matter
- You need decoding as well as encoding; the benchmark covers encoding only

## How it is fast

It walks Python objects directly from Rust through PyO3 (sonic-rs for JSON input), writes into one output buffer, and detects tabular arrays in a single pass, instead of building intermediate Python strings and lists.

## What it costs

- A compiled extension instead of a pure-Python package

## Problems with the evidence

- No hardware or interpreter versions stated
- The TS SDK column includes Node vs CPython runtime differences
- The CLI adds process spawn and pipe I/O on top of these numbers

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Per-call encode time across representative payloads (`etoon` = Python/PyO3, best-of-7 × 2000 calls). `✓` = output byte-identical to etoon
>
> — [github.com/coseto6125/etoon/blob/26dea20d8bf65a04689764e60b48e96f20…](https://github.com/coseto6125/etoon/blob/26dea20d8bf65a04689764e60b48e96f20f0a928/README.md)

> | 1000 uniform objects     | 181 µs  | 802 µs (4.4×✓)  | 846 µs (4.7×✗)  | 535 µs (3.0×✓)             | | deep nested              | 124 µs  | 302 µs (2.4×✓)  | 723 µs (5.8×✗)  | 674 µs (5.4×✓)             | | 1000 string records      | 97 µs   | 714 µs (7.4×✓)  | 595 µs (6.1×✓)  | 633 µs (6.5×✓)             | | 500 mixed objects        | 141 µs  | 708 µs (5.0×✓)  | 605 µs (4.3×✗)  | 1235 µs (8.7×…
>
> — [github.com/coseto6125/etoon/blob/26dea20d8bf65a04689764e60b48e96f20…](https://github.com/coseto6125/etoon/blob/26dea20d8bf65a04689764e60b48e96f20f0a928/README.md)

> **2.4–8.7× faster** than every other encoder, with **byte-identical, spec-canonical** output: only the official TS SDK matches etoon byte-for-byte on all six payloads.
>
> — [github.com/coseto6125/etoon/blob/26dea20d8bf65a04689764e60b48e96f20…](https://github.com/coseto6125/etoon/blob/26dea20d8bf65a04689764e60b48e96f20f0a928/README.md)

> **Up to 7.4× faster than `toons`**, **2.9–8.7× faster than the official TS SDK**
>
> — [github.com/coseto6125/etoon/blob/26dea20d8bf65a04689764e60b48e96f20…](https://github.com/coseto6125/etoon/blob/26dea20d8bf65a04689764e60b48e96f20f0a928/README.md)

>   - toons      (reference Python encoder, Apache 2.0 — alesanfra/toons)
>
> — [github.com/coseto6125/etoon/blob/26dea20d8bf65a04689764e60b48e96f20…](https://github.com/coseto6125/etoon/blob/26dea20d8bf65a04689764e60b48e96f20f0a928/benches/compare.py)

>   - TS SDK     (@toon-format/toon, via the benches/ts_bench.mjs Node sidecar)
>
> — [github.com/coseto6125/etoon/blob/26dea20d8bf65a04689764e60b48e96f20…](https://github.com/coseto6125/etoon/blob/26dea20d8bf65a04689764e60b48e96f20f0a928/benches/compare.py)

> The CLI (`… | etoon`) adds process-spawn + pipe I/O on top
>
> — [github.com/coseto6125/etoon/blob/26dea20d8bf65a04689764e60b48e96f20…](https://github.com/coseto6125/etoon/blob/26dea20d8bf65a04689764e60b48e96f20f0a928/README.md)

</details>
