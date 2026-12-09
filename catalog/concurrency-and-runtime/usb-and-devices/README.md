# USB and device protocols

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md)</sub>

**The default:** libmtp/libusb (C) through bindings.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**mtp-rs (pure-Rust MTP/PTP)**](vdavid-mtp-rs.md) | Async pure-Rust MTP library: up to 1.8x faster than libmtp on 1 GB transfers, about even on small files, after an early 4x claim. | A | 🟡 Holds up in part |
| [**mcumgr-client (Rust client for the MCUmgr/SMP firmware-update protocol)**](vouch-opensource-mcumgr-client.md) | A Rust replacement for the Go mcumgr CLI that the authors say flashes firmware 5x faster by default and over 10x with larger bootloader buffers, without a published baseline time. | D | 🟡 Holds up in part |
