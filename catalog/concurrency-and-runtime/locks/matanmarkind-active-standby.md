# active_standby (double-buffered reader-writer lock)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Locks](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Lock that keeps two copies of the data so readers never wait on the writer; reads under load are 20-40x cheaper than parking_lot::RwLock, at the price of writes applied twice.

| | |
|---|---|
| **Beats** | parking_lot::RwLock (and left-right, the crate with the same design) |
| **Claimed result** | Read guard with work, 14 readers: unsync 49–51 ns and sync 60–64 ns vs parking_lot::RwLock 2–2.1 µs; write guard with work, 14 readers: sync 551–595 ns vs 21–23 µs; solo write guard 92–95 ns vs 14 ns (5.5-7x slower) |
| **Workload** | Take and drop read or write guards with N background readers that hold guards 1-2 µs and think 1-5 µs, and a writer that holds 2-10 µs and thinks 10-100 µs; also solo and nonstop-contention variants |
| **Metric** | Time to take and drop a guard (Criterion iter_custom), range over 3 runs |
| **Hardware** | Blacksmith blacksmith-16vcpu-ubuntu-2404-arm runner (16 vCPU ARM, shared host) |
| **OS** | Ubuntu 24.04 |
| **Toolchain** | rustc 1.100.1 |
| **Measured** | 2026-11 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Any Rust target with std threads |
| **Install** | cargo add active_standby |
| **Links** | [repository](https://github.com/matanmarkind/active_standby) · [documentation](https://docs.rs/active_standby) · [benchmark](https://github.com/matanmarkind/active_standby/blob/d278f40fb01b2e34e3f75dc4e0f82c12f6b0523e/benches/README.md) |

## Verdict

In the 5.0.0 benchmark records (three CI runs, rustc 1.100.1, 16-vCPU ARM), a read guard under a realistic workload costs 49-64 ns with active_standby against 0.99-2.1 µs for parking_lot::RwLock, about 20-40x cheaper. With the writer's hold time counted in, writes are also at least 8x cheaper. The README is upfront about the costs. Every write is applied twice and waits for readers, so an uncontended write is 5.5-7x a plain RwLock's (92-96 ns vs 14 ns), and under nonstop contention the RwLock writer is cheaper. Reads match left-right, the crate with the same design.

**Why tier A:** Criterion suite and CI workflow in the repository, raw records with rustc version, runner type and commit; first-party.

## Use it when

- Read-mostly shared state with many reader threads
- Readers must never block behind a slow writer

## Skip it when

- Write-heavy or uncontended data, where a plain RwLock or Mutex is cheaper
- Large data where keeping two copies is too costly

## How it is fast

Readers always read the active copy while the writer updates the standby copy, swaps the two and replays the update, so readers only touch per-thread (sync) or per-handle (unsync) epoch counters instead of a shared lock word.

## What it costs

- Twice the memory
- Every update runs twice, so it must be deterministic
- Writers wait for readers to leave the standby table

## Problems with the evidence

- Shared CI runners; contention numbers vary by up to about 40% between runs
- First-party

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> | N readers | unsync   | sync     | `left-right` | `parking_lot::RwLock` | |-----------|----------|----------|--------------|-----------------------| | 2         | 50–52 ns | 59–64 ns | 52–57 ns     | 0.99–1.1 µs           | | 14        | 49–51 ns | 60–64 ns | 52–55 ns     | 2–2.1 µs              |
>
> — [github.com/matanmarkind/active_standby/blob/d278f40fb01b2e34e3f75dc…](https://github.com/matanmarkind/active_standby/blob/d278f40fb01b2e34e3f75dc4e0f82c12f6b0523e/benches/README.md)

> | 14        | 1.8–2 µs   | 551–595 ns | 0.58–1.5 µs  | 21–23 µs              |
>
> — [github.com/matanmarkind/active_standby/blob/d278f40fb01b2e34e3f75dc…](https://github.com/matanmarkind/active_standby/blob/d278f40fb01b2e34e3f75dc4e0f82c12f6b0523e/benches/README.md)

> | `wguard` | 92–95 ns | 92–96 ns | 78–79 ns     | 14 ns                 |
>
> — [github.com/matanmarkind/active_standby/blob/d278f40fb01b2e34e3f75dc…](https://github.com/matanmarkind/active_standby/blob/d278f40fb01b2e34e3f75dc4e0f82c12f6b0523e/benches/README.md)

> Solo, that makes a write 5.5-7x a plain `RwLock`'s.
>
> — [github.com/matanmarkind/active_standby/blob/d278f40fb01b2e34e3f75dc…](https://github.com/matanmarkind/active_standby/blob/d278f40fb01b2e34e3f75dc4e0f82c12f6b0523e/benches/README.md)

> so active_standby's writer is at least 8x cheaper.
>
> — [github.com/matanmarkind/active_standby/blob/d278f40fb01b2e34e3f75dc…](https://github.com/matanmarkind/active_standby/blob/d278f40fb01b2e34e3f75dc4e0f82c12f6b0523e/benches/README.md)

> # blacksmith-16vcpu-ubuntu-2404-arm, rustc 1.100.1 (20ddd0171 2026-11-25)
>
> — [github.com/matanmarkind/active_standby/blob/d278f40fb01b2e34e3f75dc…](https://github.com/matanmarkind/active_standby/blob/d278f40fb01b2e34e3f75dc4e0f82c12f6b0523e/benches/records/bench-5_0_0.txt)

</details>
