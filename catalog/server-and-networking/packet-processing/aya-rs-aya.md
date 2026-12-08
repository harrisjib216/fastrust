# Aya (pure-Rust eBPF library)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Packet parsing, capture and eBPF](README.md)</sub>

**Tier B** (independent measurement) · ❌ Doesn't hold up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Pure-Rust eBPF library with no libbpf or C toolchain; an independent study found it at parity with libbpf at best, not faster.

| | |
|---|---|
| **Beats** | libbpf 1.5.0 (C user space and C kernel programs, epoll-based ring-buffer polling), running the same three eBPF tracing tools; bpftrace, BCC and ebpf-go were measured alongside |
| **Claimed result** | Machado et al., FIO with four processes doing 4 KiB sequential I/O while each tool traces it, mean of three runs. Write-only workload, FIO throughput in MiB/s (vanilla, no eBPF: 412.53): rw-tracer libbpf 417.33, AyaSync 391.67, AyaAsync 400.67; rw-tracer-all libbpf 317.00, AyaSync 283.67, AyaAsync 320.67. CPU % (vanilla 7.02): rw-tracer libbpf 12.92, AyaSync 25.54, AyaAsync 13.68; rw-tracer-all 21.95, 21.65, 22.19. Events captured: rw-tracer libbpf 99.02%, AyaSync 96.66%, AyaAsync 96.48%; rw-tracer-all 3.26%, 3.94%, 3.51%. Memory MiB on rw-tracer: libbpf 400.55, AyaSync 418.51, AyaAsync 414.75. Read-only workload: rw-tracer events 100.00% libbpf vs 97.54% and 97.78% for Aya, CPU 43.01% vs 48.31% and 47.22%. Mixed workload rw-tracer-all throughput: libbpf 327.67, AyaSync 338.33, AyaAsync 311.33. AyaAsync vs libbpf on write-only throughput is 0.96x (rw-tracer) and 1.01x (rw-tracer-all); AyaSync is 0.94x and 0.89x and uses 1.98x libbpf's CPU on rw-tracer (derived from page data) |
| **Workload** | Three eBPF tools written once per library and kept functionally equivalent: syscount (counts syscalls in a hash map, little kernel-to-user traffic), rw-tracer (kprobes on vfs_read/vfs_write, each ≈156-byte event sent to user space through a 256 KiB ring buffer polled every 100 ms) and rw-tracer-all (the same plus up to 4 KiB of the I/O buffer, ≈4.2 KiB per event). User space writes the events to a file. Each traces FIO running four processes that read, write or mix 32 GiB each in 4 KiB sequential blocks on an NVMe SSD; the study reports FIO runtime, throughput and latency, events captured and lost, CPU, memory and RAPL energy. AyaSync busy-polls the ring buffer from a synchronous loop; AyaAsync uses Aya's AsyncFd support on Tokio, as libbpf, BCC and ebpf-go use epoll. |
| **Metric** | throughput, CPU, memory and events captured |
| **Hardware** | Per the paper: five identical servers, Intel Core i5-9500 @ 3.00 GHz (6 cores), 16 GiB RAM, a SATA HDD for logs and an NVMe SSD for FIO; monitoring pinned to core 0, FIO and the tools to cores 1-5 |
| **OS** | Ubuntu 24.04, kernel 6.8.0-58-generic |
| **Toolchain** | Aya 0.13.1 (aya-ebpf 0.1.1), Rust user space built with cargo build --release (rustc version not stated); libbpf 1.5.0 with C user space built by the libbpf-bootstrap-style Makefile (CFLAGS -g -Wall, no -O flag); bpftrace 0.22.1, BCC 0.33, ebpf-go 0.17.3 |
| **Measured** | 2025-07 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux only (eBPF needs a Linux kernel with BPF support; BTF for compile-once-run-everywhere). MSRV 1.98.0 |
| **Install** | cargo add aya for user space; eBPF programs written in Rust use the aya-ebpf crate and are linked with the bpf-linker tool |
| **Links** | [repository](https://github.com/aya-rs/aya) · [documentation](https://docs.rs/aya) · [benchmark](https://github.com/dsrhaslab/ebpf-lib-eval/blob/7a3e1f21e4481863bbbb5540012d452ff76fcba5/docs/results.md) |

## Verdict

Aya makes no runtime speed claim of its own (its pitch is no C toolchain and fast builds), and the one published comparison with libbpf, an independent study, finds it no faster. With Tokio and epoll (AyaAsync) it is at parity: 0.96x and 1.01x libbpf's FIO write throughput under the two event-streaming tools, 1.06x its CPU on rw-tracer and a few points fewer events captured; the synchronous busy-polling variant (AyaSync) used 1.98x libbpf's CPU on rw-tracer and left 0.89x its throughput under rw-tracer-all (derived from page data). Under the write-only workload both Aya variants also used about 14 to 18 MiB more memory than libbpf.

**Why tier B:** An academic study (INESC TEC, U. Minho, IST Lisbon; eBPF '25 workshop) independent of both Aya and libbpf, with the tool code, run scripts and full result tables public and the OS, kernel and library versions stated; the hardware is given only in the paper's PDF and the Rust toolchain is not stated. Three runs per configuration on five identical servers.

## Use it when

- You want eBPF programs and their loader in Rust with no C toolchain or libbpf build, and can accept libbpf-level, not better, overhead
- Your user space is already async on Tokio: the AsyncFd variant tracked libbpf within a few percent on throughput and CPU in the study

## Skip it when

- You expect lower tracing overhead than libbpf: no published measurement shows it
- You need synchronous ring-buffer consumption without Tokio: in the study the hand-written busy-poll loop that Aya 0.13 required doubled CPU use on rw-tracer under the write workload
- Maximum event capture matters on small, frequent events: libbpf captured 99.02% to 100% of rw-tracer events against about 95% to 98% for Aya

## How it is fast

Aya does not claim to be faster at run time. It reimplements the loader, BTF relocation and map access in Rust over raw syscalls instead of linking libbpf, and its kernel-side programs can be written in Rust; its eBPF programs fill the same kernel ring buffer with reserve/commit, as libbpf's do. The cost of an eBPF tracer is dominated by the kernel probes and by how fast user space drains the ring buffer, so the user-space library mostly matters through its polling strategy: Aya's documented path is epoll through Tokio's AsyncFd, and a hand-rolled synchronous busy-poll costs much more CPU.

## What it costs

- No libbpf, generated C headers or C toolchain needed, and with musl a single self-contained binary; kernel-side programs in Rust need the bpf-linker tool instead of clang
- Efficient ring-buffer polling is tied to an async runtime (Tokio or async-std)

## Problems with the evidence

- The study measured storage I/O tracing (kprobes and a ring buffer), not packet processing; for XDP or TC programs that do their work in the kernel, the authors note the user-space library may matter much less
- Aya 0.13.1 was tested; the crate is now at 0.16.0, and libbpf has also moved since 1.5.0
- The C user space for libbpf was built with the Makefile's CFLAGS of -g -Wall and no optimization level, while the Rust tools were built with --release; this tilts the comparison towards Aya, not against it
- Three runs per point, with standard deviations of 15 to 31 MiB/s on write-only throughput, so the gaps between libbpf and AyaAsync there are within the noise
- AyaSync's busy-poll loop was written by the study's authors because Aya offered no synchronous epoll path; it measures that loop as much as the library
- No published comparison between Aya and libbpf-rs, the Rust bindings to libbpf, was found

## Evidence

<details>
<summary>20 quotes from the sources, checked 2026-12-08</summary>

> The project compares five eBPF libraries across three tools and three I/O workloads using the FIO benchmark:
>
> — [github.com/dsrhaslab/ebpf-lib-eval/blob/7a3e1f21e4481863bbbb5540012…](https://github.com/dsrhaslab/ebpf-lib-eval/blob/7a3e1f21e4481863bbbb5540012d452ff76fcba5/README.md)

> | **rw-tracer**     | Traces `read()` and `write()` system calls at the VFS layer         | Captures per-call information such as timestamps, arguments (excluding buffers), and return values; ≈156 bytes per event. |
>
> — [github.com/dsrhaslab/ebpf-lib-eval/blob/7a3e1f21e4481863bbbb5540012…](https://github.com/dsrhaslab/ebpf-lib-eval/blob/7a3e1f21e4481863bbbb5540012d452ff76fcba5/README.md)

> | **rw-tracer-all** | Traces `read()` and `write()` calls and captures part of the buffer | Includes up to 4 KiB of I/O buffer data per event; generates large, high-volume event streams (≈4.2 KiB/event).           |
>
> — [github.com/dsrhaslab/ebpf-lib-eval/blob/7a3e1f21e4481863bbbb5540012…](https://github.com/dsrhaslab/ebpf-lib-eval/blob/7a3e1f21e4481863bbbb5540012d452ff76fcba5/README.md)

> `*` AyaSync uses a custom polling loop because the Aya library does not provide synchronous polling support out of the box. Only asynchronous polling is officially supported via AsyncFd and the Tokio runtime.
>
> — [github.com/dsrhaslab/ebpf-lib-eval/blob/7a3e1f21e4481863bbbb5540012…](https://github.com/dsrhaslab/ebpf-lib-eval/blob/7a3e1f21e4481863bbbb5540012d452ff76fcba5/README.md)

> | Vanilla  | 412.53 ± 24.71 | 412.53 ± 24.71 | 412.53 ± 24.71 |
>
> — [github.com/dsrhaslab/ebpf-lib-eval/blob/7a3e1f21e4481863bbbb5540012…](https://github.com/dsrhaslab/ebpf-lib-eval/blob/7a3e1f21e4481863bbbb5540012d452ff76fcba5/docs/results.md)

> | libbpf   | 422.00 ± 15.87 | 417.33 ± 10.21 | 317.00 ± 15.62 | | ebpf-go  | 407.00 ± 23.90 | 399.00 ± 19.08 | 353.67 ± 32.87 | | AyaSync  | 433.33 ± 6.35  | 391.67 ± 16.20 | 283.67 ± 30.92 | | AyaAsync | –              | 400.67 ± 26.86 | 320.67 ± 20.13 |
>
> — [github.com/dsrhaslab/ebpf-lib-eval/blob/7a3e1f21e4481863bbbb5540012…](https://github.com/dsrhaslab/ebpf-lib-eval/blob/7a3e1f21e4481863bbbb5540012d452ff76fcba5/docs/results.md)

> | Vanilla   | 7.02 ± 0.50  | 7.02 ± 0.50   | 7.02 ± 0.50    |
>
> — [github.com/dsrhaslab/ebpf-lib-eval/blob/7a3e1f21e4481863bbbb5540012…](https://github.com/dsrhaslab/ebpf-lib-eval/blob/7a3e1f21e4481863bbbb5540012d452ff76fcba5/docs/results.md)

> | libbpf    | 7.49 ± 0.14  | 12.92 ± 0.24  | 21.95 ± 0.77   | | ebpf-go   | 7.30 ± 0.09  | 18.50 ± 0.95  | 23.57 ± 0.33   | | AyaSync   | 7.49 ± 0.14  | 25.54 ± 0.47  | 21.65 ± 0.76   | | AyaAsync  | —            | 13.68 ± 1.15  | 22.19 ± 0.60   |
>
> — [github.com/dsrhaslab/ebpf-lib-eval/blob/7a3e1f21e4481863bbbb5540012…](https://github.com/dsrhaslab/ebpf-lib-eval/blob/7a3e1f21e4481863bbbb5540012d452ff76fcba5/docs/results.md)

> | libbpf   | 99.02 ± 0.05 (\~33.2M) | 3.26 ± 0.15 (\~1.1M)   | | ebpf-go  | 94.12 ± 0.27 (\~31.6M) | 0.14 ± 0.01 (\~47.0K)  | | AyaSync  | 96.66 ± 0.32 (\~32.4M) | 3.94 ± 0.38 (\~1.3M)   | | AyaAsync | 96.48 ± 0.16 (\~32.4M) | 3.51 ± 0.20 (\~1.2M)   |
>
> — [github.com/dsrhaslab/ebpf-lib-eval/blob/7a3e1f21e4481863bbbb5540012…](https://github.com/dsrhaslab/ebpf-lib-eval/blob/7a3e1f21e4481863bbbb5540012d452ff76fcba5/docs/results.md)

> | libbpf   | 100.00 ± 0.00 (~33.6M) | 0.66 ± 0.00 (~221.5K) | | ebpf-go  | 36.95 ± 0.34 (~12.4M)  | 0.03 ± 0.00 (~10.1K)  | | AyaSync  | 97.54 ± 0.62 (~32.7M)  | 0.72 ± 0.01 (~241.6K) | | AyaAsync | 97.78 ± 0.12 (~32.8M)  | 0.72 ± 0.01 (~241.6K) |
>
> — [github.com/dsrhaslab/ebpf-lib-eval/blob/7a3e1f21e4481863bbbb5540012…](https://github.com/dsrhaslab/ebpf-lib-eval/blob/7a3e1f21e4481863bbbb5540012d452ff76fcba5/docs/results.md)

> | libbpf   | 25.63 ± 0.18 | 43.01 ± 0.13 | 45.26 ± 0.50  | | ebpf-go  | 25.99 ± 0.15 | 47.28 ± 0.21 | 45.86 ± 0.40  | | AyaSync  | 26.41 ± 0.23 | 48.31 ± 0.11 | 46.74 ± 0.13  | | AyaAsync | —            | 47.22 ± 0.42 | 46.58 ± 0.09  |
>
> — [github.com/dsrhaslab/ebpf-lib-eval/blob/7a3e1f21e4481863bbbb5540012…](https://github.com/dsrhaslab/ebpf-lib-eval/blob/7a3e1f21e4481863bbbb5540012d452ff76fcba5/docs/results.md)

> | libbpf   | 394.59 ± 1.41  | 400.55 ± 1.27  | 397.72 ± 1.96  | | ebpf-go  | 427.94 ± 0.89  | 480.90 ± 1.60  | 469.77 ± 4.73  | | AyaSync  | 412.14 ± 2.52  | 418.51 ± 3.98  | 415.84 ± 0.63  | | AyaAsync | —              | 414.75 ± 1.96  | 413.80 ± 2.56  |
>
> — [github.com/dsrhaslab/ebpf-lib-eval/blob/7a3e1f21e4481863bbbb5540012…](https://github.com/dsrhaslab/ebpf-lib-eval/blob/7a3e1f21e4481863bbbb5540012d452ff76fcba5/docs/results.md)

> | libbpf   | 374.67 ± 2.31  | 374.33 ± 2.08  | 361.67 ± 2.31  | 361.33 ± 2.08  | 327.67 ± 16.07     | 327.67 ± 16.07     | | ebpf-go  | 366.00 ± 10.44 | 365.67 ± 10.21 | 327.67 ± 35.08 | 327.33 ± 34.56 | 372.33 ± 2.08      | 372.33 ± 2.08      | | AyaSync  | 374.67 ± 0.58  | 374.67 ± 0.58  | 362.00 ± 0.00  | 362.00 ± 0.00  | 338.33 ± 3.51      | 337.67 ± 4.04      | | AyaAsync | –              | –…
>
> — [github.com/dsrhaslab/ebpf-lib-eval/blob/7a3e1f21e4481863bbbb5540012…](https://github.com/dsrhaslab/ebpf-lib-eval/blob/7a3e1f21e4481863bbbb5540012d452ff76fcba5/docs/results.md)

> The project has been tested on a Linux server with Ubuntu 24.04 OS and kernel version 6.8.0-58-generic.
>
> — [github.com/dsrhaslab/ebpf-lib-eval/blob/7a3e1f21e4481863bbbb5540012…](https://github.com/dsrhaslab/ebpf-lib-eval/blob/7a3e1f21e4481863bbbb5540012d452ff76fcba5/docs/install.md)

>   - [Aya](https://github.com/aya-rs/aya) (v0.13.1)
>
> — [github.com/dsrhaslab/ebpf-lib-eval/blob/7a3e1f21e4481863bbbb5540012…](https://github.com/dsrhaslab/ebpf-lib-eval/blob/7a3e1f21e4481863bbbb5540012d452ff76fcba5/docs/install.md)

>   - [libbpf](https://github.com/libbpf/libbpf) (v1.5.0)
>
> — [github.com/dsrhaslab/ebpf-lib-eval/blob/7a3e1f21e4481863bbbb5540012…](https://github.com/dsrhaslab/ebpf-lib-eval/blob/7a3e1f21e4481863bbbb5540012d452ff76fcba5/docs/install.md)

> CFLAGS := -g -Wall
>
> — [github.com/dsrhaslab/ebpf-lib-eval/blob/7a3e1f21e4481863bbbb5540012…](https://github.com/dsrhaslab/ebpf-lib-eval/blob/7a3e1f21e4481863bbbb5540012d452ff76fcba5/src/rw-tracer/Makefile)

> cargo build --release
>
> — [github.com/dsrhaslab/ebpf-lib-eval/blob/7a3e1f21e4481863bbbb5540012…](https://github.com/dsrhaslab/ebpf-lib-eval/blob/7a3e1f21e4481863bbbb5540012d452ff76fcba5/scripts/compile_ebpf.sh)

> Aya is an eBPF library built with a focus on operability and developer experience. It does not rely on [libbpf] nor [bcc] - it's built from the ground up purely in Rust, using only the [libc] crate to execute syscalls.
>
> — [github.com/aya-rs/aya/blob/abd4e15c9597970c66bfc82766c78f41da3760f1…](https://github.com/aya-rs/aya/blob/abd4e15c9597970c66bfc82766c78f41da3760f1/README.md)

> * Easy to deploy and fast to build: aya doesn't require a kernel build or   compiled headers, and not even a C toolchain; a release build completes in a matter   of seconds.
>
> — [github.com/aya-rs/aya/blob/abd4e15c9597970c66bfc82766c78f41da3760f1…](https://github.com/aya-rs/aya/blob/abd4e15c9597970c66bfc82766c78f41da3760f1/README.md)

</details>
