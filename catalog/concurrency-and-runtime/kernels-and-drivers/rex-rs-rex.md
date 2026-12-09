# Rex (safe Rust kernel extensions in place of eBPF)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Operating-system kernels and drivers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `GPL-2.0` · 🟢 active

> Kernel extensions in safe Rust instead of verifier-checked eBPF; in its paper performance is on par with eBPF (1.98M vs 1.92M RPS), not a speedup.

| | |
|---|---|
| **Beats** | eBPF programs loaded through the in-kernel verifier and JIT (Linux 6.11), including the published BMC memcached cache written in eBPF |
| **Claimed result** | BMC memcached cache on 8 cores: Rex-BMC 1.98M RPS vs eBPF-BMC 1.92M (5.43x vs 5.26x over plain memcached at 365k RPS). Recursive calls: Rex roughly 3x faster than eBPF tail calls. Microbenchmarks: empty program 42.6 vs 42.1 ns; spinlock 183.1 vs 130.4 ns (Rex slower); map lookup 2-4 ns slower than non-inlined eBPF |
| **Workload** | Memcached with a kernel-side cache (BMC) at the XDP/TC hooks, 1-8 server cores, UDP clients from a second machine; microbenchmarks of empty-program runtime, spinlocks, recursion and map lookups. |
| **Metric** | throughput (requests per second) and per-operation time (ns) |
| **Hardware** | Server: AMD EPYC 7551P 32-core, 112 GB, SMT and Turbo off; client: AMD Ryzen 9 9950X, 96 GB; Mellanox ConnectX-3 Pro 40GbE back to back |
| **OS** | Linux 6.11.0 (custom Rex kernel on the server) |
| **Measured** | 2025 |
| **Last commit** | 2026-09-01 |
| **Platforms** | Linux x86-64 with the Rex-patched kernel (built from the repository's submodule) |
| **Install** | Build the Rex kernel and toolchain from the repository (meson); Nix flake provided |
| **Links** | [repository](https://github.com/rex-rs/rex) · [benchmark](https://arxiv.org/html/2502.18832v2) |

## Verdict

Rex's case is usability, not speed, and the paper's numbers show parity rather than a speedup. The memcached cache rewritten in Rex reaches 1.98M requests per second on 8 cores against 1.92M for the eBPF version (about 3%, derived from page data). Recursive calls are about 3x faster than eBPF tail calls, but primitives can be slower: a spinlock acquire/release takes 183.1 ns against 130.4 ns in eBPF, and map lookups add 2-4 ns of wrapper cost because Rex cannot inline helpers. It also needs a custom kernel. Read it as 'eBPF-class performance without the verifier', not as a faster eBPF.

**Why tier C:** First-party (the Rex authors). The paper states both machines, NICs and kernel versions, and the code is public, but not the Rust toolchain or build flags.

## Use it when

- Kernel extensions that the eBPF verifier rejects or that need large, recursive or complex logic
- You can run a custom kernel and want eBPF-level performance with Rust ergonomics

## Skip it when

- You need to run on stock distribution kernels: eBPF (with Aya or libbpf) works there
- Hot paths dominated by map lookups or locks, where Rex measured slightly slower

## How it is fast

Extensions are compiled by rustc/LLVM to native code rather than eBPF bytecode plus an in-kernel JIT, and use ordinary function calls and recursion instead of tail calls and maps for state; safety comes from the Rust type system plus a small runtime for stack checks, exceptions and termination.

## What it costs

- Safety rests on rustc and Rex's runtime rather than an in-kernel verifier
- No JIT-time helper inlining, so some helper calls cost more

## Problems with the evidence

- First-party benchmark
- The throughput gain over eBPF is about 3%, within what compiler differences produce
- Requires a modified Linux kernel

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> Rex extensions deliver comparable performance as eBPF extensions. Rex-BMC achieves a throughput of 1.98M requests per second (RPS) on 8 cores, which is slightly higher than eBPF-BMC (1.92M).
>
> — [arxiv.org/html/2502.18832v2](https://arxiv.org/html/2502.18832v2)

> With 8 cores, eBPF-BMC and Rex-BMC achieve a throughput of 1.92M and 1.98M, and a performance benefit of 5.26x and 5.43x, respectively.
>
> — [arxiv.org/html/2502.18832v2](https://arxiv.org/html/2502.18832v2)

> achieving only 37k RPS on a single core and 365k RPS on 8 cores.
>
> — [arxiv.org/html/2502.18832v2](https://arxiv.org/html/2502.18832v2)

> Rex is roughly 3x faster than eBPF.
>
> — [arxiv.org/html/2502.18832v2](https://arxiv.org/html/2502.18832v2)

> Extension Empty prog runtime Spinlock runtime eBPF 42.1 ± \pm 4.1 ns 130.4 ± \pm 20.3 ns Rex 42.6 ± \pm 5.8 ns 183.1 ± \pm 27.5 ns
>
> — [arxiv.org/html/2502.18832v2](https://arxiv.org/html/2502.18832v2)

> An additional slowdown of 2 n ​ s ns –4 n ​ s ns is present in Rex over non-inlined eBPF, due to the wrapping code.
>
> — [arxiv.org/html/2502.18832v2](https://arxiv.org/html/2502.18832v2)

> The server machine runs the Rex custom kernel based on Linux v6.11.0 on an AMD EPYC 7551P 32-Core processor with 112 GB memory without SMT and Turbo. The client machine runs a vanilla v6.11.0 Linux kernel on an AMD Ryzen 9 9950X processor with 96 GB memory.
>
> — [arxiv.org/html/2502.18832v2](https://arxiv.org/html/2502.18832v2)

> Rex is a safe and usable kernel extension framework that allows loading and executing Rust kernel extension programs in the place of eBPF.
>
> — [github.com/rex-rs/rex/blob/9188a85bc40b54c98d661d512648f9efa1310f2b…](https://github.com/rex-rs/rex/blob/9188a85bc40b54c98d661d512648f9efa1310f2b/README.md)

</details>
