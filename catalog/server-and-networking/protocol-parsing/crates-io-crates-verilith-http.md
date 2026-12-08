# verilith-http (Verus-verified HTTP/1.1 parser)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [HTTP, DNS and wire-protocol parsing](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (verified with Verus)` · `MIT OR Apache-2.0` · ⚪ unknown

> A formally verified HTTP/1.1 head parser whose own table has it 1.3x to 1.8x faster than httparse through its native API, but not through the httparse-compatible API hyper would use.

| | |
|---|---|
| **Beats** | httparse 1.10 (the parser inside hyper) |
| **Claimed result** | ns per message, verilith-http head only against httparse 1.10: small request 32 against 41, 703-byte request 151 against 246, browser request 262 against 466, response 163 against 233 (1.28x, 1.63x, 1.78x, 1.43x) (derived from page data). Its httparse-compatible API: 50, 188, 331, 219 ns (0.82x, 1.31x, 1.41x, 1.06x against httparse) (derived from page data). picohttpparser in the same run: 38, 193, 335, 196 ns. |
| **Workload** | Parse one HTTP/1.1 head and record the method, target and every header name and value: a 37-byte request with 1 header, picohttpparser's 703-byte bench request with 9 headers, a 1245-byte browser request with 16 headers, and a 440-byte response with 12 headers. Each parser runs in its own process pinned to one core, 15 batches of 50,000 parses, best of 5 runs. |
| **Metric** | time per message (ns) |
| **Hardware** | One 4-vCPU cloud VM, Intel Xeon @ 2.80GHz |
| **Toolchain** | Rust with -C target-cpu=native and C with -O3 -march=native; rustc version not stated (the crate's MSRV is 1.89) |
| **Measured** | 2026-11 |
| **Platforms** | SSE2 scanners on x86_64, NEON on aarch64, scalar elsewhere including WebAssembly; also built as a C library with picohttpparser's and llhttp's APIs |
| **Install** | cargo add verilith-http |
| **Links** | [documentation](https://docs.rs/verilith-http) · [benchmark](https://docs.rs/crate/verilith-http/0.1.0/source/README.md) |

## Verdict

The README's table has its own parse API 1.28x to 1.78x faster than httparse 1.10 on four messages, which matches its 1.3x to 1.8x claim. A hyper user, though, gets its httparse-compatible layer, which in the same table is slower than httparse on the small request (50 against 41 ns) and 1.06x to 1.41x faster on the others. The benchmark code is not public, so none of it can be rerun.

**Why tier C:** First-party numbers from one cloud VM, with the CPU model and build flags stated but no rustc version. The harness (bench/run.sh) is in neither the published crate nor a public repository: the linked GitHub repository returns not found.

## Use it when

- Request smuggling is a concern and you want a parser proven to frame every accepted message the same way as any recipient in its RFC 9112 model
- You can call verilith_http::parse_request directly and HTTP/1 head parsing shows up in profiles

## Skip it when

- You want a drop-in speedup for hyper: the httparse-compatible layer is slower on small requests, and the [patch.crates-io] line the README gives points at a repository that is not public
- You rely on httparse leniencies (obsolete line folding, spaces before the colon, conflicting Content-Length and Transfer-Encoding): verilith-http rejects those messages

## How it is fast

Per the README: field names are scanned 16 bytes at a time with an SSE2 token classifier, the end of a field value is searched for from the start of the line in parallel with the name scan, scans near the end of the buffer reuse a final overlapping 16-byte block instead of a byte loop, and the framing decision (Content-Length, Transfer-Encoding, Host) is folded into the header loop. All of it is inside code proven equal to a specification of RFC 9112.

## What it costs

- Stricter than httparse: hyper 1.7.0's own test suite fails five tests that expect hyper to accept messages verilith-http rejects
- Depends on vstd, the Verus standard library; checking the proofs needs a pinned Verus build
- unsafe code in the C, llhttp and httparse compatibility layers sits outside the verified core

## Problems with the evidence

- First-party numbers from one cloud VM; the README itself says differences under about 10% are within noise there
- The benchmark harness is not in the published crate and github.com/verilith/verilith is not publicly reachable, so the setup cannot be checked or rerun
- Released on 2026-11-27 as 0.1.0, with 13 downloads when checked
- Its head-only column does less than its httparse-compatible column, which adds framing checks and copies into httparse's header type; only the latter is what hyper would call
- The NEON scanners are, by the README's account, tested under qemu but not benchmarked on ARM hardware

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-08</summary>

> Speed: parsing a head, it is faster than picohttpparser, httparse and llhttp on every message benchmarked, requests and responses (1.3x to 1.8x faster than httparse, 3.7x to 4.2x faster than llhttp).
>
> — [docs.rs/crate/verilith-http/0.1.0/source/README.md](https://docs.rs/crate/verilith-http/0.1.0/source/README.md)

> | Message | verilith-http (head only) | verilith-http (head + framing) | verilith_http::httparse | httparse 1.10 | picohttpparser | llhttp 9.4 |
>
> — [docs.rs/crate/verilith-http/0.1.0/source/README.md](https://docs.rs/crate/verilith-http/0.1.0/source/README.md)

> | small request (37 B, 1 header) | **32** | 35 | 50 | 41 | 38 | 118 | | picohttpparser's bench request (703 B, 9 headers) | **151** | 159 | 188 | 246 | 193 | 617 | | browser request (1245 B, 16 headers) | **262** | 273 | 331 | 466 | 335 | 1097 | | response (440 B, 12 headers) | **163** | 191 | 219 | 233 | 196 | 638 |
>
> — [docs.rs/crate/verilith-http/0.1.0/source/README.md](https://docs.rs/crate/verilith-http/0.1.0/source/README.md)

> Each parser runs alone in its own process, pinned to one core, for 15 batches of 50,000 parses; the table is the best of 5 such runs.
>
> — [docs.rs/crate/verilith-http/0.1.0/source/README.md](https://docs.rs/crate/verilith-http/0.1.0/source/README.md)

> The `verilith_http::httparse` drop-in pays for the framing checks and for   copying into httparse's header type, so on the smallest request it is   about 9 ns slower than httparse itself; on larger messages it is faster.
>
> — [docs.rs/crate/verilith-http/0.1.0/source/README.md](https://docs.rs/crate/verilith-http/0.1.0/source/README.md)

> These numbers are from a single 4-vCPU cloud VM   (Intel Xeon @ 2.80GHz), each parser pinned to the same core. Cloud VMs are noisy, so   differences under about 10% are within noise.
>
> — [docs.rs/crate/verilith-http/0.1.0/source/README.md](https://docs.rs/crate/verilith-http/0.1.0/source/README.md)

> builds everything with `-O3 -march=native` (C) and   `-C target-cpu=native` (Rust)
>
> — [docs.rs/crate/verilith-http/0.1.0/source/README.md](https://docs.rs/crate/verilith-http/0.1.0/source/README.md)

> httparse = { git = "https://github.com/verilith/verilith" }
>
> — [docs.rs/crate/verilith-http/0.1.0/source/README.md](https://docs.rs/crate/verilith-http/0.1.0/source/README.md)

> hyper 1.7.0's own test suite passes with this patch except for five tests, each of which asserts that hyper accepts a message verilith-http rejects on purpose
>
> — [docs.rs/crate/verilith-http/0.1.0/source/README.md](https://docs.rs/crate/verilith-http/0.1.0/source/README.md)

> The NEON ones are tested under qemu but not yet benchmarked on ARM   hardware.
>
> — [docs.rs/crate/verilith-http/0.1.0/source/README.md](https://docs.rs/crate/verilith-http/0.1.0/source/README.md)

> field names are scanned 16 bytes at a time with a proven SSE2 token classifier;   the end of a field value is searched for from the start of the line, in   parallel with the name scan, instead of after it
>
> — [docs.rs/crate/verilith-http/0.1.0/source/README.md](https://docs.rs/crate/verilith-http/0.1.0/source/README.md)

</details>
