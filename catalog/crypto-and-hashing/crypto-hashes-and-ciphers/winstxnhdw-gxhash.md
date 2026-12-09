# gxhash (Python bindings for the gxhash non-cryptographic hash, PyPI: gxhash)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Cryptographic hashes and ciphers](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust (PyO3; gxhash crate, AES-NI/VAES)` · `MIT` · 🟢 active

> Python bindings for the gxhash hash, whose 100x-over-MD5 and 3x-over-xxHash headlines compare against a crypto hash and against single-threaded xxHash.

| | |
|---|---|
| **Beats** | hashlib MD5 and xxhash (python-xxhash) |
| **Claimed result** | '100x faster than MD5' and 'up to 3x faster than xxHash' (async, 16-payload batches, larger payloads) |
| **Workload** | Hash 64 KiB payloads (throughput) and batches of 16 payloads asynchronously |
| **Metric** | MiB/s (chart) |
| **Last commit** | 2026-12-09 |
| **Platforms** | CPython wheels; x86-64 with AES/SSSE3, ARM with AES/NEON |
| **Install** | pip install gxhash |
| **Links** | [repository](https://github.com/winstxnhdw/gxhash) · [documentation](https://pypi.org/project/gxhash/) · [benchmark](https://github.com/winstxnhdw/gxhash/blob/15b78dfb8d08e5548c29028021e0efb898d4a3c1/bench/README.md) |

## Verdict

The README's '100x faster than MD5' compares a non-cryptographic hash with a cryptographic one, which is not a like-for-like default for gxhash's use cases. The 'up to 3x faster than xxHash' comes from the asynchronous-hashing chart, which hashes batches of 16 concurrent payloads so gxhash 'can keep all CPU cores busy', against synchronous xxHash on one thread. Per the bench README, the async API spawns threads for payloads of 4 MiB and above. The benchmark page has a sensible fairness section (warm-up, trimmed means, shuffled seeds), but every result is a chart image on the project wiki, with no hardware, no numbers in the text and no committed raw results. The bench page also says the latency figures 'should not be taken literally' because of harness overhead.

**Why tier D:** Chart-only results on an unpinned wiki page; no hardware or raw data.

## Use it when

- You need a fast non-cryptographic 32/64/128-bit hash in Python on AES-capable CPUs

## Skip it when

- You need a cryptographic hash
- You need a published single-thread comparison with xxhash

## How it is fast

Uses AES instructions (optionally VAES) through the gxhash crate and an async API that spreads large concurrent batches across threads.

## What it costs

- Hybrid build needs VAES and AVX2, or it fails at runtime with an illegal instruction

## Problems with the evidence

- MD5 is not a like-for-like baseline
- 3x is async batches vs synchronous xxHash
- Charts only, no hardware

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> [100x faster than MD5](https://github.com/winstxnhdw/gxhash/tree/main/bench#128-bit-throughput) and up to [3x faster than xxHash](https://github.com/winstxnhdw/gxhash/tree/main/bench#asynchronous-hashing-throughput) on larger payloads.
>
> — [github.com/winstxnhdw/gxhash/blob/15b78dfb8d08e5548c29028021e0efb89…](https://github.com/winstxnhdw/gxhash/blob/15b78dfb8d08e5548c29028021e0efb898d4a3c1/README.md)

> However, when there are concurrent hashing requests, `gxhash` can keep all CPU cores busy and outperform the synchronous variant. In the benchmark below, we used batches of 16 payloads across all payload sizes.
>
> — [github.com/winstxnhdw/gxhash/blob/15b78dfb8d08e5548c29028021e0efb89…](https://github.com/winstxnhdw/gxhash/blob/15b78dfb8d08e5548c29028021e0efb898d4a3c1/bench/README.md)

> The async API will never spawn a thread for payload sizes below 4 MiB
>
> — [github.com/winstxnhdw/gxhash/blob/15b78dfb8d08e5548c29028021e0efb89…](https://github.com/winstxnhdw/gxhash/blob/15b78dfb8d08e5548c29028021e0efb898d4a3c1/bench/README.md)

> The latency values in the charts below **should not** be taken literally
>
> — [github.com/winstxnhdw/gxhash/blob/15b78dfb8d08e5548c29028021e0efb89…](https://github.com/winstxnhdw/gxhash/blob/15b78dfb8d08e5548c29028021e0efb898d4a3c1/bench/README.md)

</details>
