# Sandlock (unprivileged Landlock and seccomp process sandbox)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Virtual machine monitors and container runtimes](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Rootless process sandbox built on Landlock and seccomp; its README reports 7 ms startup against Docker's 307 ms and near-bare-metal Redis throughput, from an unspecified workstation.

| | |
|---|---|
| **Beats** | Docker (runc) containers for isolating a single process |
| **Claimed result** | /bin/echo startup 7 ms vs 307 ms under Docker (bare metal 2 ms; '44x faster than Docker'); Redis SET 80K vs 52K rps and GET 77K vs 53K rps (bare metal 82K and 79K); Redis p99 0.6 ms vs 1.5 ms |
| **Workload** | Starting /bin/echo, and redis-benchmark SET/GET with 100K operations against a Redis server run bare, under Sandlock and under Docker |
| **Metric** | startup latency (ms), throughput (requests/s), p99 latency |
| **Hardware** | "a typical Linux workstation" (not specified) |
| **OS** | Linux (6.12+ required for Landlock ABI v6) |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux 6.12+ only; Rust CLI plus Python and Go SDKs |
| **Install** | git clone https://github.com/multikernel/sandlock && cd sandlock && cargo install --path crates/sandlock-cli |
| **Links** | [repository](https://github.com/multikernel/sandlock) · [documentation](https://github.com/multikernel/sandlock#readme) · [benchmark](https://github.com/multikernel/sandlock/blob/6cbc1bc0f0d38d12c90a83de2324a09e2d2f45e4/README.md) |

## Verdict

The README's table shows /bin/echo starting in 7 ms under Sandlock against 307 ms under Docker ('44x faster'), and Redis at 97.1% of bare-metal throughput against Docker's roughly 64%. That a Landlock/seccomp wrapper around a host process starts faster than creating a Docker container through the daemon is expected, but the comparison is of different isolation levels (no namespaces, cgroups or image), the machine is only 'a typical Linux workstation', and no script, run count or Docker configuration is given.

**Why tier D:** First-party table with no hardware, kernel, Docker version, run counts or published harness.

## Use it when

- You need to confine untrusted scripts or agent-generated code without root, images or a container daemon
- Start-up latency per sandboxed command matters, for example many short tool invocations

## Skip it when

- You need container-grade isolation (separate PID and network namespaces, cgroup limits enforced by the kernel, separate images)
- Your hosts run Linux kernels older than 6.12

## How it is fast

No image, container runtime, daemon round-trip, namespaces or cgroups: the process runs on the host kernel and is confined by Landlock rules and seccomp-bpf filters, with seccomp user notification handling only the syscalls that need mediation.

## What it costs

- Isolation relies on Landlock and seccomp policy correctness rather than namespaces
- Seccomp user notification adds per-syscall overhead to mediated calls

## Problems with the evidence

- Unspecified hardware and methodology; no benchmark script in the repository
- Docker startup includes daemon and container creation costs that a host-process sandbox does not pay, so the 44x compares different isolation models
- Docker's Redis numbers depend heavily on its network mode (bridge NAT vs host networking), which is not stated

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> Benchmarked on a typical Linux workstation:
>
> — [github.com/multikernel/sandlock/blob/6cbc1bc0f0d38d12c90a83de2324a0…](https://github.com/multikernel/sandlock/blob/6cbc1bc0f0d38d12c90a83de2324a09e2d2f45e4/README.md)

> | `/bin/echo` startup | 2 ms | 7 ms | 307 ms | 5 ms (44x faster than Docker) | | Redis SET (100K ops) | 82K rps | 80K rps | 52K rps | 97.1% of bare metal | | Redis GET (100K ops) | 79K rps | 77K rps | 53K rps | 97.1% of bare metal | | Redis p99 latency | 0.5 ms | 0.6 ms | 1.5 ms | ~2.5x lower than Docker |
>
> — [github.com/multikernel/sandlock/blob/6cbc1bc0f0d38d12c90a83de2324a0…](https://github.com/multikernel/sandlock/blob/6cbc1bc0f0d38d12c90a83de2324a09e2d2f45e4/README.md)

> No root, no cgroups, no containers.
>
> — [github.com/multikernel/sandlock/blob/6cbc1bc0f0d38d12c90a83de2324a0…](https://github.com/multikernel/sandlock/blob/6cbc1bc0f0d38d12c90a83de2324a09e2d2f45e4/README.md)

> - **Linux 6.12+** (Landlock ABI v6), **Rust 1.70+** (to build)
>
> — [github.com/multikernel/sandlock/blob/6cbc1bc0f0d38d12c90a83de2324a0…](https://github.com/multikernel/sandlock/blob/6cbc1bc0f0d38d12c90a83de2324a09e2d2f45e4/README.md)

</details>
