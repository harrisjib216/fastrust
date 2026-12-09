# Operating-system kernels and drivers

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md)</sub>

**The default:** The C implementation in Linux (or the platform's C/C++ component).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**ixy.rs (user-space Intel 10 GbE driver in Rust)**](ixy-languages-ixy-rs.md) | Educational user-space 10 GbE NIC driver in Rust. It is not faster than its C twin: 6-11% more cycles per packet, level only at large batch sizes. | C | ✅ Holds up |
| [**rnull (Rust null block driver for Linux)**](rust-for-linux-com-null-block-driver.md) | Rust rewrite of Linux's null_blk test block device. It is not faster: fio runs put it level with the C driver, within noise. | C | ✅ Holds up |
| [**rnvme (Rust PCI NVMe driver for Linux)**](rust-for-linux-com-nvme-driver.md) | Out-of-tree Rust NVMe driver for Linux, built to prove Rust's fitness for fast drivers. Not faster: level with C, up to 6% slower on tiny I/O. | D | ✅ Holds up |
| [**Asterinas (Linux ABI-compatible framekernel OS in Rust)**](asterinas-asterinas.md) | Linux-compatible OS kernel in Rust with a small unsafe core. It is not faster than Linux overall: level on microbenchmarks, mixed on applications, one vCPU only. | A | 🟡 Holds up in part |
| [**Rust Binder (Android Binder IPC driver in Linux)**](rust-for-linux-com-android-binder-driver.md) | Rust rewrite of Android's Binder IPC driver, now the only Binder in mainline Linux. It is not faster: published microbenchmarks have it level with C Binder. | C | 🟡 Holds up in part |
