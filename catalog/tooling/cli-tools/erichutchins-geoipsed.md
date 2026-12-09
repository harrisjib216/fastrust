# geoipsed / justips (IP address extraction and geolocation decoration)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Unlicense OR MIT` · 🟢 active

> IP extractor/geolocation decorator for logs: justips 7.2x faster than single-file ripgrep, but its factors conflict and lack a machine.

| | |
|---|---|
| **Beats** | ripgrep (rg -ao with an IPv4/IPv6 regex) and a Python re.sub() IP decorator |
| **Claimed result** | 1.7GB Suricata log (30.7M IPs): justips 857ms (~2 GiB/s) vs ripgrep 6.17s (README: 7.2x) vs Python re 431s; elsewhere: '~45% faster than ripgrep', '~100x faster than Python implementations' (docs: '~60x') |
| **Workload** | Extracting (and validating) every IPv4/IPv6 address from a 1.7GB, 15.4M-line Suricata log |
| **Metric** | wall time |
| **Last commit** | 2026-03-08 |
| **Platforms** | Any Rust target with MaxMind/IP2Location/IPinfo MMDB files |
| **Install** | cargo install geoipsed (cargo install justips) |
| **Links** | [repository](https://github.com/erichutchins/geoipsed) · [documentation](https://docs.rs/geoipsed) · [benchmark](https://github.com/erichutchins/geoipsed/blob/33736cb655a5d8c041e030ce6cd3da8eccee21cb/README.md) |

## Verdict

The only table times justips, the parallel mmap extractor, at 857ms against single-file ripgrep at 6.17s (7.2x) and Python at 431s on a 1.7GB log; geoipsed itself, the geolocation tool the crate is named for, has no measured row. The same README also says justips is '~45% faster than ripgrep', and the Python factor is given as '~100x' in the README and '~60x' in the docs. Faster than ripgrep and Python is plausible, but the size of the win is not pinned down and no machine is named.

**Why tier C:** First-party README table with no hardware, OS, toolchain or harness for the tool comparison, and inconsistent headline factors across pages.

## Use it when

- Pulling or geolocating IP addresses from large logs on the command line

## Skip it when

- You need general pattern search: ripgrep is the general tool
- You need a reproducible throughput figure

## How it is fast

A compile-time DFA from regex-automata that matches and validates IP addresses in one pass, and in justips memory-mapped files split across Rayon threads.

## What it costs

- IP addresses only

## Problems with the evidence

- No hardware or ripgrep version stated
- justips is parallel within a file while ripgrep searches a single file on one thread
- README (~45%, ~100x) and docs (~60x, 7x) give different factors
- geoipsed itself is not in the timing table

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Benchmarked against a **1.7GB Suricata log** (15.4M lines, 30.7M IP matches):
>
> — [github.com/erichutchins/geoipsed/blob/33736cb655a5d8c041e030ce6cd3d…](https://github.com/erichutchins/geoipsed/blob/33736cb655a5d8c041e030ce6cd3da8eccee21cb/README.md)

> | **`justips`** | **Parallel mmap + DFA** | **857ms** | **~2 GiB/s** | **7.2x** | | `ripgrep` | `rg -ao` (v4/v6 regex) | 6.17s | ~275 MiB/s | Baseline | | Python (`re`) | `IPRE.sub()` (baseline) | 431s | ~4 MiB/s | 0.01x |
>
> — [github.com/erichutchins/geoipsed/blob/33736cb655a5d8c041e030ce6cd3d…](https://github.com/erichutchins/geoipsed/blob/33736cb655a5d8c041e030ce6cd3da8eccee21cb/README.md)

> `justips` is a specialized, zero-dependency version of the extraction engine that is ~45% faster than `ripgrep` for finding IPs.
>
> — [github.com/erichutchins/geoipsed/blob/33736cb655a5d8c041e030ce6cd3d…](https://github.com/erichutchins/geoipsed/blob/33736cb655a5d8c041e030ce6cd3da8eccee21cb/README.md)

> - ~100x faster than Python implementations
>
> — [github.com/erichutchins/geoipsed/blob/33736cb655a5d8c041e030ce6cd3d…](https://github.com/erichutchins/geoipsed/blob/33736cb655a5d8c041e030ce6cd3da8eccee21cb/README.md)

> - ~60x faster than Python implementations (benchmarked with hyperfine)
>
> — [github.com/erichutchins/geoipsed/blob/33736cb655a5d8c041e030ce6cd3d…](https://github.com/erichutchins/geoipsed/blob/33736cb655a5d8c041e030ce6cd3da8eccee21cb/docs/src/index.md)

> Benchmarked at **857ms** on 1.7GB Suricata logs (7x faster than ripgrep).
>
> — [github.com/erichutchins/geoipsed/blob/33736cb655a5d8c041e030ce6cd3d…](https://github.com/erichutchins/geoipsed/blob/33736cb655a5d8c041e030ce6cd3da8eccee21cb/docs/src/subcrates.md)

> Uses parallel mmap + rayon for maximum throughput on files
>
> — [github.com/erichutchins/geoipsed/blob/33736cb655a5d8c041e030ce6cd3d…](https://github.com/erichutchins/geoipsed/blob/33736cb655a5d8c041e030ce6cd3da8eccee21cb/docs/src/subcrates.md)

</details>
