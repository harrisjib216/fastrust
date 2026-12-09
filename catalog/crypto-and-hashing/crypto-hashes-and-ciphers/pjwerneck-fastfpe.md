# fastfpe (FF1 and FF3-1 format-preserving encryption for Python, in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Cryptographic hashes and ciphers](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PyO3)` · `MIT` · 🟢 active

> FF1/FF3-1 format-preserving encryption for Python backed by the rust-fpe crate, 13-17x faster than the pure-Python ff3 reference package.

| | |
|---|---|
| **Beats** | The ff3 package (mysto/python-fpe), the pure-Python FF3-1 reference implementation |
| **Claimed result** | FF3-1 encrypt+decrypt round trip, 12-byte plaintext: 0.110 vs 0.008 ms/op (13.2x); 24-byte: 0.189 vs 0.011 ms/op (16.8x) |
| **Workload** | 10,000 FF3-1 encrypt+decrypt round trips of random 12- to 24-character plaintexts over a 62-character alphabet, repeated 5 times, through each library's Python API |
| **Metric** | mean time per operation |
| **Hardware** | Intel Core i7-8700 @ 3.20GHz |
| **Last commit** | 2026-02-05 |
| **Platforms** | CPython 3.8+ abi3 wheels for Linux (x86_64, aarch64), macOS universal2 and Windows (x64, arm64) |
| **Install** | pip install fastfpe |
| **Links** | [repository](https://github.com/pjwerneck/fastfpe) · [documentation](https://pypi.org/project/fastfpe/) · [benchmark](https://github.com/pjwerneck/fastfpe/blob/50b12d20517d375435906c031462cfd49f524c9c/README.md#performance) |

## Verdict

An encrypt-plus-decrypt round trip of FF3-1 takes 0.008-0.011 ms against 0.110-0.189 ms for the ff3 package, 13.2x to 16.8x faster, growing with plaintext length; the harness is in tests/benchmark.py.

**Why tier C:** First-party; the CPU and the timeit harness are given, but no Python, Rust or ff3 versions and no date.

## Use it when

- Tokenizing or masking many card numbers, IDs or other fixed-format fields with FF1 or FF3-1 from Python

## Skip it when

- You need only a handful of operations; at about 0.1 ms each the pure-Python package is already fast enough
- New designs that would choose FF3-1: the README itself recommends FF1

## How it is fast

The Feistel rounds, radix conversion and AES calls run in Rust (the rust-fpe crate) in one call per operation, instead of the ff3 package doing per-round big-integer and string arithmetic in Python.

## What it costs

- A compiled wheel instead of a pure-Python dependency

## Problems with the evidence

- The benchmark measures only FF3-1; no FF1 comparison is published
- Single machine, no Python or library versions, no date

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> As expected, fastfpe is much faster than the reference python implementation. The gains are more pronounced with larger plaintexts.
>
> — [github.com/pjwerneck/fastfpe/blob/50b12d20517d375435906c031462cfd49…](https://github.com/pjwerneck/fastfpe/blob/50b12d20517d375435906c031462cfd49f524c9c/README.md)

> The following benchmarks were performed on an Intel(R) Core(TM) i7-8700 CPU @ 3.20GHz.
>
> — [github.com/pjwerneck/fastfpe/blob/50b12d20517d375435906c031462cfd49…](https://github.com/pjwerneck/fastfpe/blob/50b12d20517d375435906c031462cfd49f524c9c/README.md)

> Running 10,000 iterations, 5 times each, 12-byte plaintext --------------------------------------------------  Python implementation: 0.110 ms/op (± 0.001 ms) Rust implementation:   0.008 ms/op (± 0.000 ms) Rust is 13.2x faster
>
> — [github.com/pjwerneck/fastfpe/blob/50b12d20517d375435906c031462cfd49…](https://github.com/pjwerneck/fastfpe/blob/50b12d20517d375435906c031462cfd49f524c9c/README.md)

> Running 10,000 iterations, 5 times each, 24-byte plaintext --------------------------------------------------  Python implementation: 0.189 ms/op (± 0.004 ms) Rust implementation:   0.011 ms/op (± 0.000 ms) Rust is 16.8x faster
>
> — [github.com/pjwerneck/fastfpe/blob/50b12d20517d375435906c031462cfd49…](https://github.com/pjwerneck/fastfpe/blob/50b12d20517d375435906c031462cfd49f524c9c/README.md)

> py_test = "assert py_cipher.decrypt(py_cipher.encrypt(plaintext)) == plaintext"
>
> — [github.com/pjwerneck/fastfpe/blob/50b12d20517d375435906c031462cfd49…](https://github.com/pjwerneck/fastfpe/blob/50b12d20517d375435906c031462cfd49f524c9c/tests/benchmark.py)

</details>
