# hok (Scoop package manager CLI reimplemented in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Scoop's CLI rewritten in Rust: list, search and bucket list in 50-160 ms instead of 3.6-5.6 s, about level with sfsu.

| | |
|---|---|
| **Beats** | Scoop, the PowerShell command-line package manager for Windows (version not stated); scoop-search and sfsu as other fast replacements |
| **Claimed result** | scoop bucket list 5.610 s vs hok 159.4 ms (35.19 ± 7.38 times faster); scoop list 3.577 s vs hok 48.7 ms (73.39 ± 80.11 times faster; sfsu 58.3 ms, 1.20 ± 1.45 times); scoop search google 3.771 s vs hok 73.0 ms (51.63 ± 7.25 times faster; scoop-search 178.5 ms, 2.44 ± 0.39 times; sfsu 73.7 ms, 1.01 ± 0.44 times) |
| **Workload** | Read-only Scoop commands in a fresh Windows Sandbox with the main and extras buckets added: scoop bucket list, scoop list and scoop search google (Scoop with sqlite_cache enabled for search), each run by hyperfine against the same command in hok and, where they implement it, scoop-search and sfsu |
| **Metric** | wall time (hyperfine mean ± σ, 10 to 62 runs) |
| **Hardware** | AMD Ryzen 5 2600, 32 GB RAM |
| **OS** | Windows 10 (Windows Sandbox) |
| **Toolchain** | hok/dorado 0.1.0-beta.6, scoop-search/main 1.5.0, sfsu/extras 1.14.0, hyperfine from Scoop; Scoop version not stated |
| **Measured** | 2024-10-10 |
| **Last commit** | 2026-12-02 |
| **Platforms** | Windows |
| **Install** | scoop bucket add dorado https://github.com/chawyehsu/dorado, then scoop install dorado/hok |
| **Links** | [repository](https://github.com/chawyehsu/hok) · [documentation](https://docs.rs/libscoop) · [benchmark](https://github.com/chawyehsu/hok/blob/47de5966a77357f592c14c6b9d8156b99c0426c2/README.md) |

## Verdict

The README's hyperfine runs show hok answering the read-only commands in tens to a couple of hundred milliseconds where Scoop's PowerShell takes 3.6 to 5.6 seconds: 35.19x on bucket list, 51.63x on search and 73.39x on list. The gap is real but it is a startup and interpreter gap that any native reimplementation closes: against sfsu, another Rust Scoop replacement, hok is level (1.20 ± 1.45 and 1.01 ± 0.44 times, inside the noise), and only 2.44x ahead of the Go scoop-search.

**Why tier A:** First-party, but the Windows Sandbox scripts that install Scoop, hok, scoop-search, sfsu and hyperfine and run the comparison are in the repository, and the README states the CPU, RAM, OS and the versions of the three replacements. Scoop's own version and hyperfine settings are not stated, and the numbers date from hok 0.1.0-beta.6 (October 2024).

## Use it when

- You script or run Scoop's read-only commands (list, search, bucket list) often and the multi-second PowerShell startup is the cost
- You already use Scoop's directory layout and want a drop-in faster front end for it

## Skip it when

- You already use sfsu or scoop-search, which the same table shows at about the same speed for the commands they cover
- You need every Scoop command; the README marks hok as experimental with interfaces that may change

## How it is fast

Scoop is a set of PowerShell scripts, so every command pays for starting PowerShell and interpreting the scripts before it reads a single manifest. hok is a native binary on its libscoop crate that reads the same buckets and install directories directly.

## What it costs

- Installed from the author's dorado bucket, not Scoop's main buckets
- Pre-1.0 and under heavy development by the README's own warning

## Problems with the evidence

- Numbers are from hok 0.1.0-beta.6 in October 2024 and the README calls them random benchmarks; Scoop's version is not stated
- hok list's ± 80.11 spread means the 73x figure is little more than an order of magnitude; the bucket list and search ratios are tighter
- Only read-only commands were measured; install and update are dominated by downloads either way

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-09</summary>

> Here are some random benchmarks captured in the Windows Sandbox environment on my PC (AMD Ryzen 5 2600, 32G RAM, Windows 10).
>
> — [github.com/chawyehsu/hok/blob/47de5966a77357f592c14c6b9d8156b99c042…](https://github.com/chawyehsu/hok/blob/47de5966a77357f592c14c6b9d8156b99c0426c2/README.md)

> hok/dorado 0.1.0-beta.6 scoop-search/main 1.5.0 sfsu/extras 1.14.0
>
> — [github.com/chawyehsu/hok/blob/47de5966a77357f592c14c6b9d8156b99c042…](https://github.com/chawyehsu/hok/blob/47de5966a77357f592c14c6b9d8156b99c0426c2/README.md)

> Benchmark 1: scoop bucket list   Time (mean ± σ):      5.610 s ±  0.627 s
>
> — [github.com/chawyehsu/hok/blob/47de5966a77357f592c14c6b9d8156b99c042…](https://github.com/chawyehsu/hok/blob/47de5966a77357f592c14c6b9d8156b99c0426c2/README.md)

> Benchmark 2: hok bucket list   Time (mean ± σ):     159.4 ms ±  28.3 ms
>
> — [github.com/chawyehsu/hok/blob/47de5966a77357f592c14c6b9d8156b99c042…](https://github.com/chawyehsu/hok/blob/47de5966a77357f592c14c6b9d8156b99c0426c2/README.md)

> 35.19 ± 7.38 times faster than scoop bucket list
>
> — [github.com/chawyehsu/hok/blob/47de5966a77357f592c14c6b9d8156b99c042…](https://github.com/chawyehsu/hok/blob/47de5966a77357f592c14c6b9d8156b99c0426c2/README.md)

> Benchmark 1: scoop list   Time (mean ± σ):      3.577 s ±  0.043 s
>
> — [github.com/chawyehsu/hok/blob/47de5966a77357f592c14c6b9d8156b99c042…](https://github.com/chawyehsu/hok/blob/47de5966a77357f592c14c6b9d8156b99c0426c2/README.md)

> Benchmark 2: sfsu list   Time (mean ± σ):      58.3 ms ±  30.8 ms
>
> — [github.com/chawyehsu/hok/blob/47de5966a77357f592c14c6b9d8156b99c042…](https://github.com/chawyehsu/hok/blob/47de5966a77357f592c14c6b9d8156b99c0426c2/README.md)

> Benchmark 3: hok list   Time (mean ± σ):      48.7 ms ±  53.2 ms
>
> — [github.com/chawyehsu/hok/blob/47de5966a77357f592c14c6b9d8156b99c042…](https://github.com/chawyehsu/hok/blob/47de5966a77357f592c14c6b9d8156b99c0426c2/README.md)

> 1.20 ± 1.45 times faster than sfsu list    73.39 ± 80.11 times faster than scoop list
>
> — [github.com/chawyehsu/hok/blob/47de5966a77357f592c14c6b9d8156b99c042…](https://github.com/chawyehsu/hok/blob/47de5966a77357f592c14c6b9d8156b99c0426c2/README.md)

> # Benchmarking scoop search (sqlite_cache enabled) Benchmark 1: scoop search google   Time (mean ± σ):      3.771 s ±  0.031 s
>
> — [github.com/chawyehsu/hok/blob/47de5966a77357f592c14c6b9d8156b99c042…](https://github.com/chawyehsu/hok/blob/47de5966a77357f592c14c6b9d8156b99c0426c2/README.md)

> Benchmark 2: scoop-search google   Time (mean ± σ):     178.5 ms ±  14.2 ms
>
> — [github.com/chawyehsu/hok/blob/47de5966a77357f592c14c6b9d8156b99c042…](https://github.com/chawyehsu/hok/blob/47de5966a77357f592c14c6b9d8156b99c0426c2/README.md)

> Benchmark 3: sfsu search google   Time (mean ± σ):      73.7 ms ±  30.1 ms
>
> — [github.com/chawyehsu/hok/blob/47de5966a77357f592c14c6b9d8156b99c042…](https://github.com/chawyehsu/hok/blob/47de5966a77357f592c14c6b9d8156b99c0426c2/README.md)

> Benchmark 4: hok search google   Time (mean ± σ):      73.0 ms ±  10.2 ms
>
> — [github.com/chawyehsu/hok/blob/47de5966a77357f592c14c6b9d8156b99c042…](https://github.com/chawyehsu/hok/blob/47de5966a77357f592c14c6b9d8156b99c0426c2/README.md)

> 1.01 ± 0.44 times faster than sfsu search google     2.44 ± 0.39 times faster than scoop-search google    51.63 ± 7.25 times faster than scoop search google
>
> — [github.com/chawyehsu/hok/blob/47de5966a77357f592c14c6b9d8156b99c042…](https://github.com/chawyehsu/hok/blob/47de5966a77357f592c14c6b9d8156b99c0426c2/README.md)

> scoop install vcredist2022 hyperfine hok scoop-search sfsu
>
> — [github.com/chawyehsu/hok/blob/47de5966a77357f592c14c6b9d8156b99c042…](https://github.com/chawyehsu/hok/blob/47de5966a77357f592c14c6b9d8156b99c0426c2/scripts/benchmark/bench.ps1.template)

</details>
