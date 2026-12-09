# busd (D-Bus broker)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Inter-process communication and messaging middleware](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Pure-Rust D-Bus broker that ties dbus-broker on method calls and beats it on signals (35% faster burst, 67% faster broadcast), far ahead of dbus-daemon.

| | |
|---|---|
| **Beats** | dbus-broker 37 (the D-Bus broker most Linux systems run) and the reference dbus-daemon 1.16.2 |
| **Claimed result** | Method calls: 0.042 s vs dbus-broker 0.044 s (one client, 5.5% less time) and 0.289 s vs 0.289 s (20 clients); signals: burst 0.114 s vs 0.175 s (35% faster), broadcast 0.060 s vs 0.181 s (67% faster, 74% less CPU time); dbus-daemon 0.090 s, 1.067 s, 0.774 s and 1.907 s on the same workloads; with 100 clients each calling its own service busd takes 10% longer |
| **Workload** | 1000 method calls with 16 KiB each by 1 or 20 clients; 40,000 1 KiB signals to one subscriber and 6000 to each of 20; round-trip latencies; each run starts a fresh broker |
| **Metric** | wall-clock time per workload (median of 60 rounds), CPU time, peak memory, p50/p99 latency |
| **Hardware** | AMD Ryzen 7 7840U laptop |
| **OS** | Fedora 44 |
| **Toolchain** | cargo build --release with busd's profile (opt-level "s", fat LTO, codegen-units 1); MSRV 1.89 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Linux (Unix-domain sockets; the comparison needs systemd and journald for dbus-broker) |
| **Install** | cargo install -f busd |
| **Links** | [repository](https://github.com/z-galaxy/busd) · [documentation](https://docs.rs/busd) · [benchmark](https://github.com/z-galaxy/busd/blob/a1bfc6ee9be7588e08bc9504fa587033eb54821f/README.md) |

## Verdict

The README claims parity with dbus-broker on method calls and a lead on signals, and its tables show exactly that: 0.042 s against 0.044 s for 1000 calls by one client, a tie at 0.289 s with 20 clients, and 0.114 s against 0.175 s for a 40,000-signal burst and 0.060 s against 0.181 s for a broadcast to 20 subscribers. The same README says where busd still lags (100 clients with services of their own take 10% longer), so the claim is stated with its limits.

**Why tier A:** First-party, but the comparison harness is in the repository (cargo bench --bench compare), runs 60 rounds against installed brokers, and the README names the CPU and OS while the benches README gives the build profile.

## Use it when

- You need a D-Bus bus for tests, CI or containers and want an easily cross-built pure-Rust broker
- Workloads are signal-heavy (broadcasts to many subscribers)

## Skip it when

- You need a production system bus: the project calls itself alpha and lacks service activation, running as the configured user, SELinux and AppArmor
- Many clients each call their own service, where busd is 10% slower and uses 57% more memory than dbus-broker

## How it is fast

An async broker on zbus that writes several queued signals to a subscriber with each system call, cutting syscalls and CPU time on fan-out.

## What it costs

- Missing feature parity with dbus-broker for system-bus use

## Problems with the evidence

- First-party benchmark on a single laptop
- Alpha software per its own README
- No benchmark date given; the numbers sit in a README updated close to the check date

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> busd is as fast as [dbus-broker], the broker that most systems run, on method calls, faster than it on signals, mostly with less memory than it, and well ahead of [dbus-daemon].
>
> — [github.com/z-galaxy/busd/blob/a1bfc6ee9be7588e08bc9504fa587033eb548…](https://github.com/z-galaxy/busd/blob/a1bfc6ee9be7588e08bc9504fa587033eb54821f/README.md)

> an AMD Ryzen 7 7840U, running Fedora 44, as the medians of 60 rounds:
>
> — [github.com/z-galaxy/busd/blob/a1bfc6ee9be7588e08bc9504fa587033eb548…](https://github.com/z-galaxy/busd/blob/a1bfc6ee9be7588e08bc9504fa587033eb54821f/README.md)

> | busd               |  0.042 s |    0.289 s |                   0.28 s |     7.0 MiB |
>
> — [github.com/z-galaxy/busd/blob/a1bfc6ee9be7588e08bc9504fa587033eb548…](https://github.com/z-galaxy/busd/blob/a1bfc6ee9be7588e08bc9504fa587033eb54821f/README.md)

> | dbus-broker 37     |  0.044 s |    0.289 s |                   0.27 s |     8.1 MiB |
>
> — [github.com/z-galaxy/busd/blob/a1bfc6ee9be7588e08bc9504fa587033eb548…](https://github.com/z-galaxy/busd/blob/a1bfc6ee9be7588e08bc9504fa587033eb54821f/README.md)

> | dbus-daemon 1.16.2 |  0.090 s |    1.067 s |                   1.05 s |     6.5 MiB |
>
> — [github.com/z-galaxy/busd/blob/a1bfc6ee9be7588e08bc9504fa587033eb548…](https://github.com/z-galaxy/busd/blob/a1bfc6ee9be7588e08bc9504fa587033eb54821f/README.md)

> busd takes 5.5% less time than dbus-broker with one client, and as long with 20
>
> — [github.com/z-galaxy/busd/blob/a1bfc6ee9be7588e08bc9504fa587033eb548…](https://github.com/z-galaxy/busd/blob/a1bfc6ee9be7588e08bc9504fa587033eb54821f/README.md)

> | busd               |               0.114 s |         0.060 s |                    0.04 s |     6.3 MiB |
>
> — [github.com/z-galaxy/busd/blob/a1bfc6ee9be7588e08bc9504fa587033eb548…](https://github.com/z-galaxy/busd/blob/a1bfc6ee9be7588e08bc9504fa587033eb54821f/README.md)

> | dbus-broker 37     |               0.175 s |         0.181 s |                    0.16 s |     7.9 MiB |
>
> — [github.com/z-galaxy/busd/blob/a1bfc6ee9be7588e08bc9504fa587033eb548…](https://github.com/z-galaxy/busd/blob/a1bfc6ee9be7588e08bc9504fa587033eb54821f/README.md)

> | dbus-daemon 1.16.2 |               0.774 s |         1.907 s |                    1.88 s |     5.5 MiB |
>
> — [github.com/z-galaxy/busd/blob/a1bfc6ee9be7588e08bc9504fa587033eb548…](https://github.com/z-galaxy/busd/blob/a1bfc6ee9be7588e08bc9504fa587033eb54821f/README.md)

> The burst is 40,000 signals with 1 KiB of data each, to one subscriber, and the broadcast 6000 of them to each of 20 subscribers: busd gets the burst through 35% faster than dbus-broker, and the broadcast 67% faster, with 74% less CPU time
>
> — [github.com/z-galaxy/busd/blob/a1bfc6ee9be7588e08bc9504fa587033eb548…](https://github.com/z-galaxy/busd/blob/a1bfc6ee9be7588e08bc9504fa587033eb54821f/README.md)

> with 100 clients, each calling a service of its own, it takes 10% longer, with 14% more CPU time and 57% more memory.
>
> — [github.com/z-galaxy/busd/blob/a1bfc6ee9be7588e08bc9504fa587033eb548…](https://github.com/z-galaxy/busd/blob/a1bfc6ee9be7588e08bc9504fa587033eb54821f/README.md)

> `cargo bench` builds them: with busd's release profile (opt-level "s", fat LTO and one codegen unit)
>
> — [github.com/z-galaxy/busd/blob/a1bfc6ee9be7588e08bc9504fa587033eb548…](https://github.com/z-galaxy/busd/blob/a1bfc6ee9be7588e08bc9504fa587033eb54821f/benches/README.md)

</details>
