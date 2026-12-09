# Kuasar (multi-sandbox container runtime for containerd's Sandbox API)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Virtual machine monitors and container runtimes](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Ships with Rust · `Rust` · `Apache-2.0` · 🟢 active

> containerd sandboxer that replaces per-pod shims with one resident process; in its 2023 benchmark microVM pods started in about a third to half the time of Kata 2.5.2.

| | |
|---|---|
| **Beats** | Kata Containers 2.5.2 with containerd-shim-kata-v2 (one shim process per pod), same Cloud Hypervisor and guest kernel |
| **Claimed result** | Serial pod startup: Kuasar 300~360 ms vs Kata 850~950 ms; 50 pods in parallel: 930~1050 ms vs 1600~1800 ms; README summary: startup speed 2x and management overhead reduced by 99%; memory: about 15 MB sandboxer PSS at 50 pods vs about 18 MB per pod for Kata |
| **Workload** | Starting ubuntu:latest pods with hostNetwork through CRI on Cloud Hypervisor microVMs, serially (500 runs) and 50 at a time in parallel; PSS of runtime management processes at 1 to 50 pods |
| **Metric** | end-to-end container startup time (CDF over 500 runs) and PSS of management processes |
| **OS** | CentOS 8 |
| **Toolchain** | containerd v1.7.0, Kata v2.5.2, Cloud Hypervisor v28.2, guest kernel 6.1.6 |
| **Measured** | 2023 |
| **Last commit** | 2026-12-04 |
| **Platforms** | Linux (Ubuntu 22.04, CentOS 8, openEuler 23.03 or newer); microVM sandboxes need a virtualization-enabled host |
| **Install** | git clone https://github.com/kuasar-io/kuasar && cd kuasar && make all && make install |
| **Links** | [repository](https://github.com/kuasar-io/kuasar) · [documentation](https://github.com/kuasar-io/kuasar#readme) · [benchmark](https://github.com/kuasar-io/kuasar/blob/4918e48050fa4c6b5fc97159bd6c7c6f7cbefbd2/tests/benchmark/Benchmark.md) |

## Verdict

The committed benchmark shows end-to-end CRI pod-plus-container startup of about 300-360 ms for Kuasar's VMM sandboxer against 850-950 ms for Kata in serial launches, 930-1050 ms against 1600-1800 ms for 50 in parallel, and about 15 MB total sandboxer PSS at 50 pods against about 18 MB per pod for Kata's shims. The scripts and CDF data are public, but the comparison is against Kata 2.5.2 and containerd 1.7.0 from early 2023, results are read off CDF charts, and no host hardware is given; Kata has since moved to 3.x, which also offers a Rust runtime (runtime-rs).

**Why tier C:** First-party; scripts, raw data and software versions are committed and 500 launches per group were measured, but host hardware is not stated, figures are ranges read from charts, and the baseline is stale.

## Use it when

- You run many microVM-isolated pods per node and shim start-up and per-pod memory overhead matter
- You want microVM, runc, Quark and WasmEdge sandboxes side by side under one containerd

## Skip it when

- You need a mainstream, widely deployed runtime: the full feature set needs Kuasar's own containerd build or an extra forwarding shim
- You compare against current Kata 3.x, which the published benchmark does not cover

## How it is fast

Built on containerd's Sandbox API: no pause containers and a single resident sandboxer process managing all sandboxes (a 1:N model) instead of one shim v2 process per pod, which removes per-pod process start-up and memory.

## What it costs

- One sandboxer process for all pods is a larger shared failure domain than per-pod shims

## Problems with the evidence

- Baseline is Kata 2.5.2 and containerd 1.7.0 (early 2023); Kata 3.x is not covered
- Numbers are ranges read off CDF charts; host CPU and memory are not given
- All pods used hostNetwork, so CNI setup cost is excluded

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> | Contained        | v1.7.0   | | Kata             | v2.5.2   | | Operation System | centOS 8 | | Cloud-Hypervisor | v28.2    | | Guest-kernel     | 6.1.6    |
>
> — [github.com/kuasar-io/kuasar/blob/4918e48050fa4c6b5fc97159bd6c7c6f7c…](https://github.com/kuasar-io/kuasar/blob/4918e48050fa4c6b5fc97159bd6c7c6f7cbefbd2/tests/benchmark/Benchmark.md)

> The boot time of Kata is about 850~950 ms while Kuasar is only 300~360 ms, which less than half of Kata.
>
> — [github.com/kuasar-io/kuasar/blob/4918e48050fa4c6b5fc97159bd6c7c6f7c…](https://github.com/kuasar-io/kuasar/blob/4918e48050fa4c6b5fc97159bd6c7c6f7cbefbd2/tests/benchmark/Benchmark.md)

> The boot time of Kata is about 1600~1800 ms while Kuasar is only 930~1050 ms, which nearly half of Kata.
>
> — [github.com/kuasar-io/kuasar/blob/4918e48050fa4c6b5fc97159bd6c7c6f7c…](https://github.com/kuasar-io/kuasar/blob/4918e48050fa4c6b5fc97159bd6c7c6f7cbefbd2/tests/benchmark/Benchmark.md)

> When the number of pods comes to 50, Pss is only about 15 MB.
>
> — [github.com/kuasar-io/kuasar/blob/4918e48050fa4c6b5fc97159bd6c7c6f7c…](https://github.com/kuasar-io/kuasar/blob/4918e48050fa4c6b5fc97159bd6c7c6f7cbefbd2/tests/benchmark/Benchmark.md)

> On the other hand, the average Pss of each pods for Kata is about 18 MB, which significantly higher than Kuasar.
>
> — [github.com/kuasar-io/kuasar/blob/4918e48050fa4c6b5fc97159bd6c7c6f7c…](https://github.com/kuasar-io/kuasar/blob/4918e48050fa4c6b5fc97159bd6c7c6f7cbefbd2/tests/benchmark/Benchmark.md)

> all pods are created using the hostNetwork mode, which means that CNI plugins are not used
>
> — [github.com/kuasar-io/kuasar/blob/4918e48050fa4c6b5fc97159bd6c7c6f7c…](https://github.com/kuasar-io/kuasar/blob/4918e48050fa4c6b5fc97159bd6c7c6f7cbefbd2/tests/benchmark/Benchmark.md)

> Every group runs 500 times and obtains CDF data.
>
> — [github.com/kuasar-io/kuasar/blob/4918e48050fa4c6b5fc97159bd6c7c6f7c…](https://github.com/kuasar-io/kuasar/blob/4918e48050fa4c6b5fc97159bd6c7c6f7cbefbd2/tests/benchmark/Benchmark.md)

> The benchmark test results showed that Kuasar's sandbox startup speed 2x, while the resource overhead for management was reduced by 99%.
>
> — [github.com/kuasar-io/kuasar/blob/4918e48050fa4c6b5fc97159bd6c7c6f7c…](https://github.com/kuasar-io/kuasar/blob/4918e48050fa4c6b5fc97159bd6c7c6f7cbefbd2/README.md)

> removing all pause containers and replacing shim processes by a single resident sandboxer process, bringing about a 1:N process management model
>
> — [github.com/kuasar-io/kuasar/blob/4918e48050fa4c6b5fc97159bd6c7c6f7c…](https://github.com/kuasar-io/kuasar/blob/4918e48050fa4c6b5fc97159bd6c7c6f7cbefbd2/README.md)

</details>
