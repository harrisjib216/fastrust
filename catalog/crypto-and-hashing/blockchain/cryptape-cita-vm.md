# cita-vm

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Blockchain clients, EVMs and Ethereum tooling](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> EVM implementation for the CITA chain that claimed in 2018 to run up to 5x faster than Parity's EVM.

| | |
|---|---|
| **Beats** | Parity (OpenEthereum) EVM and go-ethereum's EVM, 2018 versions |
| **Claimed result** | up to 5x faster than parity |
| **Workload** | ethereum/tests VMTests vmPerformance cases (ackermann, fibonacci, manyFunctions, add, divadd, exp, mul, mulmod loops) |
| **Metric** | execution time (units not labelled) |
| **Hardware** | Intel Xeon E5-26xx v3 |
| **Measured** | 2018-12 |
| **Last commit** | 2026-08-14 |
| **Platforms** | Anywhere Rust builds |
| **Install** | cargo add cita-vm |
| **Links** | [repository](https://github.com/cryptape/cita-vm) · [documentation](https://docs.rs/crate/cita-vm) · [benchmark](https://github.com/cryptape/cita-vm/blob/c8d8adf1a42d409581a64483f95d47dd66dab790/README.md) |

## Verdict

The README claims up to 5x faster than parity and calls cita-vm the fastest EVM, backed by two bar charts from December 2018 on the ethereum/tests vmPerformance suite with an unlabelled y axis. In the charts go-ethereum beats cita-vm on mulmod-2M, Parity is long discontinued, and today's fast EVMs (evmone, revm) aren't compared. The numbers are only in images, so the size of the lead can't be checked.

**Why tier D:** Numbers only in chart images with no axis units, harness or versions; the CPU is given only as Xeon E5-26xx v3.

## Use it when

- You run CITA or need a small, embeddable Yellow Paper EVM

## Skip it when

- You need a current-hardfork EVM with the best performance; compare revm and evmone

## How it is fast

It is an EVM interpreter written directly from the Yellow Paper on ethereum-types U256 arithmetic; the README doesn't say where the gain over Parity comes from.

## What it costs

- Targets the 2018 Yellow Paper rather than current Ethereum hard forks

## Problems with the evidence

- Chart-only evidence with unlabelled units
- Baselines are 2018 Parity and go-ethereum
- go-ethereum was faster on mulmod-2M in the chart

## Evidence

<details>
<summary>2 quotes from the sources, checked 2026-12-09</summary>

> Fast EVM implementation for CITA. Tuned for high performance, up to 5x faster than parity.
>
> — [github.com/cryptape/cita-vm/blob/c8d8adf1a42d409581a64483f95d47dd66…](https://github.com/cryptape/cita-vm/blob/c8d8adf1a42d409581a64483f95d47dd66dab790/README.md)

> In short, cita-vm is the fastest EVM. Below are [benchmark](https://github.com/ethereum/tests/tree/develop/VMTests/vmPerformance) results on **Intel(R) Xeon(R) CPU E5-26xx v3**.
>
> — [github.com/cryptape/cita-vm/blob/c8d8adf1a42d409581a64483f95d47dd66…](https://github.com/cryptape/cita-vm/blob/c8d8adf1a42d409581a64483f95d47dd66dab790/README.md)

</details>
