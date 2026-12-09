# mail-parser (RFC 5322 and MIME e-mail parser)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [HTTP, DNS and wire-protocol parsing](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `Apache-2.0 OR MIT` · 🟢 active

> Stalwart's zero-copy MIME parser: about 3x mailparse's throughput in its September 2026 benchmark, and 9x to 31x the C libraries GMime, VMime, libEtPan! and Dovecot.

| | |
|---|---|
| **Beats** | mailparse 0.17.0, the most downloaded Rust e-mail parser; also the C/C++ parsers GMime 3.2.15, VMime (master 5b01911), libEtPan! 1.10.1 and Dovecot 2.4.5's lib-mail |
| **Claimed result** | Apple M4, mail-parser 1.0 vs mailparse 0.17.0, geometric mean over the corpora: full decode 3.0x (1.3 to 4.6), headers 3.2x (2.6 to 5.5), structure 2.8x (2.1 to 5.3). Full-decode throughput 2,420 vs 942 MiB/s on Enron (3,000 messages), 1,597 vs 558 on the test suite (123 messages), 12,747 vs 2,781 on large attachments, 17,171 vs 13,732 on a 1 MB plain-text message (1.25x); headers 2,638 vs 873 MiB/s on Enron. Against the C/C++ libraries in the full workload: 31x GMime, 20x VMime, 15x libEtPan! and 9.3x Dovecot |
| **Workload** | Parsing one message per call over the Stalwart test suite, 3,000 Enron messages and synthetic corpora (large attachments, newsletters, long header blocks, forwarded messages, a 1 MB plain-text body), CRLF and LF. 'full' reads every leaf body decoded to UTF-8; 'headers' reads Subject, first From address, Date and Message-ID; 'structure' reads every part's content type. Nested messages are parsed in all three. |
| **Metric** | throughput (corpus bytes divided by time, MiB/s), median over three runs of criterion's median |
| **Hardware** | Apple M4 Mac mini (4 performance and 6 efficiency cores, 16 GB) |
| **OS** | macOS 26.6.2 |
| **Toolchain** | rustc 1.98.1; C/C++ libraries built static at -O3 with Apple clang 21.0.0 |
| **Measured** | 2026-09-28 |
| **Last commit** | 2026-12-03 |
| **Platforms** | Any Rust target (MSRV 1.98, edition 2024); SIMD kernels for NEON on aarch64 and AVX2/SSE2 on x86-64, memchr elsewhere |
| **Install** | cargo add mail-parser |
| **Links** | [repository](https://github.com/stalwartlabs/mail-parser) · [documentation](https://docs.rs/mail-parser) · [benchmark](https://github.com/stalwartlabs/mail-parser/blob/e296401e8a91aabf96e8689e3ff9e5eec44d376a/benches/compare/results/summary.md) |

## Verdict

The September 2026 run of mail-parser 1.0, with a public harness that checks every library does the same work, has it ahead of mailparse in every workload and corpus: about 3x on the geometric mean, 2.6x on Enron for a full decode, narrowing to 1.25x on a single 1 MB plain-text body. The C and C++ parsers trail by 4x to 30x and more.

**Why tier A:** First-party, but the comparison crate, corpora checksums, build flags for every C library, machine, OS and rustc version are published, with an equivalence report and the spread of the three runs.

## Use it when

- Parsing large volumes of mail (archives, mail servers, spam filtering, indexing) where only part of each message is read
- You need full charset coverage, including legacy encodings, with RFC 5322 and MIME conformance
- Replacing mailparse or a C MIME library on a hot path

## Skip it when

- Messages are few and parsing is not a measurable cost
- You need an MSRV below 1.98: the 1.0 rewrite requires a recent toolchain

## How it is fast

Boundaries and header fields are found with SIMD kernels, base64 and quoted-printable go through SIMD codecs, UTF-8 is validated with simdutf8, and header names and charsets are looked up by perfect hashing. Strings borrow from the raw message, and nothing is transfer-decoded or charset-converted until a body is read, which is why the headers and structure workloads reach tens of GB/s on messages with large attachments.

## What it costs

- The 1.0 API is a rewrite of 0.11 (MessageParser, header forms), so upgrading needs code changes
- Uses SIMD kernels and unsafe code, fuzzed and run under Miri by the authors
- Parsing only; building messages needs the separate mail-builder crate

## Problems with the evidence

- First-party benchmark by the crate's authors, verified only on macOS on Apple silicon; the Linux build paths are untested and no x86-64 numbers are published
- The gap to mailparse is smallest where the body dominates: 1.25x for a full decode of one 1 MB plain-text message
- The dashes corpus cells for mailparse and Dovecot are not comparable (both split that message at lines that only start with the boundary and decode far less); the README's summary leaves that corpus out
- The headers and structure workloads reward lazy decoding: mail-parser never touches bodies it isn't asked for, while some libraries decode during the parse

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-08</summary>

> mail-parser is compared with the most used email parsers in Rust ([mailparse](https://crates.io/crates/mailparse) 0.17.0)
>
> — [github.com/stalwartlabs/mail-parser/blob/e296401e8a91aabf96e8689e3f…](https://github.com/stalwartlabs/mail-parser/blob/e296401e8a91aabf96e8689e3ff9e5eec44d376a/README.md)

> Measured on an Apple M4 (Mac mini, macOS 26.6, rustc 1.98.1, Apple clang 21 with `-O3`), median of three runs.
>
> — [github.com/stalwartlabs/mail-parser/blob/e296401e8a91aabf96e8689e3f…](https://github.com/stalwartlabs/mail-parser/blob/e296401e8a91aabf96e8689e3ff9e5eec44d376a/README.md)

> | `full` | 3.0x (1.3 to 4.6) | 31x (13 to 177) | 20x (7.8 to 80) | 15x (5.7 to 69) | 9.3x (4.4 to 24) | | `headers` | 3.2x (2.6 to 5.5) | 14x (8.1 to 20) | 33x (13 to 131) | 19x (7.5 to 59) | 5.2x (2.5 to 16) | | `structure` | 2.8x (2.1 to 5.3) | 14x (8.2 to 21) | 31x (11 to 117) | 17x (6.5 to 60) | 3.9x (2.0 to 16) |
>
> — [github.com/stalwartlabs/mail-parser/blob/e296401e8a91aabf96e8689e3f…](https://github.com/stalwartlabs/mail-parser/blob/e296401e8a91aabf96e8689e3ff9e5eec44d376a/README.md)

> | Test suite (123 messages) | **1,597** | 558 | 75 | 20 | 93 | 153 | | Enron (3,000 messages) | **2,420** | 942 | 65 | 70 | 96 | 366 | | Large attachments | **12,747** | 2,781 | 960 | 380 | 185 | 522 |
>
> — [github.com/stalwartlabs/mail-parser/blob/e296401e8a91aabf96e8689e3f…](https://github.com/stalwartlabs/mail-parser/blob/e296401e8a91aabf96e8689e3ff9e5eec44d376a/README.md)

> | 1 MB plain text | **17,171** | 13,732 | 97 | 2,212 | 2,796 | 856 |
>
> — [github.com/stalwartlabs/mail-parser/blob/e296401e8a91aabf96e8689e3f…](https://github.com/stalwartlabs/mail-parser/blob/e296401e8a91aabf96e8689e3ff9e5eec44d376a/README.md)

> | Enron (3,000 messages) | **2,638** | 873 | 132 | 137 | 266 | 480 |
>
> — [github.com/stalwartlabs/mail-parser/blob/e296401e8a91aabf96e8689e3f…](https://github.com/stalwartlabs/mail-parser/blob/e296401e8a91aabf96e8689e3ff9e5eec44d376a/README.md)

> **Lazy decoding**: Nothing is transfer-decoded or converted from its character set during the parse; a message whose attachments are never read never pays for decoding them.
>
> — [github.com/stalwartlabs/mail-parser/blob/e296401e8a91aabf96e8689e3f…](https://github.com/stalwartlabs/mail-parser/blob/e296401e8a91aabf96e8689e3ff9e5eec44d376a/README.md)

> Measured on 2026-09-28 on a Mac mini with an Apple M4 (4 performance and 6 efficiency cores, 16 GB), macOS 26.6.2, rustc 1.98.1, Apple clang 21.0.0
>
> — [github.com/stalwartlabs/mail-parser/blob/e296401e8a91aabf96e8689e3f…](https://github.com/stalwartlabs/mail-parser/blob/e296401e8a91aabf96e8689e3ff9e5eec44d376a/benches/compare/results/summary.md)

> | full | plain-large-crlf | 17171 | 13732 | 97 | 2212 | 2796 | 856 | 1.25x | 176.61x | 7.76x | 6.14x | 20.05x |
>
> — [github.com/stalwartlabs/mail-parser/blob/e296401e8a91aabf96e8689e3f…](https://github.com/stalwartlabs/mail-parser/blob/e296401e8a91aabf96e8689e3ff9e5eec44d376a/benches/compare/results/summary.md)

> The `dashes-crlf` cells of mailparse and Dovecot are not comparable
>
> — [github.com/stalwartlabs/mail-parser/blob/e296401e8a91aabf96e8689e3f…](https://github.com/stalwartlabs/mail-parser/blob/e296401e8a91aabf96e8689e3ff9e5eec44d376a/benches/compare/results/summary.md)

> Only macOS (Apple silicon, Homebrew) has been verified. The Linux paths are there to make a port cheap, not tested.
>
> — [github.com/stalwartlabs/mail-parser/blob/e296401e8a91aabf96e8689e3f…](https://github.com/stalwartlabs/mail-parser/blob/e296401e8a91aabf96e8689e3ff9e5eec44d376a/benches/compare/README.md)

> mailparse is the most used Rust email parser by a wide margin.
>
> — [github.com/stalwartlabs/mail-parser/blob/e296401e8a91aabf96e8689e3f…](https://github.com/stalwartlabs/mail-parser/blob/e296401e8a91aabf96e8689e3ff9e5eec44d376a/benches/compare/README.md)

> rust-version = "1.98"
>
> — [github.com/stalwartlabs/mail-parser/blob/e296401e8a91aabf96e8689e3f…](https://github.com/stalwartlabs/mail-parser/blob/e296401e8a91aabf96e8689e3ff9e5eec44d376a/Cargo.toml)

</details>
