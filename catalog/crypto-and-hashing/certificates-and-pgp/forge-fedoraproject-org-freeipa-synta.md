# synta (X.509 and ASN.1 parser from the FreeIPA project)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Certificates, ASN.1 and OpenPGP](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (with a C FFI and Python bindings)` · `MIT OR Apache-2.0` · 🟢 active

> Lazy X.509/ASN.1 parser that decodes certificates about 32x faster than OpenSSL's d2i_X509 and 4x faster than x509-parser, in its author's benchmarks.

| | |
|---|---|
| **Beats** | OpenSSL's d2i_X509 called through the openssl crate (0.10) against the system OpenSSL 3 of a Fedora 42 host (exact OpenSSL version not stated), plus the ossl FFI binding to the same library; NSS and the pure-Rust x509-parser, x509-cert and cryptography-x509 in the same tables |
| **Claimed result** | i7-12800H, average over five PKITS certificates (914-968 bytes), parse only: synta 482 ns, cryptography-x509 1445 ns, x509-parser 2006 ns, x509-cert 3156 ns, NSS 7901 ns; rust-openssl 15.4 µs and ossl 16.1 µs. Parse plus all fields: synta 1323 ns vs rust-openssl 15.1 µs. Parse and format issuer, subject, signature OID and validity as strings: synta ~1.55 µs, x509-parser ~3.95 µs, rust-openssl ~18.20 µs (~11.7× slower). Whole CA stores: CCADB (10,036 certs) 5.06 ms vs 203 ms for rust-openssl; Mozilla (181 certs) 90.9 µs vs 3.552 ms. Ratios: 32x OpenSSL parse-only, 11.4x parse plus fields, 40x on CCADB and 39x on the Mozilla store (derived from page data) |
| **Workload** | Criterion benchmarks over DER already in memory (no file I/O, PEM decoding or signature verification): parse-only and parse-plus-every-named-field on five PyCA PKITS end-entity certificates, field-to-string formatting on the same certificates, and iterating over and parsing every certificate in the Mozilla root store (181 certs) and the CCADB all-certificates export (10,036 roots and intermediates). |
| **Metric** | latency |
| **Hardware** | Lenovo ThinkPad P1 Gen 5, 12th Gen Intel Core i7-12800H, 64 GB RAM |
| **OS** | Fedora 42 (Linux 6.15.8-200.fc42.x86_64) |
| **Toolchain** | cargo bench --release with criterion 0.8 (100 samples, 3 s warm-up, 5 s measurement; 20 samples for whole-store runs); rustc version not stated; openssl crate 0.10.75 against the system OpenSSL |
| **Measured** | 2026-03-08 |
| **Last commit** | 2026-12-06 |
| **Platforms** | Pure Rust parser, any target; the OpenSSL and NSS signature backends are optional features |
| **Install** | cargo add synta |
| **Links** | [repository](https://forge.fedoraproject.org/freeipa/synta) · [documentation](https://docs.rs/synta) · [benchmark](https://docs.rs/crate/synta/0.5.2/source/docs/perf/src/library-comparison/parse-only.md) |

## Verdict

In the project's March 2026 criterion run on an i7-12800H, synta parses the five PKITS test certificates in 482 ns on average against 15.4 µs for OpenSSL through rust-openssl (about 32x), and a whole CA store about 40x faster (CCADB's 10,036 certificates in 5.06 ms against 203 ms). The lead narrows where synta has to do the deferred work: parsing plus formatting five fields as strings takes ~1.55 µs against ~18.20 µs (11.7x), and it is still ahead of every pure-Rust parser measured.

**Why tier A:** First-party, but the criterion benchmarks (synta-bench) and reproduction commands are public, the laptop, CPU, kernel, sample counts and run dates are stated, and the competitor crate versions are pinned in the benchmark's Cargo.toml; the rustc version and the OpenSSL version are not stated.

## Use it when

- Bulk parsing of certificates where most fields are never read: CT log scanning, CA store loading, chain pre-filtering
- You parse with OpenSSL today only to read a few fields and want a pure-Rust replacement
- Post-quantum (ML-DSA) certificates, where its parse time stays flat at about 0.42 µs while other parsers grow with the 4-7 KB size

