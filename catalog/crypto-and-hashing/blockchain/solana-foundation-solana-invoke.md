# solana-invoke (cross-program invocation for Solana programs)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Blockchain clients, EVMs and Ethereum tooling](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Drop-in for solana_program's invoke that skips copies and allocations; a two-account CPI cost 392 or 197 compute units instead of 536.

| | |
|---|---|
| **Beats** | solana_program::program::invoke (solana-cpi's invoke/invoke_signed), the standard way for a Solana program to call another program |
| **Claimed result** | One lamport transfer via CPI with two accounts: solana_program::program::invoke 536 cus, solana-invoke invoke 392 cus, invoke_unchecked 197 cus. That is 27% and 63% fewer compute units (derived from page data) |
| **Workload** | A test program that transfers 1 lamport three times through the system program: once with solana_cpi::invoke, once with solana-invoke's invoke and once with invoke_unchecked, two accounts and about 16 bytes of instruction data |
| **Metric** | compute units consumed per CPI call |
| **Last commit** | 2026-10-19 |
| **Platforms** | Solana on-chain programs (SBF target); compiles on host for tests |
| **Install** | cargo add solana-invoke |
| **Links** | [repository](https://github.com/solana-foundation/solana-invoke) · [documentation](https://docs.rs/solana-invoke) · [benchmark](https://github.com/solana-foundation/solana-invoke/blob/a7c7940b23217e942ca539aea5fa3dc2b4004423/README.md) |

## Verdict

In the repository's test program, one system-program transfer through solana_cpi::invoke cost 536 compute units of overhead, through solana-invoke's checked invoke 392 and through its invoke_unchecked 197. Compute units are counted by the runtime, so the figures are deterministic for a given build; the README notes the savings grow with the number of accounts and the size of the data passed.

**Why tier C:** First-party program log in the README from a test program that is in the repository; compute units do not depend on hardware, but the SDK and compiler versions behind the logged run are not stated.

## Use it when

- Your program makes many cross-program invocations and is close to its compute budget
- You want lower heap use per CPI without changing call sites

## Skip it when

- You use invoke_unchecked without being sure no account is mutably borrowed elsewhere: it removes the borrow checks that the 392-unit version keeps
- Your program makes one CPI per transaction, where 144 compute units rarely matter

## How it is fast

solana_program's invoke copies the instruction and account metadata into new heap-allocated structures before making the CPI syscall; solana-invoke builds the stable-layout structures the syscall expects directly from the existing AccountInfos without extra copies or allocations, and invoke_unchecked also skips the RefCell borrow checks on the accounts.

## What it costs

- invoke_unchecked trades safety checks for the larger saving

## Problems with the evidence

- One logged run of a two-account transfer; savings for other instructions are described but not measured
- The solana-cpi and compiler versions behind the logged figures are not stated, and the standard invoke may have improved since

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-08</summary>

> Program log: invoked system program via solana_program::program::invoke successfully: 536 cus
>
> — [github.com/solana-foundation/solana-invoke/blob/a7c7940b23217e942ca…](https://github.com/solana-foundation/solana-invoke/blob/a7c7940b23217e942ca539aea5fa3dc2b4004423/README.md)

> Program log: invoked system program via our invoke successfully: 392 cus
>
> — [github.com/solana-foundation/solana-invoke/blob/a7c7940b23217e942ca…](https://github.com/solana-foundation/solana-invoke/blob/a7c7940b23217e942ca539aea5fa3dc2b4004423/README.md)

> Program log: invoked system program via our invoke successfully: 197 cus
>
> — [github.com/solana-foundation/solana-invoke/blob/a7c7940b23217e942ca…](https://github.com/solana-foundation/solana-invoke/blob/a7c7940b23217e942ca539aea5fa3dc2b4004423/README.md)

> The compute and heap savings scale with the amount of accounts and data passed in on CPI. Even in the test program featured in `test-program/`, which passes in only two accounts and O(16 bytes) of data, a significant saving is observed (overhead reduced from 536 cus -> 197 cus).
>
> — [github.com/solana-foundation/solana-invoke/blob/a7c7940b23217e942ca…](https://github.com/solana-foundation/solana-invoke/blob/a7c7940b23217e942ca539aea5fa3dc2b4004423/README.md)

> The current CPI functions `solana_program::program::invoke*` perform unnecessary copies and allocations. This crate removes these inefficiencies in a manner that is 100% backwards compatible.
>
> — [github.com/solana-foundation/solana-invoke/blob/a7c7940b23217e942ca…](https://github.com/solana-foundation/solana-invoke/blob/a7c7940b23217e942ca539aea5fa3dc2b4004423/README.md)

</details>
