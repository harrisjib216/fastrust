# qft (LAN file transfer, against netcat and scp)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> netcat-style file sender with optional compression: 1.17x nc raw on a Pi Zero W, more only when the file compresses well.

| | |
|---|---|
| **Beats** | netcat (nc) piping the file over TCP, and scp over SSH, to the same Raspberry Pi Zero W |
| **Claimed result** | 7mb.json to a Pi Zero W: qft 895 ms, lz4 486 ms, gzip 444 ms vs nc 1049 ms; ssh mode 2.295 s, lz4 2.004 vs scp 2.448 |
| **Workload** | Transferring a 7.2 MiB JSON file over gigabit Ethernet to a Raspberry Pi Zero W, raw and with lz4 or gzip compression |
| **Metric** | wall time per transfer (hyperfine mean) |
| **Hardware** | Receiver: Raspberry Pi Zero W on a gigabit network; sender unnamed |
| **Last commit** | 2026-09-21 |
| **Platforms** | Linux, macOS, Windows |
| **Install** | cargo install quick-file-transfer |
| **Links** | [repository](https://github.com/CramBL/quick-file-transfer) · [documentation](https://docs.rs/crate/quick-file-transfer) · [benchmark](https://github.com/CramBL/quick-file-transfer/blob/8d9b921eaa646019706c433f8e1110a61262583d/README.md) |

## Verdict

Sending one 7.2 MiB JSON file to a Raspberry Pi Zero W, plain qft took 895 ms vs 1049 ms for nc (about 1.17x); the bigger wins (444 ms with gzip, 486 ms with lz4) come from compressing highly compressible JSON, which nc could do through a pipe too. In scp-like mode qft took 2.295 s vs 2.448 s for scp uncompressed and 2.004 s with lz4, but qft only uses SSH to start the remote side and then sends the data over plain TCP with 'no authentication or encryption', so it is not doing scp's work (ratios derived from page data). One file, one slow target, hyperfine defaults; the project calls itself not production ready.

**Why tier C:** First-party hyperfine runs with the commands shown; target board named, but no sender hardware, tool versions or date, and a single file.

## Use it when

- Repeatedly pushing large compressible files to embedded boards on a trusted LAN

## Skip it when

- Untrusted networks: transfers are unauthenticated and unencrypted
- Already-compressed files, where the raw gain over nc is about 1.17x

## How it is fast

Streams the file over a plain TCP socket with optional memory mapping, preallocation on the receiver and on-the-fly lz4/gzip/bzip2/xz compression; ssh mode only uses SSH to launch the receiver.

## What it costs

- No encryption or authentication on the data channel

## Problems with the evidence

- Compression accounts for most of the gain
- scp comparison pits encrypted against unencrypted transfer
- Single file, single target, no versions

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> Using a 7.2 MiB JSON-file (not prettified) I had nearby with real data.  Targeting a `Raspberry Pi Zero W` that is connected with ethernet to a gigabit network.
>
> — [github.com/CramBL/quick-file-transfer/blob/8d9b921eaa646019706c433f…](https://github.com/CramBL/quick-file-transfer/blob/8d9b921eaa646019706c433f8e1110a61262583d/README.md)

> | `qft send ip <IP> -p <PORT> -f 7mb.json`      |  895 ± 52 |      766 |      935 | 1.31 ± 0.11 | | `qft send ip <IP> -p <PORT> -f 7mb.json lz4`  |  486 ± 60 |      404 |      584 | 1.03 ± 0.09 | | `qft send ip <IP> -p <PORT> -f 7mb.json gzip` | 444 ± 120 |      325 |      685 |        1.00 | | `nc -N <IP> <PORT> < 7mb.json`                |  1049 ± 8 |     1036 |     1056 | 1.42 ± 0.12 |
>
> — [github.com/CramBL/quick-file-transfer/blob/8d9b921eaa646019706c433f…](https://github.com/CramBL/quick-file-transfer/blob/8d9b921eaa646019706c433f8e1110a61262583d/README.md)

> | `qft ssh 7mb.json <user>@<IP>:~/7mb.json`        | 2.295 ± 0.131 |    2.108 |    2.399 | 1.14 ± 0.10 | | `qft ssh 7mb.json <user>@<IP>:~/7mb.json lz4`    | 2.004 ± 0.122 |    1.797 |    2.194 |        1.00 |
>
> — [github.com/CramBL/quick-file-transfer/blob/8d9b921eaa646019706c433f…](https://github.com/CramBL/quick-file-transfer/blob/8d9b921eaa646019706c433f8e1110a61262583d/README.md)

> | `scp 7mb.json <user>@<IP>:~/7mb.json`            | 2.448 ± 0.039 |    2.404 |    2.532 | 1.22 ± 0.08 |
>
> — [github.com/CramBL/quick-file-transfer/blob/8d9b921eaa646019706c433f…](https://github.com/CramBL/quick-file-transfer/blob/8d9b921eaa646019706c433f8e1110a61262583d/README.md)

> TCP is chosen for reliable data transfer, and no authentication or encryption is layered on top to reduce the overhead
>
> — [github.com/CramBL/quick-file-transfer/blob/8d9b921eaa646019706c433f…](https://github.com/CramBL/quick-file-transfer/blob/8d9b921eaa646019706c433f8e1110a61262583d/README.md)

> > Note! This is a work in progress and is in no means production ready
>
> — [github.com/CramBL/quick-file-transfer/blob/8d9b921eaa646019706c433f…](https://github.com/CramBL/quick-file-transfer/blob/8d9b921eaa646019706c433f8e1110a61262583d/README.md)

</details>
