# thriftrs2 (Rust Apache Thrift toolkit for Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Protocol Buffers and RPC](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3) codecs, client and server` · `MIT` · 🟡 stale

> A Rust Thrift codec and RPC stack for Python; its big wins over thriftpy2 come from pure-Python JSON and a TCP_NODELAY difference, and framed binary RPC is about 1.4-1.7x faster.

| | |
|---|---|
| **Beats** | thriftpy2 (Cython-accelerated binary protocol and transports; pure-Python JSON protocol) |
| **Claimed result** | JSON serialize 2.9–10.1×, deserialize 2.2–3.3× vs thriftpy2; RPC get_batch ~11 KB Binary Framed 1.36×-1.69× (15,480 req/s at conc=1); Binary Buffered 547× at conc=1 falling to 7.1× at conc=64 (TCP_NODELAY artefact) |
| **Workload** | Thrift struct ser/de at 36 B to 100 KB, and a get_batch RPC (~11 KB) over loopback at 1-64 concurrent clients |
| **Metric** | ops/s and requests/s; 500 ser/de and 1K RPC iterations, 50 warm-up, 3 runs |
| **Hardware** | AMD Ryzen 9950X3D |
| **Last commit** | 2026-05-07 |
| **Platforms** | CPython 3.9+ wheels |
| **Install** | pip install thriftrs2 |
| **Links** | [repository](https://github.com/cherrylemon/thriftrs2) · [documentation](https://pypi.org/project/thriftrs2/) · [benchmark](https://github.com/cherrylemon/thriftrs2/blob/46f827eba4f40eeb7ac5dd63c687d12693616701/README.md#performance) |

## Verdict

The published thriftpy2 comparisons pick the weak spots. For ser/de, the only rows against thriftpy2 use the JSON protocol, which thriftpy2 implements in pure Python: serialize 2.9-10.1x and deserialize 2.2-3.3x faster. The binary and compact rows, the usual Thrift wire formats, where thriftpy2 has Cython code, give no thriftpy2 numbers. The 547x RPC headline (Binary, Buffered, concurrency 1) means thriftpy2 managed only about 24 req/s (13,233 / 547, derived from page data), roughly 41 ms per call. That fits a Nagle/delayed-ACK stall: thriftrs2 sets TCP_NODELAY on its client and server sockets, and the thriftpy2 side runs with defaults. With framed transport, where each call is one write, the gap is 1.36x-1.69x, and JSON RPC is 1.15x-1.36x.

**Why tier C:** First-party with a committed harness and a named CPU (AMD Ryzen 9950X3D), but no OS, Python or Rust versions.

## Use it when

- You use thriftpy2 with the JSON protocol
- You want a Rust Thrift server behind Python handlers

## Skip it when

- You need evidence for the binary or compact protocol against thriftpy2's Cython code (not published)
- Your thriftpy2 RPC already uses framed transport, where the gain is 1.4-1.7x

## How it is fast

Thrift encoding and decoding plus socket I/O run in Rust; JSON decoding goes straight from serde_json values to Python objects.

## What it costs

- Separate IDL loading path from thriftpy2

## Problems with the evidence

- 547x buffered RPC figure reflects TCP_NODELAY on one side only
- No thriftpy2 numbers for binary/compact ser/de
- Still missing JSON envelope output

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> | simple | 36 B | 3,108,918 ops/s | **10.1×** | 1,143,568 ops/s | **3.3×** | | complex | ~1 KB | 131,788 ops/s | **5.6×** | 76,620 ops/s | **2.4×** | | large | ~11 KB | 7,155 ops/s | **2.9×** | 8,566 ops/s | **3.0×** | | xlarge | ~100 KB | 776 ops/s | **2.9×** | 646 ops/s | **2.2×** |
>
> — [github.com/cherrylemon/thriftrs2/blob/46f827eba4f40eeb7ac5dd63c687d…](https://github.com/cherrylemon/thriftrs2/blob/46f827eba4f40eeb7ac5dd63c687d12693616701/README.md)

> Serialization runs 2.9–10.1× faster. Deserialization leads 2.2–3.3× across all payload sizes, reversing the pre-optimization gap at large payloads.
>
> — [github.com/cherrylemon/thriftrs2/blob/46f827eba4f40eeb7ac5dd63c687d…](https://github.com/cherrylemon/thriftrs2/blob/46f827eba4f40eeb7ac5dd63c687d12693616701/README.md)

> | Binary | Buffered | 13,233 (**547×**) | 15,009 (**155×**) | 11,739 (**31×**) | 10,393 (**7.1×**) | | Binary | Framed | 15,480 (**1.36×**) | 13,548 (**1.59×**) | 12,221 (**1.69×**) | 10,750 (**1.40×**) | | JSON | Buffered | 1,335 (**1.15×**) | 1,457 (**1.33×**) | 1,147 (**1.22×**) | 1,161 (**1.33×**) |
>
> — [github.com/cherrylemon/thriftrs2/blob/46f827eba4f40eeb7ac5dd63c687d…](https://github.com/cherrylemon/thriftrs2/blob/46f827eba4f40eeb7ac5dd63c687d12693616701/README.md)

> Results from `benchmark_all.py` (500 ser/de, 1K RPC iterations, 50 warmup, 3 runs, on AMD Ryzen 9950X3D). All comparisons vs thriftpy2.
>
> — [github.com/cherrylemon/thriftrs2/blob/46f827eba4f40eeb7ac5dd63c687d…](https://github.com/cherrylemon/thriftrs2/blob/46f827eba4f40eeb7ac5dd63c687d12693616701/README.md)

> ### RPC: `get_batch` (~11 KB) — throughput (req/s) and speedup
>
> — [github.com/cherrylemon/thriftrs2/blob/46f827eba4f40eeb7ac5dd63c687d…](https://github.com/cherrylemon/thriftrs2/blob/46f827eba4f40eeb7ac5dd63c687d12693616701/README.md)

> let _ = stream.set_nodelay(true);
>
> — [github.com/cherrylemon/thriftrs2/blob/46f827eba4f40eeb7ac5dd63c687d…](https://github.com/cherrylemon/thriftrs2/blob/46f827eba4f40eeb7ac5dd63c687d12693616701/src/python/client.rs)

>     tp2_transport: Any = TCyBufferedTransportFactory
>
> — [github.com/cherrylemon/thriftrs2/blob/46f827eba4f40eeb7ac5dd63c687d…](https://github.com/cherrylemon/thriftrs2/blob/46f827eba4f40eeb7ac5dd63c687d12693616701/examples/benchmark_all.py)

</details>
