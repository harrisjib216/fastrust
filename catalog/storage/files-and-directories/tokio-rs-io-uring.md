# io-uring (raw io_uring bindings, file reads)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Files and directories](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Low-level io_uring bindings from the Tokio project; 35x a sync pread loop on queue-depth-128 O_DIRECT NVMe reads, slower than plain read() on cached files.

| | |
|---|---|
| **Beats** | A single-threaded std::fs::File read()/pread() loop, pread on a 24-thread pool, and tokio::fs (blocking reads on Tokio's thread pool), reading the same files |
| **Claimed result** | O_DIRECT random 4K reads, 100K reads over 10GB, cold cache: io_uring qd=128 981,026 IOPS vs sync pread 28,038 (35.0×), vs 24-thread pread 561,783 ('beats 24-thread pread() by 75%'); io_uring qd=1 31,767 (1.1×). Warm page cache, ~1GB in files of 100MB down to 10KB: io_uring 8.1 GB/s vs sync 10.5 GB/s and Tokio 27.6 GB/s for 10 × 100MB; 2.7 vs 3.9 and 1.1 GB/s for 50000 × 10KB. |
| **Workload** | Two profiles from io-uring-bench: 100,000 random 4 KiB O_DIRECT reads across a 10 GB working set on ext4 on NVMe (IOPOLL with nvme poll_queues=16, registered buffers and files), and sequential reads of ~1 GB split into 10 to 50,000 files from a warm page cache. |
| **Metric** | throughput |
| **Hardware** | 24-thread machine with an NVMe drive (CPU and drive model not stated) |
| **OS** | Linux, ext4 (kernel not stated) |
| **Toolchain** | Release profile with lto = true, codegen-units = 1; io-uring 0.7, Tokio 1; edition 2024 (rustc version not stated) |
| **Measured** | 2026-04 |
| **Last commit** | 2026-11-30 |
| **Platforms** | Linux only (io_uring, kernel 5.1+; newer opcodes need newer kernels) |
| **Install** | cargo add io-uring |
| **Links** | [repository](https://github.com/tokio-rs/io-uring) · [documentation](https://docs.rs/io-uring) · [benchmark](https://nazquadri.com/blog/the-layer-below/io-uring/) |

## Verdict

On O_DIRECT random 4K reads from NVMe, io_uring at queue depth 128 did 35x the IOPS of a one-at-a-time pread loop and 1.75x a 24-thread pread pool, but only 1.13x at queue depth 1. On warm page-cache sequential reads it was slower than a plain read() loop at every file count and slower than tokio::fs up to 1000 files. The win comes from keeping many reads in flight on a real device, not from the API itself.

**Why tier B:** Independent of the io-uring crate's authors, with public benchmark code (io-uring-bench) and release flags in its Cargo.toml. The CPU, kernel and rustc version are not stated beyond 24 threads, ext4 and NVMe.

## Use it when

- Random reads that actually hit the device (O_DIRECT, data larger than RAM, database storage engines) and can be issued many at a time
- You want one thread to drive an NVMe drive near its IOPS limit instead of a pool of blocking threads

## Skip it when

- Data already in the page cache: io_uring was slower than a single-threaded read() loop at every file count, and a 24-thread pool reached 46-61 GB/s
- Reads issued one at a time (queue depth 1), where the gain was 1.1x
- Containers or hosts that block io_uring syscalls, or non-Linux targets

## How it is fast

Reads are queued as entries in a submission ring shared with the kernel and reaped from a completion ring, so one thread can keep dozens to hundreds of reads in flight with one syscall per batch, or none with polled completions (IOPOLL). Registered buffers and file descriptors skip per-call lookups. A pread loop has one read outstanding at a time, so an NVMe drive idles between calls.

## What it costs

- Submission entries take raw pointers; keeping buffers alive and in place until completion is the caller's job (pushing entries is unsafe).
- O_DIRECT needs aligned buffers and bypasses the page cache, so the application must do its own caching.
- Linux-only, and io_uring is disabled in some container runtimes and hardened kernels.

## Problems with the evidence

- One machine, one run, with the CPU, drive and kernel unnamed.
- The 35x headline needs NVMe poll queues enabled by a kernel module option; the author reports IOPS fall by an order of magnitude without them.
- The headline compares queue depth 128 against one outstanding pread; the like-for-like 24-thread pread pool is 1.75x behind (derived from page data).
- The README in the benchmark repository reports a separate run with slightly different numbers (974,495 IOPS at qd=128).
- Not tokio-uring: this is the raw ring crate driven by hand-written submission code.

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-05</summary>

> sync pread (1 thread)     28,038      109 MiB/s     1.0×
>
> — [nazquadri.com/blog/the-layer-below/io-uring/](https://nazquadri.com/blog/the-layer-below/io-uring/)

> io_uring qd=1             31,767      124 MiB/s     1.1×
>
> — [nazquadri.com/blog/the-layer-below/io-uring/](https://nazquadri.com/blog/the-layer-below/io-uring/)

> io_uring qd=128          981,026    3,832 MiB/s    35.0× threaded pread (24 thr)  561,783    2,195 MiB/s    20.0×
>
> — [nazquadri.com/blog/the-layer-below/io-uring/](https://nazquadri.com/blog/the-layer-below/io-uring/)

> It beats 24-thread pread() by 75%.
>
> — [nazquadri.com/blog/the-layer-below/io-uring/](https://nazquadri.com/blog/the-layer-below/io-uring/)

> Cold cache (echo 3 > /proc/sys/vm/drop_caches), 100K reads:
>
> — [nazquadri.com/blog/the-layer-below/io-uring/](https://nazquadri.com/blog/the-layer-below/io-uring/)

> random offsets across a 10GB working set on ext4.
>
> — [nazquadri.com/blog/the-layer-below/io-uring/](https://nazquadri.com/blog/the-layer-below/io-uring/)

> ~1GB total data, warm cache, NVMe:
>
> — [nazquadri.com/blog/the-layer-below/io-uring/](https://nazquadri.com/blog/the-layer-below/io-uring/)

> Sync        Threaded       Tokio        io_uring 10 × 100MB         10.5 GB/s   45.8 GB/s     27.6 GB/s     8.1 GB/s
>
> — [nazquadri.com/blog/the-layer-below/io-uring/](https://nazquadri.com/blog/the-layer-below/io-uring/)

> 1000 × 1MB          9.1 GB/s   54.0 GB/s     12.5 GB/s     6.7 GB/s 5000 × 200KB        8.3 GB/s   49.8 GB/s      4.3 GB/s     6.2 GB/s
>
> — [nazquadri.com/blog/the-layer-below/io-uring/](https://nazquadri.com/blog/the-layer-below/io-uring/)

> 50000 × 10KB        3.9 GB/s   21.1 GB/s      1.1 GB/s     2.7 GB/s
>
> — [nazquadri.com/blog/the-layer-below/io-uring/](https://nazquadri.com/blog/the-layer-below/io-uring/)

> io_uring loses to sync at every single row.
>
> — [nazquadri.com/blog/the-layer-below/io-uring/](https://nazquadri.com/blog/the-layer-below/io-uring/)

> Without that step, IOPOLL silently falls back to interrupt mode and the IOPS numbers drop by an order of magnitude.
>
> — [nazquadri.com/blog/the-layer-below/io-uring/](https://nazquadri.com/blog/the-layer-below/io-uring/)

> | **io_uring qd=128** | **974,495** | **3,807 MiB/s** | **34.3×** |
>
> — [github.com/nazq/io-uring-bench/blob/2d859dac084c04a5b330b52175e95b5…](https://github.com/nazq/io-uring-bench/blob/2d859dac084c04a5b330b52175e95b556edea322/README.md)

> io-uring = "0.7" tokio = { version = "1", features = ["full"] }
>
> — [github.com/nazq/io-uring-bench/blob/2d859dac084c04a5b330b52175e95b5…](https://github.com/nazq/io-uring-bench/blob/2d859dac084c04a5b330b52175e95b556edea322/Cargo.toml)

> [profile.release] lto = true codegen-units = 1
>
> — [github.com/nazq/io-uring-bench/blob/2d859dac084c04a5b330b52175e95b5…](https://github.com/nazq/io-uring-bench/blob/2d859dac084c04a5b330b52175e95b556edea322/Cargo.toml)

> /// Tokio multi-thread runtime, one task per file. Uses `tokio::fs`, /// which on Linux is just blocking `read()` dispatched to a worker pool
>
> — [github.com/nazq/io-uring-bench/blob/2d859dac084c04a5b330b52175e95b5…](https://github.com/nazq/io-uring-bench/blob/2d859dac084c04a5b330b52175e95b556edea322/src/buffered.rs)

</details>
