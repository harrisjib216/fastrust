# rusty-rlp (Rust RLP encoder/decoder for Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟡 stale

> PyO3 binding of the OpenEthereum rlp crate that pyrlp uses as its optional backend; about 9x faster RLP encoding and 2.35x faster decoding than pure-Python pyrlp.

| | |
|---|---|
| **Beats** | pyrlp's pure-Python encode_raw/decode_raw (pyrlp, the Ethereum Python RLP library) |
| **Claimed result** | msec per loop, PyRLP vs rusty-rlp: encoding 0.016 vs 0.00173 (~9x); decoding 0.014 vs 0.00595 (~2.35x). |
| **Workload** | Encoding and decoding small RLP lists of four byte strings (8, 32, 1 and 16 bytes), as in Ethereum transaction-like records |
| **Metric** | time per loop (msec), python -m timeit -n 300 |
| **Toolchain** | cargo build --release; python -m timeit -n 300 |
| **Last commit** | 2024-04-17 |
| **Platforms** | CPython 3.8-3.12 wheels via maturin/PyO3 |
| **Install** | pip install rusty-rlp (or pip install 'rlp[rust-backend]' to have pyrlp use it) |
| **Links** | [repository](https://github.com/cburgdorf/rusty-rlp) · [documentation](https://github.com/cburgdorf/rusty-rlp/blob/998bc1a38cb510adbc5257c664c9a7fd20bca8bf/README.md) · [benchmark](https://github.com/cburgdorf/rusty-rlp/blob/998bc1a38cb510adbc5257c664c9a7fd20bca8bf/README.md) |

## Verdict

The README's timeit numbers show encoding at 0.00173 ms per loop against 0.016 ms for pyrlp (~9x) and decoding at 0.00595 ms against 0.014 ms (~2.35x) on small four-field RLP lists. pyrlp itself now lists rusty-rlp as its optional rust-backend extra and dispatches encode_raw/decode_raw to it when installed, which is about as strong an endorsement as a replacement gets. The numbers are old and undated, with no hardware or Python version.

**Why tier C:** First-party; the benchmark (benchmark.py run by make benchmark through python -m timeit -n 300) is public, but no hardware, Python or pyrlp version is given and the numbers predate the 2024 release.

## Use it when

- Your Python code encodes or decodes many RLP items with pyrlp (install the rust-backend extra and pyrlp switches automatically)

## Skip it when

- You need pyrlp's sedes (typed serializers): rusty-rlp only replaces encode_raw/decode_raw

## How it is fast

Encoding and decoding run in the Rust rlp crate (from OpenEthereum) over Python bytes and lists via PyO3, instead of pyrlp's per-item Python recursion.

## What it costs

- A compiled extension (wheels or a Rust toolchain needed)

## Problems with the evidence

- Old, undated microbenchmark without hardware or versions
- pyrlp's fallback warning says the Rust backend was 'Not currently functional for Python 3.11' at the time it was written; the 0.4.0 classifiers list 3.11 and 3.12
- No release since April 2024

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> We provide some benchmarks against [`pyrlp`](https://github.com/ethereum/pyrlp).
>
> — [github.com/cburgdorf/rusty-rlp/blob/998bc1a38cb510adbc5257c664c9a7f…](https://github.com/cburgdorf/rusty-rlp/blob/998bc1a38cb510adbc5257c664c9a7fd20bca8bf/README.md)

> | PyRLP     |  0.016                  |   0.014               | | rusty-rlp |  0.00173 (~9x)          |   0.00595 (~2.35x)    |
>
> — [github.com/cburgdorf/rusty-rlp/blob/998bc1a38cb510adbc5257c664c9a7f…](https://github.com/cburgdorf/rusty-rlp/blob/998bc1a38cb510adbc5257c664c9a7fd20bca8bf/README.md)

> python -m timeit -n 300 -u msec  -s'import benchmark' 'benchmark.bench_rustyrlp_encoding()'
>
> — [github.com/cburgdorf/rusty-rlp/blob/998bc1a38cb510adbc5257c664c9a7f…](https://github.com/cburgdorf/rusty-rlp/blob/998bc1a38cb510adbc5257c664c9a7fd20bca8bf/Makefile)

> bytes([random.getrandbits(8) for _ in range(0, 32)]),
>
> — [github.com/cburgdorf/rusty-rlp/blob/998bc1a38cb510adbc5257c664c9a7f…](https://github.com/cburgdorf/rusty-rlp/blob/998bc1a38cb510adbc5257c664c9a7fd20bca8bf/benchmark.py)

> rust-backend = [     "rusty-rlp>=0.2.1", ]
>
> — [github.com/ethereum/pyrlp/blob/126926353c1e6d99e76ba1cd8c8eb9e84f66…](https://github.com/ethereum/pyrlp/blob/126926353c1e6d99e76ba1cd8c8eb9e84f66af01/pyproject.toml)

> return rusty_rlp.decode_raw(item, strict, preserve_per_item_rlp)
>
> — [github.com/ethereum/pyrlp/blob/126926353c1e6d99e76ba1cd8c8eb9e84f66…](https://github.com/ethereum/pyrlp/blob/126926353c1e6d99e76ba1cd8c8eb9e84f66af01/rlp/codec.py)

> Not currently functional for Python 3.11
>
> — [github.com/ethereum/pyrlp/blob/126926353c1e6d99e76ba1cd8c8eb9e84f66…](https://github.com/ethereum/pyrlp/blob/126926353c1e6d99e76ba1cd8c8eb9e84f66af01/rlp/codec.py)

</details>
