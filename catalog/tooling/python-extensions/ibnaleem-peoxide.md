# peoxide (PE file parser for Python, pefile-compatible)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (on goblin) with PyO3 bindings` · `GPL-3.0` · 🟢 active

> Read-only PE parser for Python in Rust with pefile's attribute names; parses Windows DLLs 40x faster than pefile doing the same work (121x against pefile's default full parse).

| | |
|---|---|
| **Beats** | pefile, the pure-Python PE parser (version not stated), timed both limited to the structures peoxide parses and as a default pefile.PE(path) full parse |
| **Claimed result** | 75 DLLs from C:\Windows\System32\wbem (25 MB), median of 5 rounds: peoxide 25.0 ms total (0.334 ms per file) vs pefile limited to the same work 1,003.7 ms (13.383 ms, 40.1x) and pefile's default full parse 3,039.2 ms (40.523 ms, 121.4x). |
| **Workload** | Parse each file from in-memory bytes and read every header, section, import and export back out, so lazy parsing can't win; pefile timed once restricted to peoxide's scope (headers, sections, imports, delay imports, exports, debug, relocations, resources with string tables and version info) and once as a default full parse. |
| **Metric** | total and per-file parse time (ms) |
| **Hardware** | One Windows 11 machine (CPU not stated) |
| **OS** | Windows 11 |
| **Toolchain** | Release build through maturin (rustc version not stated) |
| **Measured** | 2026 |
| **Last commit** | 2026-12-08 |
| **Platforms** | CPython 3.8+ and PyPy; the 0.0.1 release ships one wheel (CPython 3.14, 64-bit Windows) and builds from source elsewhere |
| **Install** | pip install peoxide |
| **Links** | [repository](https://github.com/ibnaleem/peoxide) · [benchmark](https://github.com/ibnaleem/peoxide/blob/6a5987ba361f8212115c2305de44a69eb62df23a/README.md) |

## Verdict

On 75 Windows DLLs peoxide parsed and read back headers, sections, imports, exports and resources 40x faster than pefile doing the same work, after checking the results were equal; the 121x figure is against pefile's default full parse, which also decodes structures peoxide skips, and the README itself calls the 40x row the fair one.

**Why tier C:** First-party README with a public benchmark script and a careful method (parity check, shuffled order, warm-up, median of rounds), but one unnamed Windows 11 machine, no CPU, no pefile version and no rustc version.

## Use it when

- You triage or index large numbers of Windows binaries from Python and only read headers, sections, imports, exports, resources and version info
- Your pefile code is read-only and uses the attributes peoxide mirrors

## Skip it when

- You modify or write PE files, or need structures peoxide doesn't parse (TLS, load config, bound imports and other parts of pefile's full parse)
- You can't build from source and aren't on CPython 3.14 on 64-bit Windows, the only prebuilt wheel in 0.0.1

## How it is fast

pefile builds a Python object per structure field as it walks the file. peoxide parses the whole file in Rust on top of goblin and hands Python finished, read-only objects in one call per file instead of one call per field.

## What it costs

- GPL-3.0, where pefile is MIT: linking it into proprietary tooling has licence consequences
- Read-only: no editing or rewriting of PE files

## Problems with the evidence

- The 121.4x figure compares against a pefile parse that also decodes TLS, load config, bound imports and more; 40.1x is the like-for-like number
- Measured on one machine whose CPU isn't given, with no pefile version stated
- A 0.0.1 release from a single author, published in December 2026

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-08</summary>

> | peoxide | 25.0 ms | 0.334 ms | 1.0x |
>
> — [github.com/ibnaleem/peoxide/blob/6a5987ba361f8212115c2305de44a69eb6…](https://github.com/ibnaleem/peoxide/blob/6a5987ba361f8212115c2305de44a69eb62df23a/README.md)

> | pefile (same work as peoxide) | 1,003.7 ms | 13.383 ms | 40.1x |
>
> — [github.com/ibnaleem/peoxide/blob/6a5987ba361f8212115c2305de44a69eb6…](https://github.com/ibnaleem/peoxide/blob/6a5987ba361f8212115c2305de44a69eb62df23a/README.md)

> | pefile (default full parse) | 3,039.2 ms | 40.523 ms | 121.4x |
>
> — [github.com/ibnaleem/peoxide/blob/6a5987ba361f8212115c2305de44a69eb6…](https://github.com/ibnaleem/peoxide/blob/6a5987ba361f8212115c2305de44a69eb62df23a/README.md)

> Results for the 75 DLLs in `C:\Windows\System32\wbem` (25 MB, 5 rounds, release build, one Windows 11 machine):
>
> — [github.com/ibnaleem/peoxide/blob/6a5987ba361f8212115c2305de44a69eb6…](https://github.com/ibnaleem/peoxide/blob/6a5987ba361f8212115c2305de44a69eb62df23a/README.md)

> The scoped row is the fair comparison. The full-parse row is what you get from a plain `pefile.PE(path)`, which also parses TLS, load config, bound imports and more.
>
> — [github.com/ibnaleem/peoxide/blob/6a5987ba361f8212115c2305de44a69eb6…](https://github.com/ibnaleem/peoxide/blob/6a5987ba361f8212115c2305de44a69eb62df23a/README.md)

> Before timing, it checks that peoxide's results equal pefile's on every file.
>
> — [github.com/ibnaleem/peoxide/blob/6a5987ba361f8212115c2305de44a69eb6…](https://github.com/ibnaleem/peoxide/blob/6a5987ba361f8212115c2305de44a69eb62df23a/README.md)

> the median round is reported
>
> — [github.com/ibnaleem/peoxide/blob/6a5987ba361f8212115c2305de44a69eb6…](https://github.com/ibnaleem/peoxide/blob/6a5987ba361f8212115c2305de44a69eb62df23a/README.md)

> It makes one call into Rust per file, not one per field, which is where the speedup comes from.
>
> — [github.com/ibnaleem/peoxide/blob/6a5987ba361f8212115c2305de44a69eb6…](https://github.com/ibnaleem/peoxide/blob/6a5987ba361f8212115c2305de44a69eb62df23a/README.md)

> The current release, 0.0.1, ships one wheel, for CPython 3.14 on 64-bit Windows.
>
> — [github.com/ibnaleem/peoxide/blob/6a5987ba361f8212115c2305de44a69eb6…](https://github.com/ibnaleem/peoxide/blob/6a5987ba361f8212115c2305de44a69eb62df23a/README.md)

</details>
