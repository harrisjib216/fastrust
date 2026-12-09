# lesspass.rs (LessPass password generator)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Password hashing and tokens](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `GPL-3.0-only` · 🟢 active

> Unofficial Rust LessPass client, 213 ms vs 61 ms per password against the Python CLI, mostly interpreter start-up.

| | |
|---|---|
| **Beats** | lesspass-cli, the official Python LessPass client (hashlib.pbkdf2_hmac) |
| **Claimed result** | more than triple the speed: lesspass-cli 213.0 ms vs lesspass.rs 61.3 ms mean for a 32-character password |
| **Workload** | Generating one 32-character LessPass password (PBKDF2-SHA256, 100,000 iterations) from the command line |
| **Metric** | time (hyperfine mean, whole process) |
| **Measured** | 2021-12 |
| **Last commit** | 2025-07-15 |
| **Platforms** | Any; library supports no_std |
| **Install** | cargo install lesspass |
| **Links** | [repository](https://github.com/71/lesspass.rs) · [documentation](https://docs.rs/lesspass) · [benchmark](https://github.com/71/lesspass.rs/blob/7befe4b67d55dcd126740a2d4f524ca2afd49ada/README.md) |

## Verdict

The 213.0 ms vs 61.3 ms hyperfine result (about 3.5x) is end-to-end process time, so it mixes CPython interpreter start-up and imports with the 100,000-iteration PBKDF2-SHA256 that both clients spend most of their work on (Python's hashlib calls into OpenSSL). The win is real for one-shot CLI use, but it says little about the hashing itself, and no hardware is given.

**Why tier C:** First-party hyperfine output; the commands are shown but the machine, OS and versions are not.

## Use it when

- You call LessPass from scripts or shell completions where per-invocation latency matters

## Skip it when

- You generate passwords interactively: both finish in a fraction of a second

## How it is fast

A native binary with no interpreter start-up, and password rendering rewritten to avoid allocations; the PBKDF2 work itself is RustCrypto pbkdf2 + sha2 versus OpenSSL behind hashlib.

## What it costs

- GPL-3.0
- Not the official client

## Problems with the evidence

- Whole-process timing includes Python start-up
- Machine and versions not stated
- Unofficial client; verify output compatibility before relying on it

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> this Rust implementation manages to more than triple the speed of execution.
>
> — [github.com/71/lesspass.rs/blob/7befe4b67d55dcd126740a2d4f524ca2afd4…](https://github.com/71/lesspass.rs/blob/7befe4b67d55dcd126740a2d4f524ca2afd49ada/README.md)

> Time (mean ± σ):     213.0 ms ±   1.1 ms    [User: 0.0 ms, System: 0.0 ms]
>
> — [github.com/71/lesspass.rs/blob/7befe4b67d55dcd126740a2d4f524ca2afd4…](https://github.com/71/lesspass.rs/blob/7befe4b67d55dcd126740a2d4f524ca2afd49ada/README.md)

> Time (mean ± σ):      61.3 ms ±   0.3 ms    [User: 0.7 ms, System: 4.1 ms]
>
> — [github.com/71/lesspass.rs/blob/7befe4b67d55dcd126740a2d4f524ca2afd4…](https://github.com/71/lesspass.rs/blob/7befe4b67d55dcd126740a2d4f524ca2afd49ada/README.md)

> $ hyperfine 'lesspass example.org contact@example.org password -L 32'
>
> — [github.com/71/lesspass.rs/blob/7befe4b67d55dcd126740a2d4f524ca2afd4…](https://github.com/71/lesspass.rs/blob/7befe4b67d55dcd126740a2d4f524ca2afd49ada/README.md)

</details>
