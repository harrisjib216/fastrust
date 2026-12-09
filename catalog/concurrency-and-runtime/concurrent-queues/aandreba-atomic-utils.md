# utils-atomics (FillQueue)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Concurrent and work-stealing queues](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🟡 stale

> Atomic linked-list FillQueue claimed 2-3x faster to drain than Mutex<Vec> or SegQueue; the benchmark only times draining an already-empty queue.

| | |
|---|---|
| **Beats** | crossbeam SegQueue and Mutex<Vec<_>> |
| **Claimed result** | chopping elements around 2 times faster than Mutex<Vec<_>> and 3 times faster than SegQueue; sheet averages FillQueue 5,556 vs Mutex<Vec<_>> 10,738 vs SegQueue 17,968, flat from 1 to 10000 elements |
| **Workload** | Draining (chop) a queue filled with 1 to 10,000 usize values, single thread |
| **Metric** | Time per drain (criterion) |
| **Hardware** | Intel Core i7-8700, 16GB DDR4-3000 |
| **Measured** | 2022-08 |
| **Last commit** | 2023-12-20 |
| **Platforms** | Any; no_std with alloc; some features nightly |
| **Install** | cargo add utils-atomics |
| **Links** | [repository](https://github.com/Aandreba/atomic-utils) · [documentation](https://docs.rs/utils-atomics) · [benchmark](https://docs.google.com/spreadsheets/d/1wcyD3TlCQMCPFHOfeko5ytn-R7aM8T7lyKVir6vf_Wo/export?format=csv&gid=1927861914) |

## Verdict

The chop benchmark fills each queue once, outside the timed closure, and then drains it inside b.iter, so every iteration after the first drains an empty queue. The published sheet shows exactly that: chop time is flat from 1 to 10,000 elements (FillQueue 5,566 to 5,543, SegQueue 17,985 to 18,109), so the 2x and 3x figures compare the cost of an empty chop, a lock-and-take and a failed pop, not draining a full queue.

**Why tier C:** First-party criterion benchmarks and results sheet, with CPU stated; the harness is public, which is how the flaw shows.

## Skip it when

- Choosing a queue on the strength of the README figures: they time empty drains
- You need FIFO order (FillQueue drains LIFO)

## How it is fast

Pushes allocate a node and swap it onto an atomic list head; chop swaps the head to null once and iterates the detached list, so draining is one atomic operation instead of a pop per element.

## What it costs

- One heap allocation per push
- LIFO order on chop

## Problems with the evidence

- Queues are filled outside b.iter and emptied by the first iteration
- Results flat across 1 to 10,000 elements confirm the empty-queue measurement
- README wording is "expected to be", not a measured claim

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> but "chopping" elements is expected to be arround 2 times faster than with a `Mutex<Vec<_>>`, and 3 times faster than a `SegQueue`
>
> — [github.com/Aandreba/atomic-utils/blob/d5e343bf404279f787a52e6de4232…](https://github.com/Aandreba/atomic-utils/blob/d5e343bf404279f787a52e6de423200f024d236d/README.md)

> let queue = SegQueue::new();         (0usize..i).into_iter().for_each(|i| queue.push(i));
>
> — [github.com/Aandreba/atomic-utils/blob/d5e343bf404279f787a52e6de4232…](https://github.com/Aandreba/atomic-utils/blob/d5e343bf404279f787a52e6de423200f024d236d/benches/queue_chop.rs)

> b.iter(|| {                 while let Some(x) = queue.pop() {
>
> — [github.com/Aandreba/atomic-utils/blob/d5e343bf404279f787a52e6de4232…](https://github.com/Aandreba/atomic-utils/blob/d5e343bf404279f787a52e6de423200f024d236d/benches/queue_chop.rs)

> Elements/Time (us),1,10,100,1000,10000,Average,Delta Average
>
> — [docs.google.com/spreadsheets/d/1wcyD3TlCQMCPFHOfeko5ytn-R7aM8T7lyKV…](https://docs.google.com/spreadsheets/d/1wcyD3TlCQMCPFHOfeko5ytn-R7aM8T7lyKVir6vf_Wo/export?format=csv&gid=1927861914)

> SegQueue,"17,985","18,031","17,883","17,832","18,109","17,968","3,23"
>
> — [docs.google.com/spreadsheets/d/1wcyD3TlCQMCPFHOfeko5ytn-R7aM8T7lyKV…](https://docs.google.com/spreadsheets/d/1wcyD3TlCQMCPFHOfeko5ytn-R7aM8T7lyKVir6vf_Wo/export?format=csv&gid=1927861914)

> Mutex<Vec<_>>,"10,763","10,777","10,817","10,832","10,501","10,738","1,93"
>
> — [docs.google.com/spreadsheets/d/1wcyD3TlCQMCPFHOfeko5ytn-R7aM8T7lyKV…](https://docs.google.com/spreadsheets/d/1wcyD3TlCQMCPFHOfeko5ytn-R7aM8T7lyKVir6vf_Wo/export?format=csv&gid=1927861914)

> FillQueue,"5,566","5,557","5,556","5,559","5,543","5,556",
>
> — [docs.google.com/spreadsheets/d/1wcyD3TlCQMCPFHOfeko5ytn-R7aM8T7lyKV…](https://docs.google.com/spreadsheets/d/1wcyD3TlCQMCPFHOfeko5ytn-R7aM8T7lyKVir6vf_Wo/export?format=csv&gid=1927861914)

</details>
