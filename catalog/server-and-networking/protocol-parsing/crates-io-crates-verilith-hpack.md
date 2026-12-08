# verilith-hpack (Verus-verified HPACK encoder and decoder)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [HTTP, DNS and wire-protocol parsing](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (verified with Verus)` · `MIT OR Apache-2.0` · ⚪ unknown

> A formally verified HPACK codec whose encoder is about 3x faster than h2's on warm connections in its own benchmark, but which hyper and reqwest users cannot plug in.

| | |
|---|---|
| **Beats** | The HPACK encoder inside h2 0.4.21 (hyper's HTTP/2 stack); nghttp2 1.70.0 for the decoder |
| **Claimed result** | Encoder, ns per header block, verilith-hpack against h2 0.4.21: static file responses 197 against 680, browser requests 356 against 1078, API responses 163 against 539, first response of a connection 751 against 844, first request 1278 against 1319 (3.45x, 3.03x, 3.31x, 1.12x, 1.03x) (derived from page data). Decoder against nghttp2 1.70.0: 328.8 against 378.1 ns per block (1.15x) (derived from page data). |
| **Workload** | Encode the header blocks of whole connections (100 responses or requests per connection with 6 to 16 fields, or the first block of a new connection), with a fresh encoder per connection, and check every encoder's output by decoding it. The decoder benchmark decodes the same browser-like header blocks repeatedly through nghttp2's inflater API. |
| **Metric** | time per header block (ns) |
| **Hardware** | Encoder: 4-core cloud VM, Intel Xeon @ 2.1 GHz. Decoder: Apple M3 Pro. |
| **OS** | Linux (encoder), macOS (decoder) |
| **Toolchain** | Rust with -C target-cpu=native and C with -O3 -march=native; rustc version not stated (the crate's MSRV is 1.89) |
| **Measured** | 2026-11 |
| **Platforms** | Any target; also a C library with nghttp2's inflater API |
| **Install** | cargo add verilith-hpack |
| **Links** | [documentation](https://docs.rs/verilith-hpack) · [benchmark](https://docs.rs/crate/verilith-hpack/0.1.0/source/README.md) |

## Verdict

In the README's encoder benchmark verilith-hpack encodes header blocks 3.0x to 3.5x faster than h2's encoder once a connection's dynamic table is warm, but only 1.03x to 1.12x faster on a connection's first block, where h2 also runs fewer instructions. h2's HPACK module is private, so hyper and reqwest users cannot swap it in, and the decoder is compared only with nghttp2 (1.15x on one synthetic workload). The harness is not public.

**Why tier C:** First-party. The README states the machines (a 4-core Intel Xeon cloud VM for the encoder, an Apple M3 Pro for the decoder), the build flags and instruction counts from callgrind, but no rustc version, and the bench/run.sh harness is in neither the published crate nor a public repository.

## Use it when

- You are building your own HTTP/2 implementation and want an HPACK codec with proofs of exact RFC 7541 decoding and linear work
- You maintain a C program on nghttp2 and want a verified inflater behind the same API

## Skip it when

- You use hyper, reqwest, tonic or anything else on h2: h2's HPACK is internal and cannot be replaced
- Most of your connections are short: on a connection's first block the gain is 3% to 12%, and h2 runs fewer instructions there

## How it is fast

Per the README: static table lookups go through a perfect hash of the names, dynamic table lookups through a hash index rather than a scan, and short strings are Huffman-coded in one pass writing 4 bytes at a time. The decoder uses a 4096-entry Huffman table indexed by 12-bit prefixes and moves field buffers into the dynamic table instead of copying them.

## What it costs

- Copies each field into its dynamic table (two allocations per entry until the table fills), where h2 shares buffers
- Depends on vstd, the Verus standard library

## Problems with the evidence

- First-party numbers; the encoder ran on a noisy cloud VM and the decoder on one synthetic workload
- To benchmark h2's encoder, the harness copies h2 and makes its private HPACK module public; that harness is not in the published crate and github.com/verilith/verilith is not publicly reachable
- By the README's own callgrind counts, h2 runs fewer instructions than verilith-hpack on a new connection's first blocks (14,103 against 17,072 and 22,368 against 29,116), because h2's table entries share the caller's reference-counted buffers
- Released on 2026-11-27 as 0.1.0, with 16 downloads when checked
- HPACK is a small part of HTTP/2 request cost, so a faster encoder does not translate into a proportional server speedup

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-08</summary>

> | workload | verilith-hpack | nghttp2 1.70.0 | h2 0.4.21 |
>
> — [docs.rs/crate/verilith-hpack/0.1.0/source/README.md](https://docs.rs/crate/verilith-hpack/0.1.0/source/README.md)

> | static file responses, 100 per connection, 12 fields | **197** (37.2) | 256 (37.2) | 680 (37.2) | | browser requests, 100 per connection, 16 fields | **356** (125.9) | 542 (125.9) | 1078 (125.9) | | API responses, 100 per connection, 6 fields | **163** (36.0) | 512 (35.5) | 539 (35.5) | | first response of a new connection | **751** (187) | 954 (187) | 844 (187) | | first request of a new connec…
>
> — [docs.rs/crate/verilith-hpack/0.1.0/source/README.md](https://docs.rs/crate/verilith-hpack/0.1.0/source/README.md)

> h2 0.4.21's (hyper's HTTP/2 stack; its HPACK module is private, so run.sh copies h2 and makes that one module public)
>
> — [docs.rs/crate/verilith-hpack/0.1.0/source/README.md](https://docs.rs/crate/verilith-hpack/0.1.0/source/README.md)

> On a 4-core cloud VM (Intel Xeon @ 2.1 GHz, Linux), best of five runs, ns per header block (bytes per block):
>
> — [docs.rs/crate/verilith-hpack/0.1.0/source/README.md](https://docs.rs/crate/verilith-hpack/0.1.0/source/README.md)

> and 7,168 / 11,595 / 6,361 / 14,103 / 22,368 for h2. h2 runs fewer instructions on a new connection because its table entries share the caller's reference-counted buffers
>
> — [docs.rs/crate/verilith-hpack/0.1.0/source/README.md](https://docs.rs/crate/verilith-hpack/0.1.0/source/README.md)

> 4,186 / 7,539 / 3,370 / 17,072 / 29,116 for verilith-hpack
>
> — [docs.rs/crate/verilith-hpack/0.1.0/source/README.md](https://docs.rs/crate/verilith-hpack/0.1.0/source/README.md)

> | ns per block | 378.1 | 328.8 | 0.87 |
>
> — [docs.rs/crate/verilith-hpack/0.1.0/source/README.md](https://docs.rs/crate/verilith-hpack/0.1.0/source/README.md)

> On an Apple M3 Pro (macOS, nghttp2 1.70.0, 2000 rounds; five rounds, each running both on a calm machine, median; not pinned to a core, so differences under about 2% are noise):
>
> — [docs.rs/crate/verilith-hpack/0.1.0/source/README.md](https://docs.rs/crate/verilith-hpack/0.1.0/source/README.md)

> All are built with `-C target-cpu=native` / `-O3 -march=native`.
>
> — [docs.rs/crate/verilith-hpack/0.1.0/source/README.md](https://docs.rs/crate/verilith-hpack/0.1.0/source/README.md)

> This is one synthetic workload (decoding the same blocks over and over), not HTTP/2 as a whole.
>
> — [docs.rs/crate/verilith-hpack/0.1.0/source/README.md](https://docs.rs/crate/verilith-hpack/0.1.0/source/README.md)

</details>
