# isplit-rs (lazy str.split iterator for Python, PyO3)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3) with a pure-Python fallback` · `MIT` · 🟢 active

> Lazy str.split iterator for Python in Rust; its 50x first-field wins come from not copying the string tail, and Rust adds about 2x over a pure-Python generator.

| | |
|---|---|
| **Beats** | CPython's str.split / str.partition, and the package's own pure-Python generator (str.find plus slicing) |
| **Claimed result** | First field only, ~1 MB: next(isplit(...)) 0.3 us vs split(",", 1)[0] 14.6 us vs partition 16.2 us vs split(",")[0] 1774.0 us; ~1 KB: 0.3 vs 0.4 us. Forum: Rust bindings 'about ±2x faster than the pure-Python equivalent' |
| **Workload** | Extract only the first comma-separated field (separator at index 8) from strings of ~1 KB to ~1 MB; median of repeated timed calls |
| **Metric** | median time per call |
| **Hardware** | macOS arm64 (model not stated) |
| **OS** | macOS |
| **Toolchain** | CPython 3.12; isplit-rs with pyo3 0.23 (abi3) |
| **Last commit** | 2026-09-16 |
| **Platforms** | CPython 3.9+ (abi3 wheels); pure-Python fallback elsewhere |
| **Install** | pip install isplit-rs |
| **Links** | [repository](https://github.com/alexprengere/isplit) · [documentation](https://pypi.org/project/isplit-rs/) · [benchmark](https://github.com/alexprengere/isplit/blob/53601e42a289e9f4483a0e34f85a4816f8f02441/README.md) |

## Verdict

The README's big numbers are for taking only the first field of a long string: next(isplit(...)) stays at 0.3 us while s.split(',', 1)[0] reaches 14.6 us and partition 16.2 us at ~1 MB, because those copy the whole remainder into a second string; at ~1 KB the gap is 0.3 vs 0.4 us. That is laziness, not Rust: the package's pure-Python fallback (str.find plus a slice) also avoids the copy and was never put in the table, and the author's forum post puts the Rust layer at only 'about ±2x' over that pure-Python code. For full splits the README itself recommends str.split.

**Why tier C:** First-party single local run (CPython 3.12, macOS arm64, CPU model not named); the benchmark script is in the repository.

## Use it when

- Tokenizer-style loops that consume only the first few fields of long strings and run hot enough that a pure-Python generator's overhead shows

## Skip it when

- You need every field: the README itself recommends str.split
- You need one field: s[:s.find(sep)] or a find-based generator avoids the copy without a dependency

## How it is fast

The iterator scans for the separator and yields each piece as found, so taking the first field costs only the bytes before the first separator; s.split(sep, 1) and partition() also build a string from the remaining megabyte. The Rust iterator holds the source string and a byte offset and does the scan and slicing in native code instead of a Python generator calling str.find.

## What it costs

- A compiled dependency for a few lines of Python
- Returns an iterator, so indexing or len() needs a list() first

## Problems with the evidence

- One local run; the table compares against eager stdlib calls that copy the remainder, not against find plus slicing
- Rust-versus-pure-Python figure (about 2x) is a forum remark without a published table

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> It includes Rust bindings which are about ±2x faster than the pure-Python equivalent code above.
>
> — [discuss.python.org/t/string-isplit-iterator-based-split-for-strings…](https://discuss.python.org/t/string-isplit-iterator-based-split-for-strings/7533)

> One local CPython 3.12 / macOS arm64 run, extracting only the first field with the first separator at index 8:
>
> — [github.com/alexprengere/isplit/blob/53601e42a289e9f4483a0e34f85a481…](https://github.com/alexprengere/isplit/blob/53601e42a289e9f4483a0e34f85a4816f8f02441/README.md)

> | Input size | `split(",")[0]` | `split(",", 1)[0]` | `partition(",")[0]` | `next(isplit(...))` |
>
> — [github.com/alexprengere/isplit/blob/53601e42a289e9f4483a0e34f85a481…](https://github.com/alexprengere/isplit/blob/53601e42a289e9f4483a0e34f85a4816f8f02441/README.md)

> | ~1 MB | 1774.0 us | 14.6 us | 16.2 us | 0.3 us |
>
> — [github.com/alexprengere/isplit/blob/53601e42a289e9f4483a0e34f85a481…](https://github.com/alexprengere/isplit/blob/53601e42a289e9f4483a0e34f85a4816f8f02441/README.md)

> | ~1 KB | 1.8 us | 0.4 us | 0.3 us | 0.3 us |
>
> — [github.com/alexprengere/isplit/blob/53601e42a289e9f4483a0e34f85a481…](https://github.com/alexprengere/isplit/blob/53601e42a289e9f4483a0e34f85a4816f8f02441/README.md)

> When you need every piece as a list, CPython's built-in `str.split` is usually the best choice.
>
> — [github.com/alexprengere/isplit/blob/53601e42a289e9f4483a0e34f85a481…](https://github.com/alexprengere/isplit/blob/53601e42a289e9f4483a0e34f85a4816f8f02441/README.md)

> index = s.find(sep, start)
>
> — [github.com/alexprengere/isplit/blob/53601e42a289e9f4483a0e34f85a481…](https://github.com/alexprengere/isplit/blob/53601e42a289e9f4483a0e34f85a4816f8f02441/src/isplit/__init__.py)

> pyo3 = { version = "0.23", features = ["abi3-py39", "extension-module"] }
>
> — [github.com/alexprengere/isplit/blob/53601e42a289e9f4483a0e34f85a481…](https://github.com/alexprengere/isplit/blob/53601e42a289e9f4483a0e34f85a4816f8f02441/Cargo.toml)

</details>
