# Operating-system kernels and drivers

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md)</sub>

**The default:** The C implementation in Linux (or the platform's C/C++ component).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**ixy.rs (user-space Intel 10 GbE driver in Rust)**](ixy-languages-ixy-rs.md) | Educational user-space 10 GbE NIC driver in Rust. It is not faster than its C twin: 6-11% more cycles per packet, level only at large batch sizes. | C | ✅ Holds up |
| [**rnull (Rust null block driver for Linux)**](rust-for-linux-com-null-block-driver.md) | Rust rewrite of Linux's null_blk test block device. It is not faster: fio runs put it level with the C driver, within noise. | C | ✅ Holds up |
| [**rnvme (Rust PCI NVMe driver for Linux)**](rust-for-linux-com-nvme-driver.md) | Out-of-tree Rust NVMe driver for Linux, built to prove Rust's fitness for fast drivers. Not faster: level with C, up to 6% slower on tiny I/O. | D | ✅ Holds up |
| [**Asterinas (Linux ABI-compatible framekernel OS in Rust)**](asterinas-asterinas.md) | Linux-compatible OS kernel in Rust with a small unsafe core. It is not faster than Linux overall: level on microbenchmarks, mixed on applications, one vCPU only. | A | 🟡 Holds up in part |
| [**Rex (safe Rust kernel extensions in place of eBPF)**](rex-rs-rex.md) | Kernel extensions in safe Rust instead of verifier-checked eBPF; in its paper performance is on par with eBPF (1.98M vs 1.92M RPS), not a speedup. | C | 🟡 Holds up in part |
| [**RUFS (Rust UFS host controller driver for Linux)**](samsungds-rufs.md) | A Rust UFS host driver that bypasses the SCSI midlayer; its RFC shows parity on writes and a noisy, low-confidence +17.6% to +47.4% on random reads. | C | 🟡 Holds up in part |
| [**Rust Binder (Android Binder IPC driver in Linux)**](rust-for-linux-com-android-binder-driver.md) | Rust rewrite of Android's Binder IPC driver, now the only Binder in mainline Linux. It is not faster: published microbenchmarks have it level with C Binder. | C | 🟡 Holds up in part |
| [**Rust XArray (rxarray, a Rust reimplementation of the kernel's XArray)**](git-kernel-org-pub-scm-linux-kernel-git-da-gomez-linux-git.md) | A Rust rewrite of the kernel XArray whose sequential pointer stores ran about 1.6x faster than the C XArray via bindings, with most XArray features missing. | C | 🟡 Holds up in part |
