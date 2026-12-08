# cryptography-x509 (pyca/cryptography's Rust X.509 layer)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Certificates, ASN.1 and OpenPGP](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust (the asn1 crate), exposed to Python through PyO3; cryptographic algorithms still come from OpenSSL, BoringSSL, AWS-LC or LibreSSL` · `Apache-2.0 OR BSD-3-Clause` · 🟢 active

> pyca/cryptography's Rust X.509 parser: about 10x faster than OpenSSL 3's, by the maintainers' account and in an independent Rust benchmark.

| | |
|---|---|
| **Beats** | OpenSSL 3's X.509 parsing, which pyca/cryptography used before 35.0.0 (version and setup of the maintainers' measurement not stated); in the independent run, OpenSSL's d2i_X509 through the openssl crate against the system OpenSSL 3 of a Fedora 42 host |
| **Claimed result** | Maintainers (January 2026): a 10x performance improvement relative to OpenSSL 3 for X.509 certificate parsing, and end-to-end X.509 path validation 60% faster after moving public key parsing to Rust. synta's run on an i7-12800H, average over five PKITS certificates: cryptography-x509 1445 ns vs 15.4 µs for rust-openssl and 16.1 µs for ossl, parse only; 1432 ns vs 15.1 µs with every named field read. Ratios: 10.7x and 10.5x OpenSSL (derived from page data) |
| **Workload** | Maintainers: X.509 certificate parsing in the Python library before and after the Rust rewrite (no workload published). synta's benchmark: asn1::parse_single::<Certificate> over five PyCA PKITS end-entity certificates already in memory, parse only and parse plus reading every named field. |
| **Metric** | latency |
| **Hardware** | Not stated for the maintainers' figure; Lenovo ThinkPad P1 Gen 5 with an Intel Core i7-12800H, 64 GB RAM (synta's run) |
| **OS** | Not stated for the maintainers' figure; Fedora 42 (Linux 6.15.8-200.fc42.x86_64) for synta's run |
| **Toolchain** | synta's run: cargo bench --release with criterion 0.8, cryptography-x509 from pyca's git main, openssl crate 0.10.75; rustc version not stated |
| **Measured** | 2026-03-08 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Wherever pyca/cryptography builds (wheels for Linux, macOS and Windows) |
| **Install** | pip install cryptography (Python); from Rust, cryptography-x509 is not on crates.io and is used as a git dependency on pyca/cryptography |
| **Links** | [repository](https://github.com/pyca/cryptography) · [documentation](https://cryptography.io/en/latest/x509/) · [benchmark](https://github.com/pyca/cryptography/blob/dffe71e2fa1b61e30932abce4e12fa12728160bc/docs/statements/state-of-openssl.rst) |

## Verdict

The maintainers say moving X.509 parsing from OpenSSL into their own Rust code gave a 10x improvement relative to OpenSSL 3, without publishing the measurement. synta's independent criterion run reproduces the size of the gap: the cryptography-x509 crate parses five PKITS certificates in 1445 ns on average against 15.4 µs for OpenSSL through rust-openssl (10.7x), and 1432 ns against 15.1 µs when every field is read. The maintainers themselves attribute much of the gain to OpenSSL 3's regressions rather than to their code.

**Why tier B:** The 10x claim is first-party and gives no hardware, versions or benchmark; the supporting numbers come from an independent public criterion benchmark (by the author of synta, a competing parser) with the CPU, kernel, run date and the pyca git dependency stated, but no rustc or OpenSSL version.

## Use it when

- Python code that loads or inspects many certificates: upgrading pyca/cryptography (35.0.0 or later) already gives you the Rust parser
- Python X.509 path validation, which also runs in Rust and got 60% faster when key parsing moved out of OpenSSL

## Skip it when

- You write Rust: the crate is not published on crates.io and its API serves the Python bindings; x509-parser, x509-cert or synta are the packaged options
- Raw parse-only speed in Rust is the goal: synta parsed the same certificates in 482 ns against 1445 ns

## How it is fast

The certificate is parsed with the asn1 crate into a structure that mostly records where each field sits in the DER, so parse and field access together cost about the same as parse alone. The maintainers say the speed comes from doing simple things: no copies, allocations, hash tables, indirect calls or locks while parsing DER, where OpenSSL 3 goes through its provider machinery.

## What it costs

- Building from source needs a Rust toolchain (MSRV 1.85 on main)
- Since 35.0.0 more forms of invalid ASN.1 raise an error when a certificate is loaded rather than when the bad field is accessed

## Problems with the evidence

- The 10x figure is the maintainers' statement with no published benchmark, hardware or OpenSSL version
- The maintainers say much of the gain is explained by OpenSSL 3 regressions; against OpenSSL 1.1.1 or BoringSSL the gap would be smaller
- The independent numbers measure the Rust crate directly, not the Python API, and come from the author of a competing parser
- The 60% path-validation figure compares pyca's own code before and after moving key parsing, not pyca against OpenSSL's verifier

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-08</summary>

> **Published: January 14, 2026**
>
> — [github.com/pyca/cryptography/blob/dffe71e2fa1b61e30932abce4e12fa127…](https://github.com/pyca/cryptography/blob/dffe71e2fa1b61e30932abce4e12fa12728160bc/docs/statements/state-of-openssl.rst)

> migrated X.509 certificate parsing from OpenSSL to our own Rust code, we got a 10x performance improvement relative to OpenSSL 3 (n.b., some of this improvement is attributable to advantages in our own code, but much is explainable by the OpenSSL 3 regressions)
>
> — [github.com/pyca/cryptography/blob/dffe71e2fa1b61e30932abce4e12fa127…](https://github.com/pyca/cryptography/blob/dffe71e2fa1b61e30932abce4e12fa12728160bc/docs/statements/state-of-openssl.rst)

> Later, moving public key parsing to our own Rust code made end-to-end X.509 path validation 60% faster
>
> — [github.com/pyca/cryptography/blob/dffe71e2fa1b61e30932abce4e12fa127…](https://github.com/pyca/cryptography/blob/dffe71e2fa1b61e30932abce4e12fa12728160bc/docs/statements/state-of-openssl.rst)

> we avoid copies, allocations, hash tables, indirect calls, and locks
>
> — [github.com/pyca/cryptography/blob/dffe71e2fa1b61e30932abce4e12fa127…](https://github.com/pyca/cryptography/blob/dffe71e2fa1b61e30932abce4e12fa12728160bc/docs/statements/state-of-openssl.rst)

> 35.0.0 - 2021-09-29
>
> — [github.com/pyca/cryptography/blob/dffe71e2fa1b61e30932abce4e12fa127…](https://github.com/pyca/cryptography/blob/dffe71e2fa1b61e30932abce4e12fa12728160bc/CHANGELOG.rst)

> * Parsers for :doc:`/x509/index` no longer use OpenSSL and have been   rewritten in Rust. This should be backwards compatible (modulo the items   listed above) and improve both security and performance.
>
> — [github.com/pyca/cryptography/blob/dffe71e2fa1b61e30932abce4e12fa127…](https://github.com/pyca/cryptography/blob/dffe71e2fa1b61e30932abce4e12fa12728160bc/CHANGELOG.rst)

> - **Hardware:** Lenovo ThinkPad P1 Gen 5, 12th Gen Intel(R) Core(TM) i7-12800H, 64 GB RAM
>
> — [docs.rs/crate/synta/0.5.2/source/docs/perf/src/README.md](https://docs.rs/crate/synta/0.5.2/source/docs/perf/src/README.md)

> - **Run date:** 2026-03-08 (library comparison, CA stores, primitives); 2026-04-07 (pipeline benchmarks)
>
> — [docs.rs/crate/synta/0.5.2/source/docs/perf/src/README.md](https://docs.rs/crate/synta/0.5.2/source/docs/perf/src/README.md)

> | **Average**              | **482 ns**  | **1445 ns**       | **2006 ns** | **3156 ns** | **7901 ns**|
>
> — [docs.rs/crate/synta/0.5.2/source/docs/perf/src/library-comparison/p…](https://docs.rs/crate/synta/0.5.2/source/docs/perf/src/library-comparison/parse-only.md)

> rust-openssl and ossl averaged **15.4 µs** and **16.1 µs** respectively across the five
>
> — [docs.rs/crate/synta/0.5.2/source/docs/perf/src/library-comparison/p…](https://docs.rs/crate/synta/0.5.2/source/docs/perf/src/library-comparison/parse-only.md)

> | **Average**              | **1323 ns**  | **1432 ns**       | **1989 ns**  | **3147 ns**  | **7985 ns**  |
>
> — [docs.rs/crate/synta/0.5.2/source/docs/perf/src/library-comparison/p…](https://docs.rs/crate/synta/0.5.2/source/docs/perf/src/library-comparison/parse-fields.md)

> rust-openssl and ossl averaged **15.1 µs** and **15.8 µs** respectively.
>
> — [docs.rs/crate/synta/0.5.2/source/docs/perf/src/library-comparison/p…](https://docs.rs/crate/synta/0.5.2/source/docs/perf/src/library-comparison/parse-fields.md)

> - **cryptography-x509**: parse-only records raw byte offsets for every field, so parse and
>
> — [docs.rs/crate/synta/0.5.2/source/docs/perf/src/library-comparison/p…](https://docs.rs/crate/synta/0.5.2/source/docs/perf/src/library-comparison/parse-fields.md)

> cryptography-x509 = { git = "https://github.com/pyca/cryptography/", optional = true }
>
> — [forge.fedoraproject.org/freeipa/synta/raw/commit/0a1d4bcc380bb0ed4b…](https://forge.fedoraproject.org/freeipa/synta/raw/commit/0a1d4bcc380bb0ed4b075b58796ecf61664c3967/synta-bench/Cargo.toml)

> let _cert = asn1::parse_single::<Certificate>(data)?;
>
> — [forge.fedoraproject.org/freeipa/synta/raw/commit/0a1d4bcc380bb0ed4b…](https://forge.fedoraproject.org/freeipa/synta/raw/commit/0a1d4bcc380bb0ed4b075b58796ecf61664c3967/synta-bench/benches/comparison.rs)

</details>
