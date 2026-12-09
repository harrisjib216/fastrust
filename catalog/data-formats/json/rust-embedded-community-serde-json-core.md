# serde-json-core (heap-free JSON for no_std, against Parson in C firmware)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [JSON](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> serde JSON for no_std without a heap; replaced Parson's 25.6 KB heap peak in an MCU firmware, but its serialization code was 1.9x larger.

| | |
|---|---|
| **Beats** | Parson (C JSON library that builds a heap-allocated tree through newlib malloc), in the C version of the same STM32U585 datalogger firmware |
| **Claimed result** | README: 'serde-json for no_std programs'. Ariel OS study, Cortex-M33: C firmware peak heap 25,600 B 'entirely attributable to Parson's dynamic allocation of JSON tree nodes', Rust firmware 'no heap'; serialization code 11,433 vs 6,050 bytes (Rust vs C). About 1.9x more serialization flash, 25.6 KB less heap (derived from page data) |
| **Workload** | JSON command/response handling against a DTDL device model in sensor-datalogger firmware (deserializing commands into a nested struct of the device model). |
| **Metric** | heap RAM and code size (bytes) |
| **Hardware** | ST SensorTile.box Pro: STM32U585AII6Q (Cortex-M33) at 160 MHz |
| **OS** | Ariel OS (Rust) vs bare-metal C with newlib |
| **Toolchain** | C built with LTO and -Os; Rust settings not stated |
| **Measured** | 2026-05 |
| **Last commit** | 2026-10-08 |
| **Platforms** | Any target; no_std without alloc |
| **Install** | cargo add serde-json-core (with heapless for owned strings and vectors) |
| **Links** | [repository](https://github.com/rust-embedded-community/serde-json-core) · [documentation](https://docs.rs/serde-json-core) · [benchmark](https://arxiv.org/html/2604.25679v2) |

## Verdict

In the Ariel OS industrial study, serde-json-core removed all heap use: the C firmware's measured 25,600-byte heap peak came entirely from Parson's JSON tree, while the Rust firmware ran with no heap and a smaller total RAM. But its serialization code was 11,433 bytes against 6,050 for Parson (about 1.9x), from serde's monomorphization. No parse or serialize speed was measured.

**Why tier B:** Measured by a team independent of serde-json-core's maintainers (the Ariel OS authors), with bloaty and cargo-bloat on real firmware, but as one component of whole-firmware comparison; the source of neither firmware is published.

## Use it when

- Firmware with no heap or a strict static-memory rule that still has to exchange JSON with a host or cloud service
- The JSON shape is known at compile time and fits fixed-capacity buffers

## Skip it when

- Flash is tighter than RAM: serialization code was 11,433 bytes against 6,050 for Parson
- You need to walk arbitrary JSON whose schema is not known at compile time

## How it is fast

Deserialization goes straight into typed structs on the stack or in statics, with fixed-capacity heapless strings and vectors for variable parts, so no intermediate tree and no allocator are needed. Parson parses into a generic node tree allocated with malloc. The cost is code size: serde generates a separate (de)serializer per type.

## What it costs

- Fixed capacities must be chosen up front and overflow is an error
- Code size grows with every serialized type

## Problems with the evidence

- One firmware; the RAM saving is the heap that Parson allocates, measured as a peak that depends on test coverage
- No speed comparison was made

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> > [`serde-json`] for `no_std` programs
>
> — [github.com/rust-embedded-community/serde-json-core/blob/3dba00595da…](https://github.com/rust-embedded-community/serde-json-core/blob/3dba00595da6f0bcdb04a190256dd63025c4d5b7/README.md)

> The heap is entirely attributable to Parson’s dynamic allocation of JSON tree nodes; serde-json-core eliminates dynamic allocation by deserializing directly into typed stack structs
>
> — [arxiv.org/html/2604.25679v2](https://arxiv.org/html/2604.25679v2)

> VDL-C uses a 2,048 B stack, 14,960 B of static memory, and a measured peak of 25,600 B of heap, totalling 44,656 B. VDL-Rust uses a 10,240 B stack, 14,400 B of static memory, and no heap
>
> — [arxiv.org/html/2604.25679v2](https://arxiv.org/html/2604.25679v2)

> driven by application logic (24,064 vs. 18,084 bytes) and serialization (11,433 vs. 6,050 bytes), the latter a consequence of serde’s compile-time monomorphization.
>
> — [arxiv.org/html/2604.25679v2](https://arxiv.org/html/2604.25679v2)

> The SensorTile.box Pro is based on an ARM Cortex-M33 microcontroller (STM32U585AII6Q) clocked at 160 MHz
>
> — [arxiv.org/html/2604.25679v2](https://arxiv.org/html/2604.25679v2)

</details>
