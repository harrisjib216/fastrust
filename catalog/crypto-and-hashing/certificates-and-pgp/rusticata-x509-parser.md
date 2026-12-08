# x509-parser

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Certificates, ASN.1 and OpenPGP](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> nom-based pure-Rust X.509 parser that decodes certificates about 7.7x faster than OpenSSL's d2i_X509 in an independent benchmark, though lazier Rust parsers are faster still.

| | |
|---|---|
| **Beats** | OpenSSL's d2i_X509 called through the openssl crate (0.10) against the system OpenSSL 3 of a Fedora 42 host (exact OpenSSL version not stated), in a third-party benchmark that also measures NSS, x509-cert, cryptography-x509 and synta |
| **Claimed result** | i7-12800H, average over five PKITS certificates (914-968 bytes), parse only: x509-parser 2006 ns vs 15.4 µs for rust-openssl and 16.1 µs for ossl (cryptography-x509 1445 ns, x509-cert 3156 ns, NSS 7901 ns, synta 482 ns). Parse plus all fields: 1989 ns vs 15.1 µs. Parse and format issuer, subject, signature OID and validity as strings: ~3.95 µs vs ~18.20 µs for rust-openssl. Ratios: 7.7x OpenSSL parse-only, 7.6x parse plus fields, 4.6x formatting (derived from page data) |
| **Workload** | Criterion benchmarks over DER already in memory (no file I/O or PEM decoding): X509Certificate::from_der on five PyCA PKITS end-entity certificates, the same plus reading every named field, and parsing plus formatting five fields as strings. |
| **Metric** | latency |
| **Hardware** | Lenovo ThinkPad P1 Gen 5, 12th Gen Intel Core i7-12800H, 64 GB RAM |
| **OS** | Fedora 42 (Linux 6.15.8-200.fc42.x86_64) |
| **Toolchain** | cargo bench --release with criterion 0.8 (100 samples); x509-parser 0.18.1, openssl crate 0.10.75 against the system OpenSSL; rustc version not stated |
| **Measured** | 2026-03-08 |
| **Last commit** | 2026-08-06 |
| **Platforms** | Pure Rust, any target |
| **Install** | cargo add x509-parser |
| **Links** | [repository](https://github.com/rusticata/x509-parser) · [documentation](https://docs.rs/x509-parser) · [benchmark](https://docs.rs/crate/synta/0.5.2/source/docs/perf/src/library-comparison/parse-only.md) |

## Verdict

The README's claim that it is fast holds against OpenSSL in an independent run: synta's criterion comparison on an i7-12800H has x509-parser 0.18.1 parsing the five PKITS test certificates in 2006 ns on average against 15.4 µs for OpenSSL through rust-openssl (7.7x), and parsing plus formatting five fields as strings in ~3.95 µs against ~18.20 µs (4.6x). It is not the fastest Rust option: cryptography-x509 (1445 ns) and synta (482 ns) parse faster, because they defer decoding that x509-parser does eagerly.

**Why tier B:** Independent of x509-parser's authors: run by the author of synta, a competing parser, with public criterion benchmarks, the crate versions pinned in the benchmark's Cargo.toml, and the CPU, kernel and run date stated; no rustc or OpenSSL version. x509-parser itself publishes no numbers.

## Use it when

- You read certificate fields in pure Rust and currently go through OpenSSL just to parse
- You want a widely used, fuzzed parser with typed extensions and no C dependency

## Skip it when

- Raw parse throughput is the goal: cryptography-x509 (1445 ns) and synta (482 ns) parsed the same certificates faster
- You need path validation or signature checking: use rustls-webpki or another verifier on top

## How it is fast

It is a zero-copy nom parser: strings, OIDs and byte fields borrow from the input DER instead of being copied, and parsing builds a plain Rust struct with no library context, locks or provider lookups. It decodes every Name and extension eagerly, so field access afterwards is a struct read; that is why it trails the deferred parsers on parse-only time but stays close to them once fields are read.

## What it costs

- Eager decoding means paying for every Name and extension even when you need one field
- The 0.19 release changes the parsing API (DerParser::parse_der)

## Problems with the evidence

- The only published comparison comes from the author of synta, a competing parser
- The OpenSSL version is not stated; it is the system library of a Fedora 42 host, and OpenSSL 3 parsing is known to be slower than 1.1.1's
- Five similar PKITS test certificates on one laptop; x509-parser's time grew with certificate size in the same run's scalability table
- Measured with x509-parser 0.18.1; the main branch is 0.19 beta with a reworked parsing API

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-08</summary>

> It is written in pure Rust, fast, and makes extensive use of zero-copy.
>
> — [github.com/rusticata/x509-parser/blob/68c5c55e62986e4d82303352db3ac…](https://github.com/rusticata/x509-parser/blob/68c5c55e62986e4d82303352db3acd918dce8e6d/README.md)

> - **Hardware:** Lenovo ThinkPad P1 Gen 5, 12th Gen Intel(R) Core(TM) i7-12800H, 64 GB RAM
>
> — [docs.rs/crate/synta/0.5.2/source/docs/perf/src/README.md](https://docs.rs/crate/synta/0.5.2/source/docs/perf/src/README.md)

> - **Platform:** Linux 6.15.8-200.fc42.x86_64
>
> — [docs.rs/crate/synta/0.5.2/source/docs/perf/src/README.md](https://docs.rs/crate/synta/0.5.2/source/docs/perf/src/README.md)

> - **Run date:** 2026-03-08 (library comparison, CA stores, primitives); 2026-04-07 (pipeline benchmarks)
>
> — [docs.rs/crate/synta/0.5.2/source/docs/perf/src/README.md](https://docs.rs/crate/synta/0.5.2/source/docs/perf/src/README.md)

> 914–968 bytes each:
>
> — [docs.rs/crate/synta/0.5.2/source/docs/perf/src/library-comparison/p…](https://docs.rs/crate/synta/0.5.2/source/docs/perf/src/library-comparison/parse-only.md)

> | **x509-parser**       | nom-based; fully eager typed parse — every DN, extension, and value decoded during parse |
>
> — [docs.rs/crate/synta/0.5.2/source/docs/perf/src/library-comparison/p…](https://docs.rs/crate/synta/0.5.2/source/docs/perf/src/library-comparison/parse-only.md)

> | **Average**              | **482 ns**  | **1445 ns**       | **2006 ns** | **3156 ns** | **7901 ns**|
>
> — [docs.rs/crate/synta/0.5.2/source/docs/perf/src/library-comparison/p…](https://docs.rs/crate/synta/0.5.2/source/docs/perf/src/library-comparison/parse-only.md)

> rust-openssl and ossl averaged **15.4 µs** and **16.1 µs** respectively across the five
>
> — [docs.rs/crate/synta/0.5.2/source/docs/perf/src/library-comparison/p…](https://docs.rs/crate/synta/0.5.2/source/docs/perf/src/library-comparison/parse-only.md)

> | x509-parser | ~3.95 µs | ~2.5× slower |
>
> — [docs.rs/crate/synta/0.5.2/source/docs/perf/src/library-comparison/p…](https://docs.rs/crate/synta/0.5.2/source/docs/perf/src/library-comparison/parse-only.md)

> | rust-openssl | ~18.20 µs | ~11.7× slower |
>
> — [docs.rs/crate/synta/0.5.2/source/docs/perf/src/library-comparison/p…](https://docs.rs/crate/synta/0.5.2/source/docs/perf/src/library-comparison/parse-only.md)

> | **Average**              | **1323 ns**  | **1432 ns**       | **1989 ns**  | **3147 ns**  | **7985 ns**  |
>
> — [docs.rs/crate/synta/0.5.2/source/docs/perf/src/library-comparison/p…](https://docs.rs/crate/synta/0.5.2/source/docs/perf/src/library-comparison/parse-fields.md)

> rust-openssl and ossl averaged **15.1 µs** and **15.8 µs** respectively.
>
> — [docs.rs/crate/synta/0.5.2/source/docs/perf/src/library-comparison/p…](https://docs.rs/crate/synta/0.5.2/source/docs/perf/src/library-comparison/parse-fields.md)

> x509-parser scales with size (+47%) — nom parsers read content proportionally.
>
> — [docs.rs/crate/synta/0.5.2/source/docs/perf/src/competing-libraries.md](https://docs.rs/crate/synta/0.5.2/source/docs/perf/src/competing-libraries.md)

> x509-parser       = { version = "0.18.1",
>
> — [forge.fedoraproject.org/freeipa/synta/raw/commit/0a1d4bcc380bb0ed4b…](https://forge.fedoraproject.org/freeipa/synta/raw/commit/0a1d4bcc380bb0ed4b075b58796ecf61664c3967/synta-bench/Cargo.toml)

> let (_rem, _cert) = X509Certificate::from_der(data)?;
>
> — [forge.fedoraproject.org/freeipa/synta/raw/commit/0a1d4bcc380bb0ed4b…](https://forge.fedoraproject.org/freeipa/synta/raw/commit/0a1d4bcc380bb0ed4b075b58796ecf61664c3967/synta-bench/benches/comparison.rs)

</details>
