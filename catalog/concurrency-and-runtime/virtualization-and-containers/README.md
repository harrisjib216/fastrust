# Virtual machine monitors and container runtimes

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md)</sub>

**The default:** QEMU/KVM for virtual machines, runc (under containerd or Docker) for containers.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Cloud Hypervisor (Rust VMM)**](cloud-hypervisor-cloud-hypervisor.md) | Rust VMM on KVM or MSHV with about a tenth of QEMU's per-VM memory overhead in a 2020 measurement; no current HTML benchmark shows it faster than QEMU. | B | 🟡 Holds up in part |
| [**Firecracker (microVM monitor)**](firecracker-microvm-firecracker.md) | AWS's Rust microVM monitor: about 3MB of VMM overhead vs QEMU's 131MB and a faster boot, but an independent study found slower teardown erasing most of the gain. | B | 🟡 Holds up in part |
| [**youki (OCI container runtime)**](youki-dev-youki.md) | Rust OCI runtime that halves runc's create-to-delete time in its own README, but only edged runc by about 6% through containerd in an independent test. | B | 🟡 Holds up in part |
| [**runwasi (containerd shims for Wasm workloads)**](containerd-runwasi.md) | containerd shims that run Wasm modules in-process; ran 1,000 hello-world tasks at 3.9x the rate of runc containers running wasmtime, in one first-party run. | C | 🟡 Holds up in part |
