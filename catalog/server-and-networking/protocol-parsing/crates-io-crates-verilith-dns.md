# verilith-dns (Verus-verified DNS message parser and serializer)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [HTTP, DNS and wire-protocol parsing](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (verified with Verus)` · `MIT OR Apache-2.0` · ⚪ unknown

> A formally verified DNS message parser and serializer whose own benchmark reads messages 2.9x to 4.9x and writes them 4.6x to 5x faster than hickory-proto.

| | |
|---|---|
| **Beats** | hickory-proto 0.26 (Message::from_vec and Message::to_vec) |
| **Claimed result** | ns per message (small 45 B, typical 278 B, large 948 B). Reading with typed RDATA: verilith-dns 86, 428, 1399 against hickory-proto 247, 1923, 6894 and simple-dns 230, 1756, 6964 (2.87x, 4.49x, 4.93x faster than hickory-proto) (derived from page data). Writing with compression: 66, 647, 1983 against hickory-proto 306, 3087, 9907 (4.64x, 4.77x, 5.00x) (derived from page data). Reading with names decoded: 66, 303, 971 against domain 0.12's 77, 632, 2337. |
| **Workload** | Parse a DNS response and read every question and record, decoding typed RDATA, or serialize the parsed message back to wire form with name compression. Three messages: 45 bytes with 2 entries, 278 bytes with 14, 948 bytes with 57. Each row ran in three separate processes, each taking the best of 30 sustained runs of 20k iterations after a warm-up; the table gives the best of the three. |
| **Metric** | time per message (ns) |
| **Toolchain** | Rust with lto = "fat"; rustc version not stated (the crate's MSRV is 1.89). c-ares 4c60465 at -O3, glibc 2.39 libresolv |
| **Measured** | 2026-11 |
| **Platforms** | Any target; no_std with alloc; also a C library and a patch that makes c-ares use it |
| **Install** | cargo add verilith-dns |
| **Links** | [documentation](https://docs.rs/verilith-dns) · [benchmark](https://docs.rs/crate/verilith-dns/0.1.0/source/README.md) |

## Verdict

The README's table has verilith-dns reading messages with typed RDATA 2.9x to 4.9x faster than hickory-proto and writing them with name compression 4.6x to 5.0x faster, on three messages of 45 to 948 bytes. The table states no machine and the harness is not public, and hickory-proto builds owned records where verilith-dns hands out views into one reused buffer, so the gap mixes parser speed with a different memory model.

**Why tier C:** First-party. The README states the build settings (Rust with fat LTO, c-ares at -O3) and the method, but not the CPU, OS or rustc version, and the bench/ harness is in neither the published crate nor a public repository.

## Use it when

- DNS message parsing is hot (a resolver, a DNS proxy, passive DNS capture) and you can work with borrowed views instead of owned records
- You want parsing proven free of panics, out-of-bounds reads and compression-pointer loops, with linear work on any input

## Skip it when

- You need a resolver or server: verilith-dns only parses and builds messages, where hickory provides the whole stack
- You need owned, editable record types that plug into hickory-resolver or hickory-server

## How it is fast

It parses into a Message the caller reuses: names are stored decompressed in one arena and records are offsets into it, so reading a question or record allocates and copies nothing, and typed RDATA is decoded on demand. hickory-proto's Message::from_vec builds owned Record and Name values for every entry.

## What it costs

- Views into the message are valid only until the Message is parsed into again or freed
- Stricter than some parsers in places (pointers to pointers, names over 255 octets), as listed in its DEPARTURES.md
- Depends on vstd, the Verus standard library

## Problems with the evidence

- First-party; the README says the numbers come from one machine and have not been reproduced independently, and does not name the machine
- The bench/ harness is not in the published crate and github.com/verilith/verilith is not publicly reachable, so the exact work per row cannot be checked
- Different memory models: verilith-dns reuses one message buffer and returns views, while hickory-proto allocates owned records, so much of the gap is allocation rather than parsing
- Released on 2026-11-27 as 0.1.0, with 5 downloads when checked
- The domain crate is measured at 0.12; it is at 0.13 now

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-08</summary>

> It is also fast: parsing is allocation-free per label and per record, and in the benchmarks below it is the fastest at every message size, for reading and for writing, against c-ares, glibc's libresolv, hickory-proto, `domain`, simple-dns and dns-parser
>
> — [docs.rs/crate/verilith-dns/0.1.0/source/README.md](https://docs.rs/crate/verilith-dns/0.1.0/source/README.md)

> | What is measured | small (45 B, 2 entries) | typical (278 B, 14) | large (948 B, 57) |
>
> — [docs.rs/crate/verilith-dns/0.1.0/source/README.md](https://docs.rs/crate/verilith-dns/0.1.0/source/README.md)

> | verilith-dns `parse` + `data()` on every record | **86** | **428** | **1399** | | simple-dns 0.12 `Packet::parse` | 230 | 1756 | 6964 | | hickory-proto 0.26 `Message::from_vec` | 247 | 1923 | 6894 |
>
> — [docs.rs/crate/verilith-dns/0.1.0/source/README.md](https://docs.rs/crate/verilith-dns/0.1.0/source/README.md)

> | verilith-dns `to_bytes_compressed` | **66** | **647** | **1983** | | simple-dns 0.12 `build_bytes_vec_compressed` | 85 | 1278 | 3073 | | hickory-proto 0.26 `Message::to_vec` | 306 | 3087 | 9907 |
>
> — [docs.rs/crate/verilith-dns/0.1.0/source/README.md](https://docs.rs/crate/verilith-dns/0.1.0/source/README.md)

> | verilith-dns `parse` (every name decoded, including names in RDATA; other RDATA kept as bytes) | **66** | **303** | **971** |
>
> — [docs.rs/crate/verilith-dns/0.1.0/source/README.md](https://docs.rs/crate/verilith-dns/0.1.0/source/README.md)

> | `domain` 0.12: walk every record, copy each owner name | 77 | 632 | 2337 |
>
> — [docs.rs/crate/verilith-dns/0.1.0/source/README.md](https://docs.rs/crate/verilith-dns/0.1.0/source/README.md)

> Each row ran on its own in three separate processes (`dnsbench ROW`), each taking the best of 30 sustained runs of 20k iterations after a warm-up; the table gives the best of the three. Every library is built with optimizations: Rust with `lto = "fat"`, c-ares 4c60465 with CMake's Release flags (`-O3`), glibc 2.39's libresolv as shipped.
>
> — [docs.rs/crate/verilith-dns/0.1.0/source/README.md](https://docs.rs/crate/verilith-dns/0.1.0/source/README.md)

> The numbers come from one machine and have not been reproduced independently.
>
> — [docs.rs/crate/verilith-dns/0.1.0/source/README.md](https://docs.rs/crate/verilith-dns/0.1.0/source/README.md)

> Reading a question or a record allocates nothing and copies nothing: names and RDATA are pointers into the message, valid until it is parsed into again or freed.
>
> — [docs.rs/crate/verilith-dns/0.1.0/source/README.md](https://docs.rs/crate/verilith-dns/0.1.0/source/README.md)

</details>
