# RustScan (port scanner that hands open ports to Nmap)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Security scanning and forensics](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `GPL-3.0-only` · 🟢 active

> Fast TCP connect port discovery that pipes open ports into Nmap; its '65k ports in 3 seconds' and '17 minutes to 19 seconds' claims are unmeasured or GIF-only.

| | |
|---|---|
| **Beats** | Nmap scanning all 65,535 ports itself (flags, version and network not stated) |
| **Claimed result** | README of v1.10.0: 'Turns a 17 minutes Nmap scan into 19 seconds'; GIF timings, Nmap with RustScan 39 seconds vs Nmap alone 17 minutes and 41 seconds; 'Scans all 65k ports in 8 seconds (on 10k batch size)'. Current README: 'Scans all 65k ports in 3 seconds' and '3 seconds at its fastest'. The GIF pair is about 27x (derived from page data). |
| **Workload** | Discovering open TCP ports among all 65,535 on one host and then running Nmap on them, against Nmap scanning every port itself; host, network and Nmap options not stated |
| **Metric** | time |
| **Measured** | 2020-09 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Linux, macOS and Windows; packaged for Arch, Kali and others, and as a Docker image |
| **Install** | cargo install rustscan, pacman -S rustscan, a release binary, or the Docker image |
| **Links** | [repository](https://github.com/RustScan/RustScan) · [documentation](https://github.com/RustScan/RustScan/blob/master/README.md) · [benchmark](https://github.com/RustScan/RustScan/blob/64cac6e0fabfa04164c66bab87befd903b2066bb/README.md) |

## Verdict

The only comparison with Nmap RustScan has published is a 2020 pair of GIFs, 39 seconds with RustScan against 17 minutes and 41 seconds for Nmap alone, with no Nmap flags, target or network given; it was dropped from the README in 2.0. The current '65k ports in 3 seconds' is not compared with anything, is not backed by a published run, and is a best case: the README itself calls it 'at its fastest', and the defaults are 4,500 ports per batch with a 1.5 second timeout. Finding open ports with a wide connect scan and only then running Nmap on them is a sensible way to save time, but how much depends on the network and the Nmap options, not on Rust.

**Why tier D:** First-party, from GIF timings and README headlines: no commands, Nmap flags, versions, target or network conditions, and no repeated measurements. The CI benchmark compares RustScan builds with each other on loopback, never with Nmap.

## Use it when

- CTFs and lab hosts on a fast, reliable network, where wide parallel connect scans finish quickly and you want Nmap's -sV/-sC on the open ports only
- You want an automatic hand-off of discovered ports to Nmap without copying them by hand

## Skip it when

- Slow, lossy or rate-limited networks and filtered hosts, where large batches drop or time out and accuracy suffers unless you slow it down
- Authorized tests that need SYN scans, UDP, OS detection or careful rate control, which Nmap (or masscan for very wide ranges) does itself
- Any scan you are not explicitly authorized to run: tens of thousands of simultaneous connections are noisy and easily flagged

## How it is fast

It opens TCP connections to thousands of ports at once on an async runtime (4,500 per batch by default, up to all 65,535 if the open-file limit allows), treats anything that doesn't answer within the timeout as closed, and then runs Nmap only on the ports that answered, so Nmap's slower probing and scripts never touch the closed ones. Nmap can be tuned to do similar wide discovery itself (for example with --min-rate), which the comparison doesn't account for.

## What it costs

- Large batches need a high open-file limit and can overwhelm slow links or trip intrusion detection
- TCP connect scans only for discovery; service detection still comes from Nmap

## Problems with the evidence

- The only Nmap comparison is a 2020 GIF pair with no Nmap flags, target or network stated, removed from the README in v2.0
- The 3-second figure is a best case ('at its fastest') with no published measurement; defaults are 4,500-port batches with a 1,500 ms timeout
- Port-scan time depends mostly on the network, the target's filtering and the open-file limit, so any single figure transfers poorly
- The CI scan benchmark compares RustScan builds against each other on loopback, never against Nmap

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-08</summary>

> Turns a 17 minutes Nmap scan into 19 seconds.
>
> — [github.com/RustScan/RustScan/blob/64cac6e0fabfa04164c66bab87befd903…](https://github.com/RustScan/RustScan/blob/64cac6e0fabfa04164c66bab87befd903b2066bb/README.md)

> <td><b>39 seconds</b></td>
>
> — [github.com/RustScan/RustScan/blob/64cac6e0fabfa04164c66bab87befd903…](https://github.com/RustScan/RustScan/blob/64cac6e0fabfa04164c66bab87befd903b2066bb/README.md)

> <td><b>17 minutes and 41 seconds</b></td>
>
> — [github.com/RustScan/RustScan/blob/64cac6e0fabfa04164c66bab87befd903…](https://github.com/RustScan/RustScan/blob/64cac6e0fabfa04164c66bab87befd903b2066bb/README.md)

> This is an older gif. RustScan's current top speed is 3 seconds for all 65k ports. This gif is 26 seconds.
>
> — [github.com/RustScan/RustScan/blob/64cac6e0fabfa04164c66bab87befd903…](https://github.com/RustScan/RustScan/blob/64cac6e0fabfa04164c66bab87befd903b2066bb/README.md)

> - Scans all 65k ports in **8 seconds** (on 10k batch size).
>
> — [github.com/RustScan/RustScan/blob/64cac6e0fabfa04164c66bab87befd903…](https://github.com/RustScan/RustScan/blob/64cac6e0fabfa04164c66bab87befd903b2066bb/README.md)

> The Modern Port Scanner. **Find ports quickly (3 seconds at its fastest)**.
>
> — [github.com/RustScan/RustScan/blob/f90c1f12f64209ccd32efeb8e4e0080de…](https://github.com/RustScan/RustScan/blob/f90c1f12f64209ccd32efeb8e4e0080de8f7e5de/README.md)

> - Scans all 65k ports in **3 seconds**.
>
> — [github.com/RustScan/RustScan/blob/f90c1f12f64209ccd32efeb8e4e0080de…](https://github.com/RustScan/RustScan/blob/f90c1f12f64209ccd32efeb8e4e0080de8f7e5de/README.md)

> #[arg(short, long, default_value = "4500")]     pub batch_size: usize,      /// The timeout in milliseconds before a port is assumed to be closed.     #[arg(short, long, default_value = "1500")]     pub timeout: u32,
>
> — [github.com/RustScan/RustScan/blob/f90c1f12f64209ccd32efeb8e4e0080de…](https://github.com/RustScan/RustScan/blob/f90c1f12f64209ccd32efeb8e4e0080de8f7e5de/src/input.rs)

> It builds the change and its base in release mode, scans listeners that it opens on 127.0.0.1 inside the runner, checks that both builds find the same open ports, and adds a comparison table to the job summary.
>
> — [github.com/RustScan/RustScan/blob/f90c1f12f64209ccd32efeb8e4e0080de…](https://github.com/RustScan/RustScan/blob/f90c1f12f64209ccd32efeb8e4e0080de8f7e5de/contributing.md)

</details>
