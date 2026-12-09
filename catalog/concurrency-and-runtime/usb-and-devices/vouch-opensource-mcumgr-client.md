# mcumgr-client (Rust client for the MCUmgr/SMP firmware-update protocol)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [USB and device protocols](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> A Rust replacement for the Go mcumgr CLI that the authors say flashes firmware 5x faster by default and over 10x with larger bootloader buffers, without a published baseline time.

| | |
|---|---|
| **Beats** | the original mcumgr Go command-line tool (apache/mynewt-mcumgr-cli) |
| **Claimed result** | 917,504-byte upload in about 1:48 minutes with defaults ('5 times faster' than the Go mcumgr) and 17 seconds with -m 4096 -l 8192 ('more than 10 times faster'); Go timings not given |
| **Workload** | Upload a 917,504-byte firmware image to an mcuboot serial bootloader over USB CDC ACM |
| **Metric** | upload wall time |
| **Last commit** | 2026-10-10 |
| **Platforms** | Linux (x86-64, aarch64), Windows x86-64, macOS; serial, UDP and BLE transports |
| **Install** | Release binaries, or cargo build --release |
| **Links** | [repository](https://github.com/vouch-opensource/mcumgr-client) · [documentation](https://github.com/vouch-opensource/mcumgr-client/blob/92e2313cb0634af3f965a8668e5559993d1f65a2/README.md) · [benchmark](https://github.com/vouch-opensource/mcumgr-client/blob/92e2313cb0634af3f965a8668e5559993d1f65a2/README.md#notes) |

## Verdict

The README says a 917,504-byte image flashes over serial in about 1:48 minutes with default line length and MTU, '5 times faster than the original mcumgr program', and in 17 seconds with -m 4096 -l 8192, 'more than 10 times faster'. No time is given for the Go tool, nor the board, link or Go-tool settings, so neither ratio can be checked. The 17-second figure also depends on rebuilding mcuboot with larger CONFIG_BOOT_MAX_LINE_INPUT_LEN and CONFIG_BOOT_SERIAL_MAX_RECEIVE_SIZE and on patching a Zephyr CDC ACM buffer bug; that is a firmware change, not just a faster client, and the README does not say whether the Go tool was run with matching MTU settings. Plausibly faster, but the multiples are anecdotal.

**Why tier D:** First-party anecdote: one transfer time for the Rust client, no measured baseline time, no hardware or method.

## Use it when

- You flash Zephyr/mcuboot devices over serial, UDP or BLE from scripts or CI and the Go mcumgr is slow

## Skip it when

- You need mcumgr command groups this client does not implement

## How it is fast

Streams SMP image-upload chunks sized to the configured MTU and line length; with mcuboot rebuilt for 8192-byte lines and 4096-byte receive buffers, far fewer round trips are needed per image.

## What it costs

- Best results require matching bootloader configuration

## Problems with the evidence

- No Go-tool timing, hardware or method published
- The 10x figure needs mcuboot rebuilt with larger buffers and a Zephyr CDC ACM patch

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> It is a faster alternative to [the mcumgr Go program](https://github.com/apache/mynewt-mcumgr-cli).
>
> — [github.com/vouch-opensource/mcumgr-client/blob/92e2313cb0634af3f965…](https://github.com/vouch-opensource/mcumgr-client/blob/92e2313cb0634af3f965a8668e5559993d1f65a2/README.md)

> With the default settings for the line length and MTU, it needs about 1:48 minutes to flash 917,504 bytes (5 times faster than the original mcumgr program).
>
> — [github.com/vouch-opensource/mcumgr-client/blob/92e2313cb0634af3f965…](https://github.com/vouch-opensource/mcumgr-client/blob/92e2313cb0634af3f965a8668e5559993d1f65a2/README.md)

> CONFIG_BOOT_MAX_LINE_INPUT_LEN=8192 CONFIG_BOOT_SERIAL_MAX_RECEIVE_SIZE=4096
>
> — [github.com/vouch-opensource/mcumgr-client/blob/92e2313cb0634af3f965…](https://github.com/vouch-opensource/mcumgr-client/blob/92e2313cb0634af3f965a8668e5559993d1f65a2/README.md)

> This needs 17 seconds for the same file (instead of 1:48 minutes with the default buffer sizes), which is more than 10 times faster than the original mcumgr Go program.
>
> — [github.com/vouch-opensource/mcumgr-client/blob/92e2313cb0634af3f965…](https://github.com/vouch-opensource/mcumgr-client/blob/92e2313cb0634af3f965a8668e5559993d1f65a2/README.md)

> There is a bug in the Zephyr CDC ACM driver. When building mcuboot for it, it needs this patch:
>
> — [github.com/vouch-opensource/mcumgr-client/blob/92e2313cb0634af3f965…](https://github.com/vouch-opensource/mcumgr-client/blob/92e2313cb0634af3f965a8668e5559993d1f65a2/README.md)

</details>
