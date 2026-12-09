# WarpParse (log parsing and ETL engine, against Vector and Logstash)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Streaming, logging and analytics servers](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Rust log-parsing ETL engine with its own WPL/OML rule languages: 1.6-7.7x Vector's parse throughput on 8 vCPUs, partly by using more cores.

| | |
|---|---|
| **Beats** | Vector 0.49.0 (VRL parse_regex, or built-in parsers) and Logstash 9.2.3, official release binaries with default configuration |
| **Claimed result** | AWS c5a.2xlarge (AMD EPYC 7R32, 8 vCPU), parse only, EPS: Nginx File -> BlackHole 810,100 vs Vector-VRL 211,250 (3.83x), Logstash 106,382; TCP -> BlackHole 765,800 vs 492,200 (1.56x); APT 3K File -> BlackHole 129,700 vs 16,901 (7.67x); Sysmon JSON 153,000 vs 38,196 (4.01x); mixed 270,000 vs 80,555 (3.35x); Nginx TCP -> File 377,600 vs 18,600 (20.30x). README: 2~6x |
| **Workload** | Parsing (and parse plus transform) of Nginx, AWS ELB, Sysmon JSON, APT threat and mixed logs from a file or TCP into a black-hole or file sink |
| **Metric** | events per second, single run to a fixed event count |
| **Hardware** | AWS EC2 c5a.2xlarge: AMD EPYC 7R32, 8 vCPU, 16 GiB, gp3 EBS |
| **OS** | Ubuntu 24.04 LTS |
| **Toolchain** | Official release builds: WarpParse 0.12.0 (v0.12.0-alpha, 2ba6e55), Vector 0.49.0, Logstash 9.2.3 |
| **Last commit** | 2026-06-29 |
| **Platforms** | Linux and macOS release binaries |
| **Install** | curl -sSf https://get.warpparse.ai/inst-x.sh \| bash -s -- wparse |
| **Links** | [repository](https://github.com/wp-labs/warp-parse) · [benchmark](https://github.com/wp-labs/wp-examples/blob/052a4dfba8a8a91f52f740cb4dfdabf2ec1a5e9a/benchmark/report/report_linux_en.md) |

## Verdict

On an 8-vCPU c5a.2xlarge, WarpParse 0.12.0 parsed logs into a black-hole sink at 1.56x-7.67x Vector's events per second (Nginx 810,100 vs 211,250 EPS from file; APT threat logs 129,700 vs 16,901) and well ahead of Logstash, matching the README's 2-6x. Part of the lead is parallelism: on Nginx it used 626% CPU against Vector's 292%. The 10-20x TCP-to-file multipliers are not a parsing result: Vector's file sink stalled near 17,000-18,600 EPS at about 1.3-1.7 cores while Logstash managed 147,058, pointing to a default-sink bottleneck.

**Why tier A:** First-party, but the report pins every engine's version, tag and commit, the instance type, CPU, storage and OS, and the scripts live in the public wp-examples repository; results are single runs.

## Use it when

- High-volume log parsing on a single node where Vector or Logstash is CPU-bound
- Long, complex security logs, where its lead was largest

## Skip it when

- You rely on Vector's or Logstash's connector ecosystem and VRL or Grok rules
- CPU budget per event matters more than peak throughput

## How it is fast

Parsing rules are written in its WPL DSL rather than as general regular expressions or VRL scripts, and the engine spreads parsing across all cores; on the Nginx file test it used 626% CPU against Vector's 292%.

## What it costs

- New rule languages instead of regex, Grok or VRL

## Problems with the evidence

- Single runs, default configurations; Vector's file-sink numbers look bottlenecked
- Measured WarpParse 0.12.0; current releases are newer
- Rules had to be rewritten in WPL/OML for the comparison

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> EPS (Events Per Second) significantly surpasses Vector across multiple scenarios, with 2~6x performance advantages in core scenarios like fixed rate and large logs
>
> — [github.com/wp-labs/warp-parse/blob/fac7cd9c2c1ebea5e350511f87c1382e…](https://github.com/wp-labs/warp-parse/blob/fac7cd9c2c1ebea5e350511f87c1382edbfd0006/README.md)

> *   **WarpParse**: 0.12.0 *   **Vector**: 0.49.0 *   **Logstash**: 9.2.3
>
> — [github.com/wp-labs/wp-examples/blob/052a4dfba8a8a91f52f740cb4dfdabf…](https://github.com/wp-labs/wp-examples/blob/052a4dfba8a8a91f52f740cb4dfdabf2ec1a5e9a/benchmark/report/report_linux_en.md)

> - **Instance Type**: c5a.2xlarge - **Operating System**: Ubuntu 24.04 LTS
>
> — [github.com/wp-labs/wp-examples/blob/052a4dfba8a8a91f52f740cb4dfdabf…](https://github.com/wp-labs/wp-examples/blob/052a4dfba8a8a91f52f740cb4dfdabf2ec1a5e9a/benchmark/report/report_linux_en.md)

> - **CPU**: 8 vCPU - **CPU Model**: AMD EPYC 7R32 - **Memory**: 16 GiB
>
> — [github.com/wp-labs/wp-examples/blob/052a4dfba8a8a91f52f740cb4dfdabf…](https://github.com/wp-labs/wp-examples/blob/052a4dfba8a8a91f52f740cb4dfdabf2ec1a5e9a/benchmark/report/report_linux_en.md)

> | **WarpParse** | File -> BlackHole | **810,100** | 184.65 | 626% / 639%    | 115 MB / 314 MB | **3.83x** | | Vector-VRL    | File -> BlackHole | 211,250     | 48.15  | 292% / 305%    | 148 MB / 153 MB | 1.0x     | | Vector-Fixed  | File -> BlackHole | 170,666     | 38.90  | 431% / 451%    | 141 MB / 151 MB | 0.81x    | | Logstash | File -> BlackHole | 106,382 | 24.25 | 436% / 461% | 1144 MB / 117…
>
> — [github.com/wp-labs/wp-examples/blob/052a4dfba8a8a91f52f740cb4dfdabf…](https://github.com/wp-labs/wp-examples/blob/052a4dfba8a8a91f52f740cb4dfdabf2ec1a5e9a/benchmark/report/report_linux_en.md)

> | **WarpParse** | TCP -> File       | **377,600** | 86.07  | 645% / 673%    | 221 MB / 444 MB | **20.30x** | | Vector-VRL    | TCP -> File       | 18,600      | 4.24   | 133% / 135%    | 122 MB / 126 MB | 1.0x     | | Vector-Fixed  | TCP -> File       | 17,300      | 3.94   | 148% / 156%    | 115 MB / 119 MB | 0.93x    | | Logstash | TCP -> File | 147,058 | 33.52 | 465% / 476% | 1148 MB / 1186 MB …
>
> — [github.com/wp-labs/wp-examples/blob/052a4dfba8a8a91f52f740cb4dfdabf…](https://github.com/wp-labs/wp-examples/blob/052a4dfba8a8a91f52f740cb4dfdabf2ec1a5e9a/benchmark/report/report_linux_en.md)

> | **WarpParse** | File -> BlackHole | **153,000** | 143.87 | 700% / 749%    | 217 MB / 338 MB | **4.01x** | | Vector  | File -> BlackHole | 38,196      | 35.92  | 482% / 518%    | 167 MB / 175 MB | 1.0x |
>
> — [github.com/wp-labs/wp-examples/blob/052a4dfba8a8a91f52f740cb4dfdabf…](https://github.com/wp-labs/wp-examples/blob/052a4dfba8a8a91f52f740cb4dfdabf2ec1a5e9a/benchmark/report/report_linux_en.md)

> | **WarpParse** | File -> BlackHole | **129,700** | 438.71 | 535% / 543%    | 273 MB / 295 MB | **7.67x** | | Vector    | File -> BlackHole | 16,901      | 57.17  | 692% / 730%    | 175 MB / 180 MB | 1.0x     |
>
> — [github.com/wp-labs/wp-examples/blob/052a4dfba8a8a91f52f740cb4dfdabf…](https://github.com/wp-labs/wp-examples/blob/052a4dfba8a8a91f52f740cb4dfdabf2ec1a5e9a/benchmark/report/report_linux_en.md)

> | **WarpParse** | File -> BlackHole | **270,000** | 223.25 | 726% / 757%    | 240 MB / 348 MB | **3.35x** | | Vector-VRL    | File -> BlackHole | 80,555      | 66.61  | 780% / 796%    | 177 MB / 187 MB | 1.0x     |
>
> — [github.com/wp-labs/wp-examples/blob/052a4dfba8a8a91f52f740cb4dfdabf…](https://github.com/wp-labs/wp-examples/blob/052a4dfba8a8a91f52f740cb4dfdabf2ec1a5e9a/benchmark/report/report_linux_en.md)

>     - Default single run.
>
> — [github.com/wp-labs/wp-examples/blob/052a4dfba8a8a91f52f740cb4dfdabf…](https://github.com/wp-labs/wp-examples/blob/052a4dfba8a8a91f52f740cb4dfdabf2ec1a5e9a/benchmark/report/report_linux_en.md)

</details>
