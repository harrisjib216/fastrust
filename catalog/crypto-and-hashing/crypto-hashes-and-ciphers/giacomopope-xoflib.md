# xoflib (streaming SHAKE, TurboSHAKE, Ascon and BLAKE3 XOFs for Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Cryptographic hashes and ciphers](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PyO3 over RustCrypto sha3, ascon-hash and blake3)` · `MIT` · 🟡 stale

> Streaming XOF reader for Python (SHAKE, TurboSHAKE, Ascon, BLAKE3); as fast as hashlib for SHAKE, not faster, but without hashlib's up-front buffer.

| | |
|---|---|
| **Beats** | hashlib.shake_256 (OpenSSL) and pycryptodome's SHAKE256 |
| **Claimed result** | SHAKE256, 1 byte x 10000: xoflib 0.69s, hashlib 0.65s, pycryptodome 1.82s; 10000 bytes x 1000: 5.82s vs 5.77s vs 5.85s |
| **Workload** | Absorbing data then reading XOF output in n chunks of c bytes and XOR-folding them |
| **Metric** | Total seconds |
| **Last commit** | 2025-08-19 |
| **Platforms** | CPython wheels up to 3.13 |
| **Install** | pip install xoflib |
| **Links** | [repository](https://github.com/giacomopope/xoflib) · [documentation](https://pypi.org/project/xoflib/) · [benchmark](https://github.com/giacomopope/xoflib/blob/a036b4edea43a307d9533c7925f45cac8bd77854/README.md#benchmarking-against-hashlib) |

## Verdict

The README makes a modest claim and its numbers support it: reading SHAKE256 output in chunks, xoflib is level with hashlib (0.69 s vs 0.65 s for 10,000 one-byte reads; 5.82 vs 5.77 s for 10,000-byte reads) and faster than pycryptodome only for small reads (0.69 vs 1.82 s), converging at 1,000+ bytes. The real gain is memory and API: hashlib must be asked for all n*c bytes up front, while xoflib streams. There is no speed reason to switch from hashlib for SHAKE.

**Why tier C:** First-party with the benchmark script public; the hashlib comparison's machine and versions are not stated (the throughput tables name an Intel Core i7-9750H and an Apple M2).

## Use it when

- Lattice-crypto or protocol code that reads an unknown amount of XOF output incrementally
- You need TurboSHAKE, Ascon-XOF or a BLAKE3 XOF, which hashlib lacks

## Skip it when

- One-shot SHAKE digests: hashlib is equally fast and built in

## How it is fast

Keeps the sponge state in Rust and squeezes only the bytes requested per read() call, so repeated small reads cost no more than one big hashlib digest; RustCrypto's sha3 uses its asm feature.

## What it costs

- Extra dependency for a hashlib feature

## Problems with the evidence

- Speed parity with hashlib, not a speedup

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> We find that `xoflib` performs equally with `hashlib` and is faster than the XOFs available `pycryptodome`.
>
> — [github.com/giacomopope/xoflib/blob/a036b4edea43a307d9533c7925f45cac…](https://github.com/giacomopope/xoflib/blob/a036b4edea43a307d9533c7925f45cac8bd77854/README.md)

> Benchmarking Shake256:
>
> — [github.com/giacomopope/xoflib/blob/a036b4edea43a307d9533c7925f45cac…](https://github.com/giacomopope/xoflib/blob/a036b4edea43a307d9533c7925f45cac8bd77854/README.md)

> Requesting 1 bytes from XOF 10000 times xoflib: 0.69s hashlib (single call): 0.65s hashlib (streaming): 0.82s pycryptodome: 1.82s
>
> — [github.com/giacomopope/xoflib/blob/a036b4edea43a307d9533c7925f45cac…](https://github.com/giacomopope/xoflib/blob/a036b4edea43a307d9533c7925f45cac8bd77854/README.md)

> Requesting 10000 bytes from XOF 1000 times xoflib: 5.82s hashlib (single call): 5.77s hashlib (streaming): 6.37s pycryptodome: 5.85s
>
> — [github.com/giacomopope/xoflib/blob/a036b4edea43a307d9533c7925f45cac…](https://github.com/giacomopope/xoflib/blob/a036b4edea43a307d9533c7925f45cac8bd77854/README.md)

> where as `hashlib` requires the potentially colossal amount of `n * c` bytes of memory
>
> — [github.com/giacomopope/xoflib/blob/a036b4edea43a307d9533c7925f45cac…](https://github.com/giacomopope/xoflib/blob/a036b4edea43a307d9533c7925f45cac8bd77854/README.md)

</details>
