# LXMF-rs / Fabric (Reticulum and LXMF in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [DNS, time and routing daemons](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Ships with Rust · `Rust` · `EPL-2.0 OR GPL-2.0-or-later` · 🟢 active

> Rust implementation of the Reticulum stack and LXMF messaging, interoperable with the Python reference; about 2-2.7x faster on matched LXMF message work after retracting a 2,700-35,000x headline.

| | |
|---|---|
| **Beats** | Python reference implementations: Reticulum (RNS) 1.5.2 and LXMF 0.9.6 with the PyCA cryptography backend |
| **Claimed result** | Matched work, Rust p50 vs Python p50: LXMF message decode + verify 33.00 us vs 89.44 us (2.71x); encode + sign 13.83 us vs 37.22 us (2.69x); large message decode 2.59x, encode 2.14x; resource-sized (16 KiB) encode + sign 65.72 us vs 85.59 us (1.30x); Reticulum identity decrypt 1.03x; packet pack 15 ns vs 2.07 us (141.84x). Superseded v0.10.1 headline: LXMF message decode 225 ns vs 7.99 ms (35459.28x), large message encode 2743.59x. |
| **Workload** | Protocol hot paths of the Reticulum mesh-networking stack and LXMF messaging on both implementations: message encode/sign and decode/verify at 12 B to 16 KiB payloads, packet pack/unpack, announce create/validate, identity sign/verify/encrypt/decrypt, resource segmentation and reassembly; fixtures built outside the timed regions. |
| **Metric** | p50 time per operation (median of five interleaved comparison runs), plus RSS |
| **Hardware** | Intel Core Ultra 7 165H |
| **OS** | Linux 7.0.0-38-generic (Ubuntu) |
| **Toolchain** | rustc 1.99.1 (58cf8f9c3 2026-10-13); Python 3.14.4 |
| **Measured** | 2026-11-02 |
| **Last commit** | 2026-11-30 |
| **Platforms** | Linux, macOS, Windows; OCI images; Android and FFI surfaces |
| **Install** | cargo add lxmf for the library; release binaries, OCI images or cargo build for the daemons and tools |
| **Links** | [repository](https://github.com/FreeTAKTeam/LXMF-rs) · [documentation](https://docs.rs/lxmf) · [benchmark](https://github.com/FreeTAKTeam/LXMF-rs/blob/f7d3935ec45b7b28b89a7734d76d4e9fd1723dad/docs/performance.md) |

## Verdict

Until November 2026 the README headline said Rust was 2,743x to 35,459x faster than Python on LXMF message encode and decode. The project replaced it after finding the two sides had not done the same work. Once both sides sign, verify and use native crypto, Rust leads LXMF message encode and decode by 1.30x to 2.71x and most Reticulum primitives by 1.03x to 2.7x. Ratios of 46x to 142x remain only on nanosecond-scale packet pack and unpack and the request window, and no end-to-end numbers are published.

**Why tier A:** First-party, but the dataset, Criterion and Python harnesses, and reproduce commands are in the repository, with commit SHAs for both implementations, rustc 1.99.1, Python 3.14.4, the CPU and the kernel stated, and medians from five interleaved runs.

## Use it when

- You run Reticulum or LXMF nodes on constrained hardware where Python's memory (about 51 MiB per process in these runs) and CPU matter
- You want a typed Rust SDK or FFI surface for a Reticulum/LXMF application that must interoperate with Python nodes

## Skip it when

- You expect order-of-magnitude end-to-end gains: the remeasured message paths are about 2-3x, and the project publishes no end-to-end comparison in the current dataset
- You need features or behaviour only the Python reference defines: Reticulum's specification is its Python implementation

## How it is fast

Compiled Rust with native Ed25519 and X25519 replaces interpreted Python for framing, packing and protocol state, so per-packet bookkeeping drops from microseconds to nanoseconds. Message encode and decode are dominated by signature work that the Python side also does in native code (PyCA cryptography), which caps the gain there at about 2-3x.

## What it costs

- A second implementation of a protocol whose authoritative definition is the Python code, so parity has to be tracked release by release

## Problems with the evidence

- First-party benchmark on one laptop CPU
- The pre-November 2026 README and release dashboards up to v0.14.0 overstate Rust's advantage; the project marks them superseded
- Several Rust rows with nanosecond timings show hundreds of MiB RSS, so resource figures need care
- The earlier same-topology end-to-end harness timed debug Rust builds and helper start-up and was withdrawn; no end-to-end result stands
- An independent reimplementation whose legitimacy has been contested: the README carries a statement defending independent and AI-assisted implementations of the protocol, and parity is shown through interop tests against pinned Python references

## Evidence

<details>
<summary>25 quotes from the sources, checked 2026-12-09</summary>

> | LXMF message decode + verify | protocol_core | 21 | 1 | 33.00 us | 89.44 us | 2.71x |
>
> — [github.com/FreeTAKTeam/LXMF-rs/blob/f7d3935ec45b7b28b89a7734d76d4e9…](https://github.com/FreeTAKTeam/LXMF-rs/blob/f7d3935ec45b7b28b89a7734d76d4e9fd1723dad/docs/performance.md)

> | LXMF message encode + sign | protocol_core | 12 | 1 | 13.83 us | 37.22 us | 2.69x |
>
> — [github.com/FreeTAKTeam/LXMF-rs/blob/f7d3935ec45b7b28b89a7734d76d4e9…](https://github.com/FreeTAKTeam/LXMF-rs/blob/f7d3935ec45b7b28b89a7734d76d4e9fd1723dad/docs/performance.md)

> | LXMF large message decode + verify | 36.59 us | 94.59 us | 2.59x |
>
> — [github.com/FreeTAKTeam/LXMF-rs/blob/f7d3935ec45b7b28b89a7734d76d4e9…](https://github.com/FreeTAKTeam/LXMF-rs/blob/f7d3935ec45b7b28b89a7734d76d4e9fd1723dad/README.md)

> | LXMF large message encode + sign | 21.18 us | 45.26 us | 2.14x |
>
> — [github.com/FreeTAKTeam/LXMF-rs/blob/f7d3935ec45b7b28b89a7734d76d4e9…](https://github.com/FreeTAKTeam/LXMF-rs/blob/f7d3935ec45b7b28b89a7734d76d4e9fd1723dad/README.md)

> | LXMF resource-sized message encode + sign | protocol_core | 16384 | 1 | 65.72 us | 85.59 us | 1.30x |
>
> — [github.com/FreeTAKTeam/LXMF-rs/blob/f7d3935ec45b7b28b89a7734d76d4e9…](https://github.com/FreeTAKTeam/LXMF-rs/blob/f7d3935ec45b7b28b89a7734d76d4e9fd1723dad/docs/performance.md)

> | Reticulum identity decrypt | protocol_core | 2048 | 1 | 38.35 us | 39.52 us | 1.03x |
>
> — [github.com/FreeTAKTeam/LXMF-rs/blob/f7d3935ec45b7b28b89a7734d76d4e9…](https://github.com/FreeTAKTeam/LXMF-rs/blob/f7d3935ec45b7b28b89a7734d76d4e9fd1723dad/docs/performance.md)

> | Reticulum packet pack | protocol_core | 128 | 1 | 15 ns | 2.07 us | 141.84x | 2.19% | 1.26% | 502.5 MiB | 59.7 MiB |
>
> — [github.com/FreeTAKTeam/LXMF-rs/blob/f7d3935ec45b7b28b89a7734d76d4e9…](https://github.com/FreeTAKTeam/LXMF-rs/blob/f7d3935ec45b7b28b89a7734d76d4e9fd1723dad/docs/performance.md)

> Release dashboards published before this methodology (up to and including v0.14.0) overstate Rust's advantage; this page supersedes them.
>
> — [github.com/FreeTAKTeam/LXMF-rs/blob/f7d3935ec45b7b28b89a7734d76d4e9…](https://github.com/FreeTAKTeam/LXMF-rs/blob/f7d3935ec45b7b28b89a7734d76d4e9fd1723dad/docs/performance.md)

> Workloads do the same work on both sides: LXMF encode signs and decode verifies the Ed25519 signature, as `LXMessage.pack()` and `LXMessage.unpack_from_bytes()` do
>
> — [github.com/FreeTAKTeam/LXMF-rs/blob/f7d3935ec45b7b28b89a7734d76d4e9…](https://github.com/FreeTAKTeam/LXMF-rs/blob/f7d3935ec45b7b28b89a7734d76d4e9fd1723dad/docs/performance.md)

> Python runs with the PyCA `cryptography` backend that a normal `pip install rns` uses; the benchmark refuses to run on RNS's pure-Python fallback. Earlier datasets did not meet these rules and overstated Rust's advantage.
>
> — [github.com/FreeTAKTeam/LXMF-rs/blob/f7d3935ec45b7b28b89a7734d76d4e9…](https://github.com/FreeTAKTeam/LXMF-rs/blob/f7d3935ec45b7b28b89a7734d76d4e9fd1723dad/docs/performance.md)

> The report uses `5` interleaved comparison runs and `3` isolated resource runs.
>
> — [github.com/FreeTAKTeam/LXMF-rs/blob/f7d3935ec45b7b28b89a7734d76d4e9…](https://github.com/FreeTAKTeam/LXMF-rs/blob/f7d3935ec45b7b28b89a7734d76d4e9fd1723dad/docs/performance.md)

> - Timestamp: `2026-11-02T01:04:21Z`
>
> — [github.com/FreeTAKTeam/LXMF-rs/blob/f7d3935ec45b7b28b89a7734d76d4e9…](https://github.com/FreeTAKTeam/LXMF-rs/blob/f7d3935ec45b7b28b89a7734d76d4e9fd1723dad/docs/performance.md)

> - Rust: `rustc 1.99.1 (58cf8f9c3 2026-10-13)`
>
> — [github.com/FreeTAKTeam/LXMF-rs/blob/f7d3935ec45b7b28b89a7734d76d4e9…](https://github.com/FreeTAKTeam/LXMF-rs/blob/f7d3935ec45b7b28b89a7734d76d4e9fd1723dad/docs/performance.md)

> - Python: `Python 3.14.4`
>
> — [github.com/FreeTAKTeam/LXMF-rs/blob/f7d3935ec45b7b28b89a7734d76d4e9…](https://github.com/FreeTAKTeam/LXMF-rs/blob/f7d3935ec45b7b28b89a7734d76d4e9fd1723dad/docs/performance.md)

> - CPU: `Intel(R) Core(TM) Ultra 7 165H`
>
> — [github.com/FreeTAKTeam/LXMF-rs/blob/f7d3935ec45b7b28b89a7734d76d4e9…](https://github.com/FreeTAKTeam/LXMF-rs/blob/f7d3935ec45b7b28b89a7734d76d4e9fd1723dad/docs/performance.md)

> No E2E measurements are published in this dataset. The previous harness timed debug Rust builds and about one second of RPC-helper start-up inside Rust's boundary
>
> — [github.com/FreeTAKTeam/LXMF-rs/blob/f7d3935ec45b7b28b89a7734d76d4e9…](https://github.com/FreeTAKTeam/LXMF-rs/blob/f7d3935ec45b7b28b89a7734d76d4e9fd1723dad/docs/performance.md)

> The canonical release reference remains Python Reticulum 1.5.2 at
>
> — [github.com/FreeTAKTeam/LXMF-rs/blob/f7d3935ec45b7b28b89a7734d76d4e9…](https://github.com/FreeTAKTeam/LXMF-rs/blob/f7d3935ec45b7b28b89a7734d76d4e9fd1723dad/README.md)

> with Python LXMF 0.9.6 at
>
> — [github.com/FreeTAKTeam/LXMF-rs/blob/f7d3935ec45b7b28b89a7734d76d4e9…](https://github.com/FreeTAKTeam/LXMF-rs/blob/f7d3935ec45b7b28b89a7734d76d4e9fd1723dad/README.md)

> (superseded: measured before Rust and Python did matched work, so it overstates Rust)
>
> — [github.com/FreeTAKTeam/LXMF-rs/blob/f7d3935ec45b7b28b89a7734d76d4e9…](https://github.com/FreeTAKTeam/LXMF-rs/blob/f7d3935ec45b7b28b89a7734d76d4e9fd1723dad/README.md)

> Reticulum is a public-domain protocol whose authoritative specification is its Python reference implementation.
>
> — [github.com/FreeTAKTeam/LXMF-rs/blob/f7d3935ec45b7b28b89a7734d76d4e9…](https://github.com/FreeTAKTeam/LXMF-rs/blob/f7d3935ec45b7b28b89a7734d76d4e9fd1723dad/README.md)

> | LXMF message decode | 225 ns | 7.99 ms | 35459.28x |
>
> — [github.com/FreeTAKTeam/LXMF-rs/blob/c59f35f62fb3196eeb391c943b840f0…](https://github.com/FreeTAKTeam/LXMF-rs/blob/c59f35f62fb3196eeb391c943b840f0ad53ca2f3/README.md)

> | LXMF large message encode | 773 ns | 2.12 ms | 2743.59x |
>
> — [github.com/FreeTAKTeam/LXMF-rs/blob/c59f35f62fb3196eeb391c943b840f0…](https://github.com/FreeTAKTeam/LXMF-rs/blob/c59f35f62fb3196eeb391c943b840f0ad53ca2f3/README.md)

> | Reticulum packet unpack | protocol_core | 128 | 1 | 26 ns | 1.22 us | 46.47x |
>
> — [github.com/FreeTAKTeam/LXMF-rs/blob/f7d3935ec45b7b28b89a7734d76d4e9…](https://github.com/FreeTAKTeam/LXMF-rs/blob/f7d3935ec45b7b28b89a7734d76d4e9fd1723dad/docs/performance.md)

> Release dataset: `v0.10.1` at `25a976945cb335dff3be692981151c8741a5fdeb`
>
> — [github.com/FreeTAKTeam/LXMF-rs/blob/c59f35f62fb3196eeb391c943b840f0…](https://github.com/FreeTAKTeam/LXMF-rs/blob/c59f35f62fb3196eeb391c943b840f0ad53ca2f3/README.md)

> However, we reject the assertion that AI-assisted analysis or reimplementation automatically constitutes copyright infringement.
>
> — [github.com/FreeTAKTeam/LXMF-rs/blob/f7d3935ec45b7b28b89a7734d76d4e9…](https://github.com/FreeTAKTeam/LXMF-rs/blob/f7d3935ec45b7b28b89a7734d76d4e9fd1723dad/README.md)

</details>
