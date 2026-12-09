# parallel (MIT/Rust Parallel, a GNU Parallel clone)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> Rust rewrite of GNU Parallel's core job runner; in the author's 2016 runs it finished 10,000 tiny echo jobs in 3 s where GNU Parallel took 1:53, using about a ninth of the memory.

| | |
|---|---|
| **Beats** | GNU Parallel (the Perl program, version not stated) installed as /usr/bin/parallel |
| **Claimed result** | seq 1 10000 \| parallel echo: GNU Parallel 1:53.08 wall and 16140 KB maximum RSS vs Rust Parallel 0:03.01 and 1768 KB; parallel cat ::: /usr/bin/*: 0:44.62 and 17576 KB vs 0:02.86 and 1844 KB; parallel --joblog log echo ::: $(seq 1 1000): 0:12.05 and 16624 KB vs 0:00.36 and 1768 KB. That is 37.6x, 15.6x and 33.5x less wall time and 9.1x to 9.5x less memory (derived from page data). |
| **Workload** | Three command lines on one machine, output sent to /dev/null: echo each of 1 to 10,000 read from stdin; cat every binary in /usr/bin; echo 1 to 1,000 given as arguments while writing a --joblog file |
| **Metric** | wall-clock time and maximum resident set size (GNU time -v, one run each) |
| **Toolchain** | Rust Parallel built --release for x86_64-unknown-linux-musl; rustc version not stated |
| **Measured** | 2016-12 |
| **Last commit** | 2017-12-03 |
| **Platforms** | Unix (jobs run through sh -c) and Windows (cmd /C), per the README |
| **Install** | cargo install --git https://github.com/mmstick/parallel (every published crates.io version is yanked) |
| **Links** | [repository](https://github.com/mmstick/parallel) · [benchmark](https://github.com/mmstick/parallel/blob/c5a0df810acae4ca04bc4c0291e9f0f00309c828/README.md) |

## Verdict

The README's three runs show 15x to 38x less wall time and about a ninth of the memory, which fits GNU Parallel being a Perl program with a high per-job cost; but they are single runs from December 2016 with no hardware or GNU Parallel version, Rust Parallel ran most jobs on about one core where GNU Parallel used two, and the project stopped in December 2017 with every crates.io release yanked.

**Why tier C:** First-party README with the exact command lines and GNU time -v output; one run per case, no CPU, OS, GNU Parallel version or rustc version, and the build used the musl target, which the author says matters.

## Use it when

- You run very many short jobs, where per-job overhead dominates and GNU Parallel's Perl start-up and bookkeeping show
- You only need the common subset of GNU Parallel syntax (:::, ::::, {} placeholders, --pipe, --joblog)

## Skip it when

- You rely on GNU Parallel features beyond that subset, such as remote execution over SSH; the README points to a to-do list of missing features
- You want maintained software: the repository has been idle since 2017 and the crate cannot be installed from crates.io

## How it is fast

A compiled binary spawns each job directly and keeps little state per job, so the fixed per-job cost of starting and bookkeeping in GNU Parallel's Perl interpreter disappears; from version 0.7.0, the one the benchmarks were added with, job output is buffered in temporary files on disk instead of in memory, which is what keeps resident memory near 1.8 MB.

## What it costs

- Buffering job output on disk trades memory for temporary-file I/O
- Only part of GNU Parallel's option set is implemented

## Problems with the evidence

- Single runs from December 2016 against an unstated GNU Parallel version on unstated hardware
- GNU Parallel used 222-238% CPU against Rust Parallel's 85-191%, so the two did not run the same degree of parallelism
- The README says the musl build 'doubles performance' and halves memory compared with glibc but publishes no glibc numbers
- Every job runs through sh -c by default, which the README says comes at a performance cost; --no-shell avoids it
- The jobs (echo, cat) do almost no work, so the ratios measure per-job overhead, not throughput on real workloads

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> Note: Parallel in these benchmarks is compiled with MUSL instead of glibc. This is highly recommended as it reduces memory consumption by half and doubles performance.
>
> — [github.com/mmstick/parallel/blob/c5a0df810acae4ca04bc4c0291e9f0f003…](https://github.com/mmstick/parallel/blob/c5a0df810acae4ca04bc4c0291e9f0f00309c828/README.md)

> ~/D/parallel (master) $ seq 1 10000 | time -v /usr/bin/parallel echo > /dev/null     User time (seconds): 194.73     System time (seconds): 66.49     Percent of CPU this job got: 230%     Elapsed (wall clock) time (h:mm:ss or m:ss): 1:53.08     Maximum resident set size (kbytes): 16140
>
> — [github.com/mmstick/parallel/blob/c5a0df810acae4ca04bc4c0291e9f0f003…](https://github.com/mmstick/parallel/blob/c5a0df810acae4ca04bc4c0291e9f0f00309c828/README.md)

> ~/D/parallel (master) $ seq 1 10000 | time -v target/release/x86_64-unknown-linux-musl/parallel echo > /dev/null     User time (seconds): 0.40 	System time (seconds): 2.53 	Percent of CPU this job got: 97% 	Elapsed (wall clock) time (h:mm:ss or m:ss): 0:03.01     Maximum resident set size (kbytes): 1768
>
> — [github.com/mmstick/parallel/blob/c5a0df810acae4ca04bc4c0291e9f0f003…](https://github.com/mmstick/parallel/blob/c5a0df810acae4ca04bc4c0291e9f0f00309c828/README.md)

> ~/D/parallel (master) $ time -v /usr/bin/parallel cat ::: /usr/bin/* > /dev/null     User time (seconds): 71.71     System time (seconds): 27.67     Percent of CPU this job got: 222%     Elapsed (wall clock) time (h:mm:ss or m:ss): 0:44.62     Maximum resident set size (kbytes): 17576
>
> — [github.com/mmstick/parallel/blob/c5a0df810acae4ca04bc4c0291e9f0f003…](https://github.com/mmstick/parallel/blob/c5a0df810acae4ca04bc4c0291e9f0f00309c828/README.md)

> Percent of CPU this job got: 191% 	Elapsed (wall clock) time (h:mm:ss or m:ss): 0:02.86     Maximum resident set size (kbytes): 1844
>
> — [github.com/mmstick/parallel/blob/c5a0df810acae4ca04bc4c0291e9f0f003…](https://github.com/mmstick/parallel/blob/c5a0df810acae4ca04bc4c0291e9f0f00309c828/README.md)

> ~/D/parallel (master) $ time -v /usr/bin/parallel --joblog log echo ::: $(seq 1 1000) > /dev/null     User time (seconds): 21.27     System time (seconds): 7.44     Percent of CPU this job got: 238%     Elapsed (wall clock) time (h:mm:ss or m:ss): 0:12.05     Maximum resident set size (kbytes): 16624
>
> — [github.com/mmstick/parallel/blob/c5a0df810acae4ca04bc4c0291e9f0f003…](https://github.com/mmstick/parallel/blob/c5a0df810acae4ca04bc4c0291e9f0f00309c828/README.md)

> Percent of CPU this job got: 85%     Elapsed (wall clock) time (h:mm:ss or m:ss): 0:00.36     Maximum resident set size (kbytes): 1768
>
> — [github.com/mmstick/parallel/blob/c5a0df810acae4ca04bc4c0291e9f0f003…](https://github.com/mmstick/parallel/blob/c5a0df810acae4ca04bc4c0291e9f0f00309c828/README.md)

> commands are executed in the platform's preferred shell by default, which is `sh -c` on Unix systems, and `cmd /C` on Windows. This comes at a performance cost, so it can be disabled with the --no-shell option.
>
> — [github.com/mmstick/parallel/blob/c5a0df810acae4ca04bc4c0291e9f0f003…](https://github.com/mmstick/parallel/blob/c5a0df810acae4ca04bc4c0291e9f0f00309c828/README.md)

</details>
