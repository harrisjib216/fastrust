# Virtual machine monitors and container runtimes

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md)</sub>

**The default:** QEMU/KVM for virtual machines, runc (under containerd or Docker) for containers.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Kiri (container runtime with a Docker Engine API)**](libracoder-kiri.md) | A Docker-API-compatible container engine whose own benchmarks start a container 3.7x faster than Docker Engine on Linux and 80x faster than Docker Desktop on a Mac. | C | ✅ Holds up |
| [**microsandbox (local libkrun microVM sandboxes)**](superradcompany-microsandbox.md) | Rust microVM sandbox runner on libkrun: a 320 ms cold start vs 463 ms for docker run in the vendor's bare-metal harness; the speed is libkrun's. | A | 🟡 Holds up in part |
| [**Monty (Pydantic's sandboxed Python interpreter in Rust)**](pydantic-monty.md) | Pydantic's Rust Python-subset sandbox: 0.8 ms to a new pooled sandbox vs 195 ms for a Docker container start, but slower than plain exec() and not full Python. | A | 🟡 Holds up in part |
| [**boxr (daemonless OCI container engine)**](kchaitanya863-boxr.md) | Rust OCI container engine with a Podman-compatible CLI; starts a trivial container in 134 ms vs Podman's 217 ms in one outside test. | B | 🟡 Holds up in part |
| [**Cloud Hypervisor (Rust VMM)**](cloud-hypervisor-cloud-hypervisor.md) | Rust VMM on KVM or MSHV with about a tenth of QEMU's per-VM memory overhead in a 2020 measurement; no current HTML benchmark shows it faster than QEMU. | B | 🟡 Holds up in part |
| [**Firecracker (microVM monitor)**](firecracker-microvm-firecracker.md) | AWS's Rust microVM monitor: about 3MB of VMM overhead vs QEMU's 131MB and a faster boot, but an independent study found slower teardown erasing most of the gain. | B | 🟡 Holds up in part |
| [**Hyperlight (micro-VM sandboxes for function execution)**](hyperlight-dev-hyperlight.md) | Microsoft's embeddable micro-VM manager: 1-2 ms per VM for no-OS guests first-party; independently, a warm Python start 5.9x faster than docker run but slower than plain python3. | B | 🟡 Holds up in part |
| [**youki (OCI container runtime)**](youki-dev-youki.md) | Rust OCI runtime that halves runc's create-to-delete time in its own README, but only edged runc by about 6% through containerd in an independent test. | B | 🟡 Holds up in part |
| [**docker-repack (re-layered zstd Docker images, against the original images)**](orf-docker-repack.md) | Repacks Docker images into deduplicated zstd layers; image copies are 3-8x faster, measured as skopeo downloads without unpacking. | C | 🟡 Holds up in part |
| [**Kuasar (multi-sandbox container runtime for containerd's Sandbox API)**](kuasar-io-kuasar.md) | containerd sandboxer that replaces per-pod shims with one resident process; in its 2023 benchmark microVM pods started in about a third to half the time of Kata 2.5.2. | C | 🟡 Holds up in part |
| [**Quark (secure container runtime with its own guest kernel and VMM)**](quarkcontainer-quark.md) | Rust secure container runtime (own guest kernel and VMM); 2.4-4.1x Kata's Redis throughput in its paper, but only with its RDMA networking against Kata over TCP. | C | 🟡 Holds up in part |
| [**runwasi (containerd shims for Wasm workloads)**](containerd-runwasi.md) | containerd shims that run Wasm modules in-process; ran 1,000 hello-world tasks at 3.9x the rate of runc containers running wasmtime, in one first-party run. | C | 🟡 Holds up in part |
| [**Clone (KVM VMM with copy-on-write VM fork)**](unixshells-clone.md) | A 25K-line Rust KVM VMM that forks warm template VMs in under 20 ms with shared copy-on-write memory; its speed comparisons cite other VMMs' docs, and Firecracker's snapshot restore is as fast. | D | 🟡 Holds up in part |
| [**Sandlock (unprivileged Landlock and seccomp process sandbox)**](multikernel-sandlock.md) | Rootless process sandbox built on Landlock and seccomp; its README reports 7 ms startup against Docker's 307 ms and near-bare-metal Redis throughput, from an unspecified workstation. | D | 🟡 Holds up in part |
| [**Mystic Turbo Registry (Docker registry and containerd adapter for AI cold starts)**](mystic-ai-turbo-registry.md) | Closed Rust registry plus containerd adapter claiming 8-11x faster cold starts for 5-20 GB AI images; the promised open-source release never appeared. | C | ❌ Doesn't hold up |
| [**Pullrun (OCI image runner for containers, Firecracker and Apple Silicon microVMs)**](pullrun-pullrun.md) | Rust runtime that runs OCI images as containers or microVMs; its 2x-faster-than-Docker table is not backed by the committed benchmark script. | D | ❌ Doesn't hold up |
