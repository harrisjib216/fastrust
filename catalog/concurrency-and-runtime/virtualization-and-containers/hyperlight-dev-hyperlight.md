# Hyperlight (micro-VM sandboxes for function execution)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Virtual machine monitors and container runtimes](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Microsoft's embeddable micro-VM manager: 1-2 ms per VM for no-OS guests first-party; independently, a warm Python start 5.9x faster than docker run but slower than plain python3.

| | |
|---|---|
| **Beats** | A traditional VM (more than 120 ms to spawn, in Microsoft's launch post, VMM not named); in the independent test, docker run with runc and with gVisor (Docker 29.1.3, python:3.12-slim) and plain python3 |
| **Claimed result** | Microsoft launch post: 1-2 milliseconds to spawn a new Hyperlight micro-VM vs > 120 milliseconds for an optimized, traditional VM, and < 0.03 milliseconds to start a Wasmtime sandbox. KubeCon keynote demo post: results in 0.0009 seconds on average from a pre-warmed micro-VM pool. CNCF post (first-party, hluk 0.20.1, nested KVM on an 8-vCPU Azure VM): Python hello world 22 ms from a snapshot vs 17 ms native; a script importing numpy, pandas and scikit-learn 45 ms vs 1,119 ms native. ComputingForGeeks (independent, hluk 0.21.0, median of 20 runs): Python script from a warm snapshot 81.5 ms vs Docker runc 484.3 ms and gVisor 480.7 ms; cold boot 339.6 ms; native Python 14.7 ms; host memory per idle sandbox 3.3 MiB vs 11.9 MiB for runc. Warm start 5.9x faster than runc and cold boot 1.4x faster, but 5.5x slower than native Python (derived from page data) |
| **Workload** | Microsoft: creating a micro-VM for a no-OS guest binary, and a hello-world function call from a warm pool driven by hey (1,000 requests, 5 connections). CNCF and ComputingForGeeks: a short Python script (and a data-science import script) run end to end through the hluk CLI, which boots a Unikraft guest kernel on Hyperlight or restores a saved snapshot, timed against docker run --rm python:3.12-slim with runc or gVisor runsc and against native python3. |
| **Metric** | sandbox start-up latency (wall clock per command); host memory per idle sandbox |
| **Hardware** | ComputingForGeeks: Intel Core i7-1165G7, a 4-vCPU, 8 GiB guest under Proxmox with nested KVM. CNCF post: an 8-vCPU Azure VM with nested KVM. Microsoft's 2024 post: not stated |
| **OS** | ComputingForGeeks: Ubuntu 24.04.4 LTS, kernel 6.8.0-106-generic |
| **Toolchain** | hluk (hyperlight-unikraft) 0.21.0 static musl release in the independent test, 0.20.1 in the CNCF post; Docker 29.1.3 and runsc release-20261102.0; Python 3.12.3 natively. The repository pins Rust 1.99.1 |
| **Measured** | 2026-11 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux with KVM or MSHV (x86-64 and AArch64), Windows with WHP, macOS on Apple silicon with Hypervisor.framework; guests are no_std Rust or C binaries, or Wasm, JavaScript or Linux programs through hyperlight-wasm, hyperlight-js and hyperlight-unikraft |
| **Install** | cargo add hyperlight-host (0.20.0) for the host library; guests are built with hyperlight-guest. Pre-1.0: the API may change between releases |
| **Links** | [repository](https://github.com/hyperlight-dev/hyperlight) · [documentation](https://github.com/hyperlight-dev/hyperlight/tree/main/docs) · [benchmark](https://computingforgeeks.com/hyperlight-linux-micro-vms-ubuntu/) |

## Verdict

Microsoft's 1-2 ms is for creating a VM whose guest has no kernel or OS, from a launch post with no hardware or method. With real programs, through the hyperlight-unikraft CLI (hluk), an independent test on nested KVM measured a warm Python start of 81.5 ms against 484.3 ms for docker run under runc, 5.9x faster (derived from page data). A cold boot took 339.6 ms, and plain python3 took 14.7 ms, so it still costs start-up time over an unsandboxed process.

**Why tier B:** The ComputingForGeeks test is independent of Microsoft and gives the CPU, OS, kernel, hluk, Docker and gVisor versions, the hyperfine command and the run count, but on a nested-virtualization laptop-class host and through hyperlight-unikraft rather than a bare Hyperlight guest. Microsoft's own numbers (the 1-2 ms launch claim, the 0.0009 s keynote demo and the CNCF table) are first-party; only the CNCF table states its machine.

## Use it when

- You run short untrusted functions per request and want a hardware VM boundary rather than a container or a Wasm-only sandbox
- A sandboxed script imports a heavy runtime: from a snapshot the CNCF post measured 45 ms against 1,119 ms native for a numpy, pandas and scikit-learn import, and the independent test measured 204.0 ms against 467.6 ms
- You pack many idle sandboxes per host: 3.3 MiB each against 11.9 MiB for a runc container in the independent test

## Skip it when

- The code is trusted and only start-up matters: native Python started in 14.7 ms against 81.5 ms for a warm micro-VM in the independent test
- Your workload needs a full Linux syscall surface, networking or a general filesystem, which the project lists as out of scope; hyperlight-unikraft covers some of this with a unikernel, not Linux
- You need a stable API: the project is pre-1.0, and in the independent test each hluk release refused the previous release's snapshots

## How it is fast

Hyperlight is a library, not a VMM process: the host program creates a VM through KVM, MSHV, WHP or Hypervisor.framework itself, maps the guest binary into memory and enters it, with no firmware, no guest kernel and no emulated devices to initialize. Host and guest talk through typed function calls over shared memory, so a call costs a couple of VM exits. Snapshots let a sandbox be reset or a pre-initialized guest be restored instead of booted, which is where hyperlight-unikraft's warm starts come from: restoring took 2.3 to 4.1 ms in the independent test, against a 326.8 ms cold boot of the Unikraft guest.

## What it costs

- Guests must be built for Hyperlight (no_std Rust or C with its guest library) or run through a wrapper such as hyperlight-wasm, hyperlight-js or hyperlight-unikraft
- Snapshots are large next to the work they save: 78.1 MiB for the Python template and 843.7 MiB for the data-science one in the independent test
- Each call into a restored guest pays page faults on memory it touches; the independent test measured 27.8 to 62.5 ms of script run after a 2.3 to 4.1 ms restore

## Problems with the evidence

- The 1-2 ms and > 120 ms figures are from Microsoft's 2024 launch post, with no hardware, guest size or measurement method, and the traditional VM is not named
- The 0.0009 s keynote figure is a function call on a pre-warmed, already-created micro-VM from a pool, not a cold start
- The independent numbers are for hyperlight-unikraft's hluk CLI, which adds a Unikraft kernel and a Python rootfs on top of Hyperlight, and include process start; they say nothing directly about a bare no-OS guest
- Both the independent and the CNCF measurements ran under nested virtualization; the independent author found restored guests slow on first touch of each page and expects bare metal to be faster, but did not test it
- The independent test is one host, one script and 20 runs, on a laptop-class CPU

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-08</summary>

> < 0.03 milliseconds : The time it takes to start a new Wasmtime sandbox 1-2 milliseconds : The time it takes to spawn a new Hyperlight micro-VM > 120 milliseconds : The time it takes to spawn an optimized, traditional VM
>
> — [opensource.microsoft.com/blog/2024/11/07/introducing-hyperlight-vir…](https://opensource.microsoft.com/blog/2024/11/07/introducing-hyperlight-virtual-machine-based-security-for-functions-at-scale/)

> Hyperlight is able to create new VMs in one to two milliseconds. While this is still slower than using sandboxed runtimes like V8 or Wasmtime directly, with Hyperlight we can take those same runtimes and place them inside of a VM that provides additional protection in the event of a sandbox escape.
>
> — [opensource.microsoft.com/blog/2024/11/07/introducing-hyperlight-vir…](https://opensource.microsoft.com/blog/2024/11/07/introducing-hyperlight-virtual-machine-based-security-for-functions-at-scale/)

> During the 0.0009 seconds of the response, our host accessed a pre-warmed micro virtual machine.
>
> — [opensource.microsoft.com/blog/2025/02/11/hyperlight-creating-a-0-00…](https://opensource.microsoft.com/blog/2025/02/11/hyperlight-creating-a-0-0009-second-micro-vm-execution-time/)

> These are median wall times for the same script on one machine (an 8-vCPU Azure VM running KVM under nested virtualization, hluk 0.20.1, November 2026), both sides including process start
>
> — [cncf.io/blog/2026/11/09/run-linux-applications-in-hypervisor-isolat…](https://www.cncf.io/blog/2026/11/09/run-linux-applications-in-hypervisor-isolated-micro-vms-with-hyperlight/)

> Python hello world 22 ms 17 ms
>
> — [cncf.io/blog/2026/11/09/run-linux-applications-in-hypervisor-isolat…](https://www.cncf.io/blog/2026/11/09/run-linux-applications-in-hypervisor-isolated-micro-vms-with-hyperlight/)

> Python script importing numpy, pandas, scikit-learn 45 ms 1,119 ms For a hello world the fixed costs dominate, and the micro-VM is slower.
>
> — [cncf.io/blog/2026/11/09/run-linux-applications-in-hypervisor-isolat…](https://www.cncf.io/blog/2026/11/09/run-linux-applications-in-hypervisor-isolated-micro-vms-with-hyperlight/)

> A warm Hyperlight micro-VM started our Python script in a median 81.5 ms. The same script in a Docker container took 484.3 ms under runc and 480.7 ms under gVisor. Each idle micro-VM also cost the host 3.3 MiB of available memory once its snapshot was shared, against 11.9 MiB for a runc container. Native Python still won at 14.7 ms
>
> — [computingforgeeks.com/hyperlight-linux-micro-vms-ubuntu/](https://computingforgeeks.com/hyperlight-linux-micro-vms-ubuntu/)

> hluk, cold boot 339.6 ms 362.3 ms not measured hardware VM (KVM)
>
> — [computingforgeeks.com/hyperlight-linux-micro-vms-ubuntu/](https://computingforgeeks.com/hyperlight-linux-micro-vms-ubuntu/)

> Times are the median of 20 runs after 3 warm-up runs, measured by hyperfine as the full wall clock of the command, so process start, VM or container creation and teardown are all inside the number.
>
> — [computingforgeeks.com/hyperlight-linux-micro-vms-ubuntu/](https://computingforgeeks.com/hyperlight-linux-micro-vms-ubuntu/)

> Our host is a 4-vCPU guest on a laptop-class Intel i7-1165G7 under Proxmox, with KVM nested inside it, so treat the hluk rows as a ranking against the containers on the same box, not as bare-metal values.
>
> — [computingforgeeks.com/hyperlight-linux-micro-vms-ubuntu/](https://computingforgeeks.com/hyperlight-linux-micro-vms-ubuntu/)

> Ubuntu 24.04.4 LTS, 6.8.0-106-generic, 4 vCPU, 8 GiB CPU and hypervisor Intel Core i7-1165G7, nested KVM on Proxmox VE hluk (hyperlight-unikraft) 0.21.0, static musl release binary
>
> — [computingforgeeks.com/hyperlight-linux-micro-vms-ubuntu/](https://computingforgeeks.com/hyperlight-linux-micro-vms-ubuntu/)

> Docker 29.1.3 (Ubuntu package), runsc release-20261102.0 from the gVisor apt repository Native baseline Python 3.12.3
>
> — [computingforgeeks.com/hyperlight-linux-micro-vms-ubuntu/](https://computingforgeeks.com/hyperlight-linux-micro-vms-ubuntu/)

> cold (boot from rootfs) 326.8 ms n/a 5.7 ms 332.5 ms cold-snap (snapshot from disk) 0.2 ms 4.1 ms 62.5 ms 66.7 ms warm-restore (snapshot in memory) n/a 2.3 ms 27.8 ms about 30 ms
>
> — [computingforgeeks.com/hyperlight-linux-micro-vms-ubuntu/](https://computingforgeeks.com/hyperlight-linux-micro-vms-ubuntu/)

> hluk, warm snapshot 204.0 ms 195.3 to 221.1 ms Native python3 (Ubuntu packages) 467.6 ms
>
> — [computingforgeeks.com/hyperlight-linux-micro-vms-ubuntu/](https://computingforgeeks.com/hyperlight-linux-micro-vms-ubuntu/)

> a 78.1 MiB snapshot next to the rootfs
>
> — [computingforgeeks.com/hyperlight-linux-micro-vms-ubuntu/](https://computingforgeeks.com/hyperlight-linux-micro-vms-ubuntu/)

> hluk cache ls listed it at 843.7 MiB
>
> — [computingforgeeks.com/hyperlight-linux-micro-vms-ubuntu/](https://computingforgeeks.com/hyperlight-linux-micro-vms-ubuntu/)

> Hyperlight lets you safely run untrusted code inside hypervisor-isolated micro VMs that spin up in milliseconds, with guest function calls completing in microseconds.
>
> — [github.com/hyperlight-dev/hyperlight/blob/cdfd9f5d8012fc2e308aececf…](https://github.com/hyperlight-dev/hyperlight/blob/cdfd9f5d8012fc2e308aececf814b119fae686ab/README.md)

> - General-purpose virtualization (use a full VMM instead) - Running full-blown Linux guest workloads that need syscalls, networking, or filesystem access
>
> — [github.com/hyperlight-dev/hyperlight/blob/cdfd9f5d8012fc2e308aececf…](https://github.com/hyperlight-dev/hyperlight/blob/cdfd9f5d8012fc2e308aececf814b119fae686ab/README.md)

</details>
