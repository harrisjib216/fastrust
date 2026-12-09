# dotacat

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟡 stale

> Rust lolcat replacement that starts in 45 ms instead of the Ruby gem's 422 ms.

| | |
|---|---|
| **Beats** | lolcat (the Ruby gem) |
| **Claimed result** | `echo hi \| lolcat` real 0m0.422s vs `echo hi \| dotacat` real 0m0.045s, about 9.4x (derived from page data) |
| **Workload** | Colourise a two-character line (start-up dominated) |
| **Metric** | Wall-clock time (time real) |
| **Measured** | 2020-09 |
| **Last commit** | 2024-09-07 |
| **Platforms** | Linux, macOS and other Unix terminals with truecolor |
| **Install** | cargo install dotacat |
| **Links** | [repository](https://gitlab.scd31.com/sophie/dotacat) · [documentation](https://crates.io/crates/dotacat) · [benchmark](https://gitlab.scd31.com/sophie/dotacat/-/raw/a58267125941d98a1605344ef2ecac2733dd5d54/README.md) |

## Verdict

Piping `echo hi` through each tool took 0.422 s with lolcat and 0.045 s with dotacat, about 9.4x (derived from page data). The gap is almost entirely Ruby interpreter start-up, which is what matters for the author's use in .bashrc; it says nothing about throughput on large input.

**Why tier C:** First-party single `time` runs with no hardware, versions or repetition.

## Use it when

- You run lolcat in a shell start-up file or prompt and feel the delay

## Skip it when

- You already use a native lolcat port (the C lolcat is also fast)

## How it is fast

A small native binary has no interpreter or gem loading to do before printing, which is where lolcat spends nearly all of its 0.4 s on short input.

## What it costs

- Fewer options than the Ruby lolcat (no animation)

## Problems with the evidence

- One `time` run of a two-character input: measures start-up only
- No hardware or versions; not compared with the C lolcat port

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> `dotacat` is meant to be a replacement to `lolcat`.
>
> — [gitlab.scd31.com/sophie/dotacat/-/raw/a58267125941d98a1605344ef2eca…](https://gitlab.scd31.com/sophie/dotacat/-/raw/a58267125941d98a1605344ef2ecac2733dd5d54/README.md)

> $ time echo hi | lolcat real    0m0.422s
>
> — [gitlab.scd31.com/sophie/dotacat/-/raw/a58267125941d98a1605344ef2eca…](https://gitlab.scd31.com/sophie/dotacat/-/raw/a58267125941d98a1605344ef2ecac2733dd5d54/README.md)

> I use lolcat in my `.bashrc` file, so this amount of time is not ideal for me.
>
> — [gitlab.scd31.com/sophie/dotacat/-/raw/a58267125941d98a1605344ef2eca…](https://gitlab.scd31.com/sophie/dotacat/-/raw/a58267125941d98a1605344ef2ecac2733dd5d54/README.md)

> time echo hi | dotacat  real    0m0.045s
>
> — [gitlab.scd31.com/sophie/dotacat/-/raw/a58267125941d98a1605344ef2eca…](https://gitlab.scd31.com/sophie/dotacat/-/raw/a58267125941d98a1605344ef2ecac2733dd5d54/README.md)

</details>
