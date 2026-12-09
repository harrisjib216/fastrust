# WolfPPT Community (Rust-backed python-pptx alternative for editing existing decks)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Documents, PDF and office formats](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust core with a Python facade` · `MIT` · 🟢 active

> Rust-backed .pptx editor with a python-pptx-style API that keeps untouched parts byte-identical; its up-to-561x speed range includes Maven startup.

| | |
|---|---|
| **Beats** | python-pptx 1.0.2, the .NET Open XML SDK and Apache POI round trips |
| **Claimed result** | sdk-preservation run 20260519T034127Z: 2.006x to 561.911x faster round trips than python-pptx, Open XML SDK and Apache POI combined (no per-baseline split published) |
| **Workload** | Open-and-save round trips of the 29-fixture .pptx corpus |
| **Metric** | Wall time per round trip |
| **Hardware** | Unnamed remote host |
| **Last commit** | 2026-11-17 |
| **Platforms** | CPython 3.11-3.14 wheels on Linux x86_64/aarch64 and macOS arm64 |
| **Install** | pip install wolfppt |
| **Links** | [repository](https://github.com/wolfiesch/wolfppt-oss) · [documentation](https://pypi.org/project/wolfppt/) · [benchmark](https://github.com/wolfiesch/wolfppt-oss/blob/5c69182a6f0a0f4599b7c33faab05c9ac56b443c/README.md#benchmark-suite) |

## Verdict

The 2.006x to 561.911x is one range across python-pptx, Open XML SDK and Apache POI lanes from a remote-host run whose per-row results are not published, so no figure can be tied to python-pptx. The top of the range is not a library comparison: the harness times the Apache POI lane by calling `mvn -q ... compile exec:java` in a subprocess for each round trip, so Maven and JVM startup are inside the measurement. The repository's verifiable claim is preservation (untouched parts stay byte-identical where python-pptx rewrites chart parts), not speed.

**Why tier D:** First-party summary range only; the harness is public but the run's per-baseline timings, hardware and versions are not in the repository.

## Use it when

- Editing decks maintained by others where a save must not rewrite themes, layouts or charts

## Skip it when

- Generating new decks from code, or needing python-pptx calls outside WolfPPT's documented subset
- Windows (no wheels listed)

## How it is fast

Edits are applied to the specific XML parts touched while other package parts are copied through unchanged, in a native Rust core, instead of re-serialising every modelled part as python-pptx does.

## What it costs

- Commercial edition needed for .ppt/.odp, rendering and deck assembly

## Problems with the evidence

- No per-baseline timings published
- Apache POI lane times a Maven compile-and-exec per call

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> measured WolfPPT round trips 2.006x to   561.911x faster than the open-source baselines, python-pptx among them.
>
> — [github.com/wolfiesch/wolfppt-oss/blob/5c69182a6f0a0f4599b7c33faab05…](https://github.com/wolfiesch/wolfppt-oss/blob/5c69182a6f0a0f4599b7c33faab05c9ac56b443c/README.md)

> `sdk-preservation` run `20260519T034127Z` passes 56/56 rows across python-pptx, Open XML SDK, Apache POI, and WolfPPT native
>
> — [github.com/wolfiesch/wolfppt-oss/blob/5c69182a6f0a0f4599b7c33faab05…](https://github.com/wolfiesch/wolfppt-oss/blob/5c69182a6f0a0f4599b7c33faab05c9ac56b443c/README.md)

> a python-pptx 1.0.2 open-and-save round trip rewrote the chart   parts and `[Content_Types].xml` of decks with charts
>
> — [github.com/wolfiesch/wolfppt-oss/blob/5c69182a6f0a0f4599b7c33faab05…](https://github.com/wolfiesch/wolfppt-oss/blob/5c69182a6f0a0f4599b7c33faab05c9ac56b443c/README.md)

> "-DskipTests",             "compile",             "exec:java",
>
> — [github.com/wolfiesch/wolfppt-oss/blob/5c69182a6f0a0f4599b7c33faab05…](https://github.com/wolfiesch/wolfppt-oss/blob/5c69182a6f0a0f4599b7c33faab05c9ac56b443c/src/wolfppt/adapters/apache_poi.py)

> start = perf_counter()     result = apache_poi_roundtrip(fixture_path, out)     elapsed_ms = _elapsed_ms(start)
>
> — [github.com/wolfiesch/wolfppt-oss/blob/5c69182a6f0a0f4599b7c33faab05…](https://github.com/wolfiesch/wolfppt-oss/blob/5c69182a6f0a0f4599b7c33faab05c9ac56b443c/src/wolfppt/benchmark_core_operations.py)

</details>
