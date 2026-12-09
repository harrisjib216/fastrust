# microsandbox (local libkrun microVM sandboxes)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Virtual machine monitors and container runtimes](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Rust microVM sandbox runner on libkrun: a 320 ms cold start vs 463 ms for docker run in the vendor's bare-metal harness; the speed is libkrun's.

| | |
|---|---|
| **Beats** | docker run --rm alpine:latest /bin/true (runc under Docker, version not recorded) and Firecracker booting the same Alpine userspace with its CI kernel 6.1.141 |
| **Claimed result** | sandbox-bench boot-time, 2026-05-12, median of 10 runs on a GCP c3-standard-192-metal host: microsandbox 320 ms, libkrun via krunvm 310 ms, Docker 463 ms, Firecracker 808 ms. In the vendor's words microsandbox is 2.5× faster than Firecracker; it is 1.45x faster than docker run, and krunvm is about 10 ms faster than microsandbox (derived from page data). README: average guest boot times under 100 milliseconds on an M1 machine, with no baseline |
| **Workload** | Cold start of a sandbox that runs /bin/true in a pre-pulled Alpine userspace and exits, timed as wall clock from CLI invocation to process exit (msb run alpine -- /bin/true, docker run --rm alpine:latest /bin/true, firecracker --no-api with a config file and a guest init that prints READY and reboots). |
| **Metric** | cold-start latency (wall clock, CLI to exit) |
| **Hardware** | GCP c3-standard-192-metal, Intel Sapphire Rapids, bare metal with /dev/kvm; Firecracker guest 1 vCPU, 128 MiB |
| **OS** | Ubuntu 24.04 |
| **Toolchain** | microsandbox 0.4.5 (inferred by the vendor from benchmark chronology), Firecracker with its v1.13 CI kernel vmlinux-6.1.141, krunvm, Docker from get.docker.com (version not recorded) |
| **Measured** | 2026-05-12 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux with KVM, macOS on Apple silicon, Windows with WHP; runs OCI images in libkrun microVMs |
| **Install** | curl -fsSL https://install.microsandbox.dev \| sh for the msb CLI, or cargo add microsandbox (0.9.0 pre-releases on crates.io); also Python, TypeScript, Go and Ruby SDKs |
| **Links** | [repository](https://github.com/superradcompany/microsandbox) · [documentation](https://docs.microsandbox.dev) · [benchmark](https://github.com/superradcompany/sandbox-bench/blob/a2bb8345cdfb73d0a1a1f8686b91c7a2f5e9c72a/benches/boot-time/README.md) |

## Verdict

In the vendor's public harness on bare-metal Linux a microsandbox cold start, CLI to exit, took a median 320 ms against 463 ms for docker run, 1.45x faster (derived from page data), and 808 ms for Firecracker. The gain over Docker is modest, the speed is libkrun's (krunvm on the same libkrun took 310 ms), the Firecracker run boots with a serial console and a full CI kernel, and the release measured, 0.4.5, is inferred and four minor versions old.

**Why tier A:** First-party, but the harness, adapters and raw per-run samples are public in superradcompany/sandbox-bench, with the machine type, CPU family, OS, Firecracker kernel and VM shape stated. Ten runs after two warm-ups per runtime; the microsandbox release is inferred rather than recorded, and the Docker version is not recorded.

## Use it when

- You run untrusted code locally and want a separate guest kernel per sandbox at roughly container start-up cost: 320 ms against 463 ms for docker run in the vendor's harness
- You want to embed sandboxes in an application without a daemon, through the Rust, Python, TypeScript, Go or Ruby SDKs
- You already use OCI images and want them in microVMs on Linux, macOS or Windows

## Skip it when

- You need start-up in the tens of milliseconds per run: a cold start is about 320 ms; reuse a running sandbox or use snapshots instead
- A shared-kernel container is an acceptable boundary and you already run Docker or containerd: the measured gain is about 140 ms per cold start
- You only want libkrun: krunvm on the same libkrun measured 310 ms

## How it is fast

microsandbox runs each sandbox in a libkrun microVM: libkrun is a small VMM linked into the process as a library, booting a bundled minimal kernel (libkrunfw) with no firmware stage, and microsandbox mounts OCI image layers in the guest rather than unpacking them per run. Against docker run it skips the daemon and containerd round trips; against Firecracker in this harness it skips a separate VMM process configured from a file and a general-purpose kernel booting with a serial console.

## What it costs

- Each sandbox boots its own guest kernel, so it costs more memory and start-up time than a namespace-only container
- Depends on libkrun and libkrunfw, and on KVM, Hypervisor.framework or WHP being available to the user
- Pre-1.0 releases with frequent breaking changes; the project's docs include migration guides between minor versions

## Problems with the evidence

- The vendor's own harness and host; no independent measurement found
- The vendor says the microsandbox release (0.4.5) is inferred from benchmark chronology because the raw results do not record it; current releases are 0.8 and 0.9 pre-releases
- The Firecracker run boots Firecracker's CI kernel with console=ttyS0 and signals exit by rebooting; Firecracker's own specification targets 125 ms or less from InstanceStart to guest init, so the 808 ms says more about this configuration than about Firecracker
- The README's under-100-millisecond figure is guest boot on an M1 machine, not the end-to-end time the harness measures, and has no baseline
- Ten runs on one host, with a trivial /bin/true workload; Docker's time depends heavily on daemon, storage driver and network setup, and other measurements of docker run on Linux differ

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-08</summary>

> Cold-start wall-clock from CLI invocation to process exit. Same alpine userspace across microsandbox, Docker, and Firecracker.
>
> — [github.com/superradcompany/sandbox-bench/blob/a2bb8345cdfb73d0a1a1f…](https://github.com/superradcompany/sandbox-bench/blob/a2bb8345cdfb73d0a1a1f8686b91c7a2f5e9c72a/benches/boot-time/README.md)

> ### 2026-05-12 · c3-standard-192-metal (Intel Sapphire Rapids, bare-metal Linux/KVM)
>
> — [github.com/superradcompany/sandbox-bench/blob/a2bb8345cdfb73d0a1a1f…](https://github.com/superradcompany/sandbox-bench/blob/a2bb8345cdfb73d0a1a1f8686b91c7a2f5e9c72a/benches/boot-time/README.md)

> | **libkrun** (krunvm) | **310 ms** | 314 | 289 | 343 | 19 | | **microsandbox** | **320 ms** | 319 | 293 | 342 | 13 | | docker | 463 ms | 461 | 416 | 493 | 21 | | firecracker | 808 ms | 807 | 802 | 811 | 3 |
>
> — [github.com/superradcompany/sandbox-bench/blob/a2bb8345cdfb73d0a1a1f…](https://github.com/superradcompany/sandbox-bench/blob/a2bb8345cdfb73d0a1a1f8686b91c7a2f5e9c72a/benches/boot-time/README.md)

> - **libkrun via krunvm** clocks ~10 ms faster than microsandbox. That's the cost of msb's CLI + agent wrapper around the same libkrun underneath. Useful diagnostic; the overhead is small. - **microsandbox vs Firecracker**: 2.5× faster (320 vs 808 ms). Holds across runs.
>
> — [github.com/superradcompany/sandbox-bench/blob/a2bb8345cdfb73d0a1a1f…](https://github.com/superradcompany/sandbox-bench/blob/a2bb8345cdfb73d0a1a1f8686b91c7a2f5e9c72a/benches/boot-time/README.md)

> "boot_args": "console=ttyS0 reboot=k panic=-1 pci=off init=/init"
>
> — [github.com/superradcompany/sandbox-bench/blob/a2bb8345cdfb73d0a1a1f…](https://github.com/superradcompany/sandbox-bench/blob/a2bb8345cdfb73d0a1a1f8686b91c7a2f5e9c72a/benches/boot-time/adapters/firecracker/config.sh)

> https://s3.amazonaws.com/spec.ccfc.min/firecracker-ci/v1.13/x86_64/vmlinux-6.1.141
>
> — [github.com/superradcompany/sandbox-bench/blob/a2bb8345cdfb73d0a1a1f…](https://github.com/superradcompany/sandbox-bench/blob/a2bb8345cdfb73d0a1a1f8686b91c7a2f5e9c72a/runtimes/firecracker/kernel.sh)

> release: microsandbox 0.4.5. the release is inferred from benchmark chronology because the raw artifact does not record the binary version; the benchmark owner still needs to confirm it. median of 10 measured runs after 2 warmups; end-to-end wall time from cli invocation to process exit; pre-pulled alpine userspace. bare-metal linux x86_64 on a gcp c3-standard-192-metal host: intel sapphire rapids…
>
> — [microsandbox.dev/benchmarks](https://microsandbox.dev/benchmarks)

> **Instant Startup**: Average boot times[^boot-time] under 100 milliseconds.
>
> — [github.com/superradcompany/microsandbox/blob/79e74b07f366dc85736345…](https://github.com/superradcompany/microsandbox/blob/79e74b07f366dc85736345a340871621fd50e127/README.md)

> [^boot-time]: Boot time refers to guest boot on an M1 machine.
>
> — [github.com/superradcompany/microsandbox/blob/79e74b07f366dc85736345…](https://github.com/superradcompany/microsandbox/blob/79e74b07f366dc85736345a340871621fd50e127/README.md)

</details>
