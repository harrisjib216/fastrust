# mosh-rs (mosh rewritten in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Terminals, editors and shells](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `GPL-3.0-or-later` · 🟢 active

> A protocol-compatible Rust port of mosh that measures the same keystroke, output and recovery times as mosh 1.4.0 with a third of the memory, less server CPU and a native Windows client.

| | |
|---|---|
| **Beats** | mosh 1.4.0 (C++), the Ubuntu 24.04 package |
| **Claimed result** | Loopback, mosh-rs vs mosh 1.4.0: resident memory after a 1 hour session 4.1 MiB vs 14.3 MiB (client) and 2.5 MiB vs 9.9 MiB (server); client startup to first terminal write 1.40 ms vs 2.94 ms; startup to first frame 252.2 ms vs 256.6 ms; seq 1 100000 on screen 110 ms vs 130 ms. Under tc netem (median): setup 429.6 vs 495.6 ms on clean (launcher about 66 ms faster); keystroke with prediction 9.49 vs 9.69 ms on clean, 0.09 vs 0.09 ms at rtt50 ('same'); 100000-line burst 149.4 vs 149.9 ms on clean ('same'); mosh-server CPU on streaming output 0.90 vs 1.28 % of a core on clean (19-30% less up to 100 ms RTT); bytes when scrolling 3-4% more |
| **Workload** | The same scripted sessions run by both implementations, taking turns run by run or key by key: an idle hour, client start-up, first frame, keystroke echo with and without prediction, a 100000-line seq burst, a minute of steady streaming output, and recovery after a 10 s blackout, over loopback and over veth pairs shaped with tc netem (clean, 50 and 200 ms RTT, jitter, 5% and 15% loss, 1 Mbit/s). |
| **Metric** | latency, time, CPU and memory |
| **Hardware** | 8-core arm64 Linux VM (Neoverse-V1, 30 GiB); shared with other jobs during the netem run |
| **OS** | Ubuntu 24.04 (Linux 7.0 AWS kernel for the netem run) |
| **Toolchain** | cargo build --release; rust-version 1.89 (exact rustc not stated); mosh-rs v0.1.4 for the netem run |
| **Measured** | 2026-12-08 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux, macOS and native Windows (mosh.exe), with static binaries, .deb/.rpm, Homebrew, Scoop, AUR and crates.io |
| **Install** | cargo install, the Homebrew tap, Scoop, AUR, or the static binaries and packages from the releases |
| **Links** | [repository](https://github.com/Arunjay4213/mosh-rs) · [benchmark](https://github.com/Arunjay4213/mosh-rs/blob/4d8ffe08cee6b3aed2e94c093179061927079e51/docs/BENCHMARKS.md) |

## Verdict

The rewrite claims parity, not speed, and the published runs back that: keystroke, output-burst and outage-recovery times are statistically the same as mosh 1.4.0 across seven emulated networks, an A/A run of the harness found no bias, and the measurable gains are lower memory after an hour (4.1 vs 14.3 MiB client, 2.5 vs 9.9 MiB server), 19-30% less mosh-server CPU on streaming output up to 100 ms RTT, and a launcher about 66 ms faster per connection; it sends 3-4% more bytes when scrolling.

**Why tier A:** First-party, but the harness (tools/bench) is in the repository, each run records the command, machine, kernel, commit and raw output, verdicts come from bootstrap intervals computed by the harness, and rows where mosh-rs is worse are published.

## Use it when

- You connect from Windows or want terminal-native scrollback, which mosh 1.4 lacks
- Hosts with many idle mosh sessions, where per-session memory adds up
- You want a single static binary instead of mosh's Perl, protobuf and OpenSSL dependencies

## Skip it when

- mosh 1.4 already works for you and you want the distribution-maintained, long-audited package
- Bandwidth-metered links where 3-4% more bytes on scrolling output matters

## How it is fast

It ports upstream's protocol and timing as is (same frame intervals, same prediction), so latency matches by design; the savings come from static binaries with no shared libraries to map, a Rust launcher in place of mosh's Perl script (started twice per connection upstream), and a leaner terminal emulator and diff loop on the server.

## What it costs

- Young (v0.1) with no independent security audit
- Interoperates with mosh 1.4 peers, but some features (scrollback) need mosh-rs on both ends

## Problems with the evidence

- Parity, not speed: keystroke, burst and blackout recovery were 'the same' in every profile
- Part of the memory difference is shared-library pages the C++ binaries map and the static Rust ones do not
- The netem run shared its machine with other jobs (load average 1 to 8); the A/A check ran under similar load
- One ARM VM; no x86 results

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-08</summary>

> `tools/bench` measured mosh-rs commit 7cab26f against C++ mosh 1.4.0 (Ubuntu 24.04 package) on the same machine, an 8-core arm64 Linux VM (Neoverse-V1), with `target/release/bench --hour`.
>
> — [github.com/Arunjay4213/mosh-rs/blob/4d8ffe08cee6b3aed2e94c093179061…](https://github.com/Arunjay4213/mosh-rs/blob/4d8ffe08cee6b3aed2e94c093179061927079e51/README.md)

> | Resident memory after a 1 hour session, client | no more than mosh 1.4.0 | 4.1 MiB | 14.3 MiB | | Resident memory after a 1 hour session, server | no more than mosh 1.4.0 | 2.5 MiB | 9.9 MiB |
>
> — [github.com/Arunjay4213/mosh-rs/blob/4d8ffe08cee6b3aed2e94c093179061…](https://github.com/Arunjay4213/mosh-rs/blob/4d8ffe08cee6b3aed2e94c093179061927079e51/README.md)

> | Client startup to its first terminal write | under 20 ms | 1.40 ms | 2.94 ms | | Startup to the first frame, loopback | no slower than mosh 1.4.0 | 252.2 ms | 256.6 ms |
>
> — [github.com/Arunjay4213/mosh-rs/blob/4d8ffe08cee6b3aed2e94c093179061…](https://github.com/Arunjay4213/mosh-rs/blob/4d8ffe08cee6b3aed2e94c093179061927079e51/README.md)

> | `seq 1 100000` until done on screen, loopback | no slower than mosh 1.4.0 | 110 ms | 130 ms |
>
> — [github.com/Arunjay4213/mosh-rs/blob/4d8ffe08cee6b3aed2e94c093179061…](https://github.com/Arunjay4213/mosh-rs/blob/4d8ffe08cee6b3aed2e94c093179061927079e51/README.md)

> - Part of the memory difference is shared-library pages, since the C++ binaries load several shared libraries and the static mosh-rs binaries load none.
>
> — [github.com/Arunjay4213/mosh-rs/blob/4d8ffe08cee6b3aed2e94c093179061…](https://github.com/Arunjay4213/mosh-rs/blob/4d8ffe08cee6b3aed2e94c093179061927079e51/README.md)

> In short: keystroke latency, burst and blackout recovery times are the same; mosh-rs uses less CPU (mosh-server 19-30% less on streaming output up to 100 ms RTT) and its launcher saves about 66 ms per connection; it sends 3-4% more bytes when the screen scrolls continuously
>
> — [github.com/Arunjay4213/mosh-rs/blob/4d8ffe08cee6b3aed2e94c093179061…](https://github.com/Arunjay4213/mosh-rs/blob/4d8ffe08cee6b3aed2e94c093179061927079e51/README.md)

> | clean | 429.6 / 432.4 ms | 495.6 / 500.1 ms | 10+10 | mosh-rs better (diff -66.0, 95% CI -68.4..-44.0) |
>
> — [github.com/Arunjay4213/mosh-rs/blob/4d8ffe08cee6b3aed2e94c093179061…](https://github.com/Arunjay4213/mosh-rs/blob/4d8ffe08cee6b3aed2e94c093179061927079e51/docs/BENCHMARKS.md)

> | clean | 9.49 / 9.54 ms | 9.69 / 9.76 ms | 100+100 | same (diff -0.21, 95% CI -0.22..-0.19) | | rtt50 | 0.09 / 0.19 ms | 0.09 / 0.11 ms | 100+100 | same
>
> — [github.com/Arunjay4213/mosh-rs/blob/4d8ffe08cee6b3aed2e94c093179061…](https://github.com/Arunjay4213/mosh-rs/blob/4d8ffe08cee6b3aed2e94c093179061927079e51/docs/BENCHMARKS.md)

> | clean | 149.4 / 150.1 ms | 149.9 / 150.5 ms | 10+10 | same (diff -0.49, 95% CI -1.28..+0.52) |
>
> — [github.com/Arunjay4213/mosh-rs/blob/4d8ffe08cee6b3aed2e94c093179061…](https://github.com/Arunjay4213/mosh-rs/blob/4d8ffe08cee6b3aed2e94c093179061927079e51/docs/BENCHMARKS.md)

> | clean | 0.90 / 0.93 % | 1.28 / 1.30 % | 6+6 | mosh-rs better (diff -0.38, 95% CI -0.47..-0.26) |
>
> — [github.com/Arunjay4213/mosh-rs/blob/4d8ffe08cee6b3aed2e94c093179061…](https://github.com/Arunjay4213/mosh-rs/blob/4d8ffe08cee6b3aed2e94c093179061927079e51/docs/BENCHMARKS.md)

> All 26 rows came out "same", so the two veth pairs, the alternation and the verdict rule do not favour either column.
>
> — [github.com/Arunjay4213/mosh-rs/blob/4d8ffe08cee6b3aed2e94c093179061…](https://github.com/Arunjay4213/mosh-rs/blob/4d8ffe08cee6b3aed2e94c093179061927079e51/docs/BENCHMARKS.md)

> cpu:     Neoverse-V1 x 8 memory:  30 GiB
>
> — [github.com/Arunjay4213/mosh-rs/blob/4d8ffe08cee6b3aed2e94c093179061…](https://github.com/Arunjay4213/mosh-rs/blob/4d8ffe08cee6b3aed2e94c093179061927079e51/docs/BENCHMARKS.md)

> date:    2026-12-08T17:31:59Z
>
> — [github.com/Arunjay4213/mosh-rs/blob/4d8ffe08cee6b3aed2e94c093179061…](https://github.com/Arunjay4213/mosh-rs/blob/4d8ffe08cee6b3aed2e94c093179061927079e51/docs/BENCHMARKS.md)

> The 1-minute load average was between 1 and 8
>
> — [github.com/Arunjay4213/mosh-rs/blob/4d8ffe08cee6b3aed2e94c093179061…](https://github.com/Arunjay4213/mosh-rs/blob/4d8ffe08cee6b3aed2e94c093179061927079e51/docs/BENCHMARKS.md)

</details>
