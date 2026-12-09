# Clone (KVM VMM with copy-on-write VM fork)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Virtual machine monitors and container runtimes](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> A 25K-line Rust KVM VMM that forks warm template VMs in under 20 ms with shared copy-on-write memory; its speed comparisons cite other VMMs' docs, and Firecracker's snapshot restore is as fast.

| | |
|---|---|
| **Beats** | QEMU/KVM, with Firecracker and Cloud Hypervisor as the lightweight VMMs; their figures are cited from documentation, not measured |
| **Claimed result** | Clone measured: CoW fork <20ms (Alpine), ~160ms (4GB Ubuntu with networking); cold boot (distro kernel) 2,217ms best, 2,338ms average of 5; VMM boot overhead 8.8ms; migration downtime 23ms (256MB idle VM). Cited, not measured: Firecracker snapshot restore ~5-10ms, Firecracker minimal-kernel boot <=125ms, Cloud Hypervisor <100ms, QEMU cold boot 5-20s (full PC machine type), QEMU migration downtime 50-300ms. Memory: 512MB VM at 126MB RSS; 3 forked Alpine VMs 13MB total; 10x 512MB idle VMs ~200MB vs ~5GB for Firecracker |
| **Workload** | Booting and forking Linux guests (Alpine/busybox and a 4 GB Ubuntu template with tools preloaded), live-migrating a 256 MB idle VM over loopback, and measuring host RSS of idle and forked VMs. |
| **Metric** | time (boot, fork, migration downtime) and memory |
| **Hardware** | OVH bare-metal Intel Xeon (model not stated) |
| **OS** | Ubuntu 22.04, kernel 6.5 |
| **Measured** | 2026 |
| **Last commit** | 2026-06-04 |
| **Platforms** | Linux hosts with KVM (x86-64) |
| **Install** | Build from source with cargo (single binary) |
| **Links** | [repository](https://github.com/unixshells/clone) · [benchmark](https://github.com/unixshells/clone/blob/a9525154846e709bd46a7aeb64ceb1fb43547ee2/docs/SPEC.md) |

## Verdict

Clone's own measurements (fork from a warm template in under 20 ms, a 2,217 ms best cold boot with a distro kernel, 23 ms migration downtime) are set beside other VMMs' figures quoted from their documentation, not run on the same machine. By its own table, Firecracker's snapshot restore (~5-10ms) is as fast or faster than Clone's fork, distro-kernel cold boots converge at ~2-3s for every VMM, and QEMU reaches similar migration downtime in similar conditions; the real differentiator is memory density from copy-on-write forks, overcommit and KSM, not speed.

**Why tier D:** First-party numbers for Clone on loosely described hardware, compared with competitor figures cited from documentation and blog posts rather than measured side by side.

## Use it when

- Many mostly idle, isolated Linux sandboxes (shell hosting, agent sandboxes, CI) where memory per VM is the cost
- Workloads that can start from a pre-warmed template instead of booting

## Skip it when

- You need the fastest restore of a single VM: Firecracker's snapshot restore is cited at ~5-10ms
- You need a mature, audited VMM with a large deployment base (Firecracker, Cloud Hypervisor, QEMU)

## How it is fast

A template VM is booted once and snapshotted; forks map its memory MAP_PRIVATE, so a new VM starts from a running guest without kernel boot and shares every page until it writes. Overcommit (MAP_NORESERVE), KSM merging and a balloon with hysteresis then keep idle VMs' resident memory low.

## What it costs

- Copy-on-write sharing and KSM between tenants raise side-channel considerations that per-VM memory avoids
- Overcommitted hosts can run out of memory if many forks dirty their pages at once

## Problems with the evidence

- Competitor numbers are cited from documentation and posts, not measured on the same host
- The migration downtime is a best case: a 256 MB idle VM over loopback; the spec notes QEMU achieves similar numbers in similar conditions
- The SPEC's text gives 19ms downtime while its table gives 23ms
- Hardware is described only as OVH bare-metal Intel Xeon

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-08</summary>

> All Clone numbers are measured on real hardware (OVH bare-metal, Intel Xeon, Ubuntu 22.04, kernel 6.5). Other VMM numbers are from official documentation and published benchmarks, cited inline.
>
> — [github.com/unixshells/clone/blob/a9525154846e709bd46a7aeb64ceb1fb43…](https://github.com/unixshells/clone/blob/a9525154846e709bd46a7aeb64ceb1fb43547ee2/docs/SPEC.md)

> | **Cold boot (minimal kernel)** | — | **<=125ms** ^1 | **<100ms** ^2 | 500ms-2s | 5-20s | | **Cold boot (distro kernel)** | **2,217ms** (best), **2,338ms** (avg/5) | ~2-3s ^3 | ~2s | ~2s | 5-20s | | **CoW fork / snapshot restore** | **<20ms** | ~5-10ms ^4 | stop+resume | stop+resume | stop+resume | | **VMM boot overhead** | **8.8ms**
>
> — [github.com/unixshells/clone/blob/a9525154846e709bd46a7aeb64ceb1fb43…](https://github.com/unixshells/clone/blob/a9525154846e709bd46a7aeb64ceb1fb43547ee2/docs/SPEC.md)

> With standard distro kernels (systemd, full module set), all VMMs converge to ~2-3s — the bottleneck is kernel init, not the VMM.
>
> — [github.com/unixshells/clone/blob/a9525154846e709bd46a7aeb64ceb1fb43…](https://github.com/unixshells/clone/blob/a9525154846e709bd46a7aeb64ceb1fb43547ee2/docs/SPEC.md)

> | **Downtime (256MB idle VM)** | **23ms** (measured) | N/A | not published | 50-300ms ^5 |
>
> — [github.com/unixshells/clone/blob/a9525154846e709bd46a7aeb64ceb1fb43…](https://github.com/unixshells/clone/blob/a9525154846e709bd46a7aeb64ceb1fb43547ee2/docs/SPEC.md)

> **Note:** Clone's 19ms downtime was measured on a 256MB idle VM over loopback. This is a best-case scenario — downtime increases with dirty page rate and memory size. QEMU achieves similar numbers in similar conditions.
>
> — [github.com/unixshells/clone/blob/a9525154846e709bd46a7aeb64ceb1fb43…](https://github.com/unixshells/clone/blob/a9525154846e709bd46a7aeb64ceb1fb43547ee2/docs/SPEC.md)

> | **512MB VM actual RSS** | **126MB** (measured) | ~512MB (no overcommit) | variable | variable |
>
> — [github.com/unixshells/clone/blob/a9525154846e709bd46a7aeb64ceb1fb43…](https://github.com/unixshells/clone/blob/a9525154846e709bd46a7aeb64ceb1fb43547ee2/docs/SPEC.md)

> Firecracker snapshot restore (~5-10ms) is comparable speed but requires separate snapshot files per VM and doesn't share memory pages across clones.
>
> — [github.com/unixshells/clone/blob/a9525154846e709bd46a7aeb64ceb1fb43…](https://github.com/unixshells/clone/blob/a9525154846e709bd46a7aeb64ceb1fb43547ee2/docs/SPEC.md)

> | **Fork (4GB Ubuntu + net)** | **~160ms** (Shadow Clone) | N/A | N/A | N/A |
>
> — [github.com/unixshells/clone/blob/a9525154846e709bd46a7aeb64ceb1fb43…](https://github.com/unixshells/clone/blob/a9525154846e709bd46a7aeb64ceb1fb43547ee2/README.md)

> | **3 forked VMs RSS (Alpine)** | **13MB** | N/A | N/A | N/A | | **10x 512MB idle VMs** | **~200MB** | ~5GB | variable | variable |
>
> — [github.com/unixshells/clone/blob/a9525154846e709bd46a7aeb64ceb1fb43…](https://github.com/unixshells/clone/blob/a9525154846e709bd46a7aeb64ceb1fb43547ee2/README.md)

</details>