## Skip it when

- You read every field of every certificate: with parse plus all fields synta leads cryptography-x509 by only about 8% (1323 vs 1432 ns)
- You need path validation: this comparison covers parsing only, not chain building, policy or signature checks
- You want a long-established crate: synta was first published in March 2026 and is still below 1.0

## How it is fast

Parsing does as little as RFC 5280 allows: the issuer, subject and extensions are kept as borrowed byte spans (RawDer) and only their tag and length are read, so the Distinguished Name walk that dominates other parsers is skipped until a field is asked for. Integers and OIDs live in SmallVecs on the stack, BIT and OCTET STRINGs borrow from the input, and the ML-DSA signature is a borrowed slice, so parse time does not grow with certificate size. OpenSSL by contrast builds its full X509 object on every d2i_X509.

## What it costs

- Lazy fields move cost to first access: formatting both DNs costs about 800 ns
- Young crate (0.5 in December 2026) with a smaller user base than x509-parser or OpenSSL
- Hosted on Fedora's Forgejo rather than GitHub

## Problems with the evidence

- First-party benchmarks by synta's author, run on one laptop with no explicit CPU pinning
- The libraries do different amounts of work at parse time: synta defers Names, cryptography-x509 defers everything, x509-parser and x509-cert decode eagerly, OpenSSL builds its whole X509 object and NSS formats Names into C strings
- The OpenSSL version is not stated; it is the system library of a Fedora 42 host, and OpenSSL 3 parsing is known to be slower than 1.1.1's
- The library comparison uses five similar PKITS test certificates; the CA store runs add realistic variety
- The competing crates are those pinned at the time (x509-parser 0.18.1, x509-cert 0.2, cryptography-x509 from pyca's git main)

## Evidence

<details>
<summary>21 quotes from the sources, checked 2026-12-08</summary>

> - **Hardware:** Lenovo ThinkPad P1 Gen 5, 12th Gen Intel(R) Core(TM) i7-12800H, 64 GB RAM
>
> — [docs.rs/crate/synta/0.5.2/source/docs/perf/src/README.md](https://docs.rs/crate/synta/0.5.2/source/docs/perf/src/README.md)

> - **Platform:** Linux 6.15.8-200.fc42.x86_64
>
> — [docs.rs/crate/synta/0.5.2/source/docs/perf/src/README.md](https://docs.rs/crate/synta/0.5.2/source/docs/perf/src/README.md)

> - **Run date:** 2026-03-08 (library comparison, CA stores, primitives); 2026-04-07 (pipeline benchmarks)
>
> — [docs.rs/crate/synta/0.5.2/source/docs/perf/src/README.md](https://docs.rs/crate/synta/0.5.2/source/docs/perf/src/README.md)

> - **Build:** `--release` with full optimizations
>
> — [docs.rs/crate/synta/0.5.2/source/docs/perf/src/README.md](https://docs.rs/crate/synta/0.5.2/source/docs/perf/src/README.md)

> | Library comparison (parse-only)    | DER decoding + ASN.1 struct population                     | File I/O, PEM decode, signature verification  |
>
> — [docs.rs/crate/synta/0.5.2/source/docs/perf/src/README.md](https://docs.rs/crate/synta/0.5.2/source/docs/perf/src/README.md)

> 914–968 bytes each:
>
> — [docs.rs/crate/synta/0.5.2/source/docs/perf/src/library-comparison/p…](https://docs.rs/crate/synta/0.5.2/source/docs/perf/src/library-comparison/parse-only.md)

> | **Average**              | **482 ns**  | **1445 ns**       | **2006 ns** | **3156 ns** | **7901 ns**|
>
> — [docs.rs/crate/synta/0.5.2/source/docs/perf/src/library-comparison/p…](https://docs.rs/crate/synta/0.5.2/source/docs/perf/src/library-comparison/parse-only.md)

> rust-openssl and ossl averaged **15.4 µs** and **16.1 µs** respectively across the five
>
> — [docs.rs/crate/synta/0.5.2/source/docs/perf/src/library-comparison/p…](https://docs.rs/crate/synta/0.5.2/source/docs/perf/src/library-comparison/parse-only.md)

> | **synta** | **~1.55 µs** | baseline |
>
> — [docs.rs/crate/synta/0.5.2/source/docs/perf/src/library-comparison/p…](https://docs.rs/crate/synta/0.5.2/source/docs/perf/src/library-comparison/parse-only.md)

> | x509-parser | ~3.95 µs | ~2.5× slower |
>
> — [docs.rs/crate/synta/0.5.2/source/docs/perf/src/library-comparison/p…](https://docs.rs/crate/synta/0.5.2/source/docs/perf/src/library-comparison/parse-only.md)

> | rust-openssl | ~18.20 µs | ~11.7× slower |
>
> — [docs.rs/crate/synta/0.5.2/source/docs/perf/src/library-comparison/p…](https://docs.rs/crate/synta/0.5.2/source/docs/perf/src/library-comparison/parse-only.md)

> NSS goes further and formats them
>
> — [docs.rs/crate/synta/0.5.2/source/docs/perf/src/library-comparison/p…](https://docs.rs/crate/synta/0.5.2/source/docs/perf/src/library-comparison/parse-only.md)

> | **Average**              | **1323 ns**  | **1432 ns**       | **1989 ns**  | **3147 ns**  | **7985 ns**  |
>
> — [docs.rs/crate/synta/0.5.2/source/docs/perf/src/library-comparison/p…](https://docs.rs/crate/synta/0.5.2/source/docs/perf/src/library-comparison/parse-fields.md)

> rust-openssl and ossl averaged **15.1 µs** and **15.8 µs** respectively.
>
> — [docs.rs/crate/synta/0.5.2/source/docs/perf/src/library-comparison/p…](https://docs.rs/crate/synta/0.5.2/source/docs/perf/src/library-comparison/parse-fields.md)

> | `synta_parse_all`             | synta        | CCADB (10,036 certs)         | **5.06 ms**   | **1.98 M/sec**  |
>
> — [docs.rs/crate/synta/0.5.2/source/docs/perf/src/ca-stores.md](https://docs.rs/crate/synta/0.5.2/source/docs/perf/src/ca-stores.md)

> | `openssl_parse_all`           | rust-openssl | CCADB (10,036 certs)         | 203 ms        | 48.8 K/sec      |
>
> — [docs.rs/crate/synta/0.5.2/source/docs/perf/src/ca-stores.md](https://docs.rs/crate/synta/0.5.2/source/docs/perf/src/ca-stores.md)

> | `synta_parse_all`             | synta        | Mozilla (181 certs)          | **90.9 µs**   | **1.99 M/sec**  |
>
> — [docs.rs/crate/synta/0.5.2/source/docs/perf/src/ca-stores.md](https://docs.rs/crate/synta/0.5.2/source/docs/perf/src/ca-stores.md)

> | `openssl_parse_all`           | rust-openssl | Mozilla (181 certs)          | 3.552 ms      | 50.7 K/sec      |
>
> — [docs.rs/crate/synta/0.5.2/source/docs/perf/src/ca-stores.md](https://docs.rs/crate/synta/0.5.2/source/docs/perf/src/ca-stores.md)

> openssl           = { version = "0.10.75",
>
> — [forge.fedoraproject.org/freeipa/synta/raw/commit/0a1d4bcc380bb0ed4b…](https://forge.fedoraproject.org/freeipa/synta/raw/commit/0a1d4bcc380bb0ed4b075b58796ecf61664c3967/synta-bench/Cargo.toml)

> let _cert = openssl::x509::X509::from_der(data)?;
>
> — [forge.fedoraproject.org/freeipa/synta/raw/commit/0a1d4bcc380bb0ed4b…](https://forge.fedoraproject.org/freeipa/synta/raw/commit/0a1d4bcc380bb0ed4b075b58796ecf61664c3967/synta-bench/benches/comparison.rs)

> /// 1. The ossl crate is built with the "dynamic" feature, linking to system OpenSSL
>
> — [forge.fedoraproject.org/freeipa/synta/raw/commit/0a1d4bcc380bb0ed4b…](https://forge.fedoraproject.org/freeipa/synta/raw/commit/0a1d4bcc380bb0ed4b075b58796ecf61664c3967/synta-bench/benches/comparison.rs)

</details>
