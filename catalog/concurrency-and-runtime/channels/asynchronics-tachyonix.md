# tachyonix (async bounded MPSC channel)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Channels](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟡 stale

> Async bounded MPSC channel that moved 1.6-2.4x as many messages as tokio::sync::mpsc in its author's 2022 benchmark; behind futures::mpsc only at capacity 1.

| | |
|---|---|
| **Beats** | tokio::sync::mpsc from Tokio 1.21.2, bounded, on Tokio's multi-threaded runtime; async-channel 1.7.1, flume 0.10.14, futures-channel 0.3.25, postage 0.5.0 and thingbuf 0.1.3 are the other columns |
| **Claimed result** | Mean throughput in msg/s on EC2 c6i.2xlarge (Ice Lake), tachyonix vs tokio::sync::mpsc: pinball with 1 ball 46813686 vs 24627631 (1.9x) and with 241 balls 107038960 vs 44905449 (2.4x); funnel at capacity 10 81322722 vs 15463753 (5.3x) and at capacity 100 115918448 vs 42573052 (2.7x). The next fastest at 241 balls, flume, reached 71010310 (tachyonix 1.5x ahead). At capacity 1 futures::mpsc led with 23682802 against 20869602 for tachyonix, and it also led at capacity 1 on c6a.2xlarge (39230285 vs 31848472) and c6g.2xlarge (27560697 vs 23248635) (ratios derived from page data). |
| **Workload** | tachyobench on Tokio: pinball runs 61 fully connected graphs of 13 nodes whose messages random-walk between nodes, with channel capacity never limiting senders, for 1 to 241 balls; funnel runs 61 rigs of 13 senders sending in a tight loop to one receiver, for capacities 1 to 10000. All logical threads are used; results are means over 10 runs. |
| **Metric** | throughput |
| **Hardware** | AWS EC2 c6i.2xlarge (Intel Xeon Platinum 8375C, Ice Lake), c6a.2xlarge (AMD EPYC 7R13, Zen 3) and c6g.2xlarge (Neoverse N1, Graviton 2) |
| **Toolchain** | rustc 1.64; tachyobench at commit f4642a4 with tachyonix at git rev a58e0ce, Tokio 1.21.2, flume 0.10.14, async-channel 1.7.1, thingbuf 0.1.3 (Cargo.lock) |
| **Measured** | 2022-10-31 |
| **Last commit** | 2024-09-23 |
| **Platforms** | All std targets; runtime-agnostic (any executor) |
| **Install** | cargo add tachyonix |
| **Links** | [repository](https://github.com/asynchronics/tachyonix) · [documentation](https://docs.rs/tachyonix) · [benchmark](https://github.com/asynchronics/tachyobench/blob/3e4dbea04b979dbea35b7d1f0b49c10ae8190c64/results/sha_f4642a4-rustc_1.64-tokio/pinball-c6i.2xlarge.dat) |

## Verdict

In its author's October 2022 tachyobench runs on three EC2 machines, tachyonix moved 1.6x to 2.4x as many messages as tokio::sync::mpsc in the pinball test and 2.2x to 5.3x as many in the funnel test at capacities of 10 or more, and led every other channel there. It is not the fastest everywhere: at capacity 1, futures::mpsc was ahead on all three machines. The numbers are four years old, against Tokio 1.21 on rustc 1.64, and the tachyonix measured was the git commit released a day later as 0.2.0.

**Why tier A:** Public benchmark suite (tachyobench) with the raw result files and Cargo.lock committed, rustc version in the results path and CPU in each file; first-party.

## Use it when

- Async MPSC channels where throughput matters more than fairness, with a bound larger than 1
- Fan-in or message-routing code that is not tied to one executor

## Skip it when

- You need fairness for blocked senders: the README points to tokio's or futures' channels for that
- Senders may be forgotten while blocked (polled but never completed or dropped): each one lowers the effective capacity and can deadlock the channel
- You need MPMC, an unbounded channel, a rendezvous (zero-capacity) channel, or a blocking API
- Capacity-1 channels, where futures::mpsc was faster on every machine tested

## How it is fast

The queue is a fixed array managed with a variant of Dmitry Vyukov's bounded MPMC algorithm, specialised for a single receiver, so a send with capacity left is a lock-free slot claim with no allocation. The receiver is woken through diatomic-waker, a spinlock-free alternative to atomic-waker, and full-queue waits use a separate notifier; the only mutex guards the list of blocked senders, which is off the hot path.

## What it costs

- No fairness for blocked senders: a sender notified first can still be overtaken.
- Forgotten blocked senders permanently reduce capacity.
- Small, intentionally frozen API: MPSC and bounded only, no zero-capacity channels.
- Lock-free unsafe code, checked with Loom and MIRI but not formally verified.

## Problems with the evidence

- First-party results from October 2022 against Tokio 1.21.2 on rustc 1.64; no newer results have been published, though tachyobench's dependencies were updated in July 2025.
- The benchmarked tachyonix was git rev a58e0ce, the code released a day later as 0.2.0; the changelog since lists send and receive deadlines, moving its event primitive into the async-event crate, and MSRV fixes, up to the current 0.3.1.
- The README charts link to the repository's main branch; the numbers here come from the committed .dat files, which are in msg/s while the charts show msg/us.
- The author calls the funnel benchmark less realistic and less objective than pinball; the funnel gap over tokio::sync::mpsc is largest at capacity 10, where Tokio's throughput barely rose above capacity 1.
- Only Tokio results are published, though the suite also runs on other executors; no independent rerun was found.
- The same runs have thingbuf 1.4x to 1.7x ahead of tokio::sync::mpsc in the funnel test at capacities of 100 or more, in line with thingbuf's own 2021 benchmark; kanal is not in the suite.
- No commits since 2024-09-23.

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-05</summary>

> This is a no-frills `async` channel which only claim to fame is to be extremely fast
>
> — [github.com/asynchronics/tachyonix/blob/69151e6b00ce77a1122417b0295c…](https://github.com/asynchronics/tachyonix/blob/69151e6b00ce77a1122417b0295c28de3c20f1db/README.md)

> The reported performance is the mean number of messages per microsecond after averaging over 10 benchmark runs (higher is better).
>
> — [github.com/asynchronics/tachyonix/blob/69151e6b00ce77a1122417b0295c…](https://github.com/asynchronics/tachyonix/blob/69151e6b00ce77a1122417b0295c28de3c20f1db/README.md)

> The reported results were obtained with Tokio, which in practice was found significantly faster than either async-std or smolscale.
>
> — [github.com/asynchronics/tachyonix/blob/69151e6b00ce77a1122417b0295c…](https://github.com/asynchronics/tachyonix/blob/69151e6b00ce77a1122417b0295c28de3c20f1db/README.md)

> Its extrapolation to real-life performance is rather debatable.
>
> — [github.com/asynchronics/tachyonix/blob/69151e6b00ce77a1122417b0295c…](https://github.com/asynchronics/tachyonix/blob/69151e6b00ce77a1122417b0295c28de3c20f1db/README.md)

> if your application requires better fairness guarantees, you should use `tokio`'s or `futures`'s channels.
>
> — [github.com/asynchronics/tachyonix/blob/69151e6b00ce77a1122417b0295c…](https://github.com/asynchronics/tachyonix/blob/69151e6b00ce77a1122417b0295c28de3c20f1db/README.md)

> # Intel(R) Xeon(R) Platinum 8375C CPU @ 2.90GHz [Ice Lake]
>
> — [github.com/asynchronics/tachyobench/blob/3e4dbea04b979dbea35b7d1f0b…](https://github.com/asynchronics/tachyobench/blob/3e4dbea04b979dbea35b7d1f0b49c10ae8190c64/results/sha_f4642a4-rustc_1.64-tokio/pinball-c6i.2xlarge.dat)

> ball count async_channel flume futures_mpsc postage_mpsc tachyonix thingbuf tokio_mpsc
>
> — [github.com/asynchronics/tachyobench/blob/3e4dbea04b979dbea35b7d1f0b…](https://github.com/asynchronics/tachyobench/blob/3e4dbea04b979dbea35b7d1f0b49c10ae8190c64/results/sha_f4642a4-rustc_1.64-tokio/pinball-c6i.2xlarge.dat)

> 1 21177636 22469479 30076653 24855587 46813686 28217673 24627631
>
> — [github.com/asynchronics/tachyobench/blob/3e4dbea04b979dbea35b7d1f0b…](https://github.com/asynchronics/tachyobench/blob/3e4dbea04b979dbea35b7d1f0b49c10ae8190c64/results/sha_f4642a4-rustc_1.64-tokio/pinball-c6i.2xlarge.dat)

> 241 58415646 71010310 57684387 62075526 107038960 64264619 44905449
>
> — [github.com/asynchronics/tachyobench/blob/3e4dbea04b979dbea35b7d1f0b…](https://github.com/asynchronics/tachyobench/blob/3e4dbea04b979dbea35b7d1f0b49c10ae8190c64/results/sha_f4642a4-rustc_1.64-tokio/pinball-c6i.2xlarge.dat)

> capacity async_channel flume futures_mpsc postage_mpsc tachyonix thingbuf tokio_mpsc
>
> — [github.com/asynchronics/tachyobench/blob/3e4dbea04b979dbea35b7d1f0b…](https://github.com/asynchronics/tachyobench/blob/3e4dbea04b979dbea35b7d1f0b49c10ae8190c64/results/sha_f4642a4-rustc_1.64-tokio/funnel-c6i.2xlarge.dat)

> 1 7067008 21917229 23682802 15564088 20869602 15751195 15448920
>
> — [github.com/asynchronics/tachyobench/blob/3e4dbea04b979dbea35b7d1f0b…](https://github.com/asynchronics/tachyobench/blob/3e4dbea04b979dbea35b7d1f0b49c10ae8190c64/results/sha_f4642a4-rustc_1.64-tokio/funnel-c6i.2xlarge.dat)

> 10 36287035 51676982 43088637 50851279 81322722 52050121 15463753
>
> — [github.com/asynchronics/tachyobench/blob/3e4dbea04b979dbea35b7d1f0b…](https://github.com/asynchronics/tachyobench/blob/3e4dbea04b979dbea35b7d1f0b49c10ae8190c64/results/sha_f4642a4-rustc_1.64-tokio/funnel-c6i.2xlarge.dat)

> 100 63102765 74628090 51121665 64367623 115918448 67186900 42573052
>
> — [github.com/asynchronics/tachyobench/blob/3e4dbea04b979dbea35b7d1f0b…](https://github.com/asynchronics/tachyobench/blob/3e4dbea04b979dbea35b7d1f0b49c10ae8190c64/results/sha_f4642a4-rustc_1.64-tokio/funnel-c6i.2xlarge.dat)

> 1 11296638 33981905 39230285 20366309 31848472 18917680 22607308
>
> — [github.com/asynchronics/tachyobench/blob/3e4dbea04b979dbea35b7d1f0b…](https://github.com/asynchronics/tachyobench/blob/3e4dbea04b979dbea35b7d1f0b49c10ae8190c64/results/sha_f4642a4-rustc_1.64-tokio/funnel-c6a.2xlarge.dat)

> 1 6834360 23294476 27560697 14854570 23248635 18985764 17800229
>
> — [github.com/asynchronics/tachyobench/blob/3e4dbea04b979dbea35b7d1f0b…](https://github.com/asynchronics/tachyobench/blob/3e4dbea04b979dbea35b7d1f0b49c10ae8190c64/results/sha_f4642a4-rustc_1.64-tokio/funnel-c6g.2xlarge.dat)

> the next columns are the throughput in msg/s for:
>
> — [github.com/asynchronics/tachyobench/blob/3e4dbea04b979dbea35b7d1f0b…](https://github.com/asynchronics/tachyobench/blob/3e4dbea04b979dbea35b7d1f0b49c10ae8190c64/plot.py)

> name = "tokio" version = "1.21.2"
>
> — [github.com/asynchronics/tachyobench/blob/f4642a4a3f8753bd7c4041aa64…](https://github.com/asynchronics/tachyobench/blob/f4642a4a3f8753bd7c4041aa64b1f4865ce4c260/Cargo.lock)

> source = "git+https://github.com/asynchronics/tachyonix?rev=a58e0ce#a58e0ceff8c27e5d0d974893ec4daafcc2231754"
>
> — [github.com/asynchronics/tachyobench/blob/f4642a4a3f8753bd7c4041aa64…](https://github.com/asynchronics/tachyobench/blob/f4642a4a3f8753bd7c4041aa64b1f4865ce4c260/Cargo.lock)

</details>
