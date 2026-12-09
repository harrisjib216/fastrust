# xstream (xstream-util)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> Splits a stream on a delimiter and pipes each chunk to a child process; its 30% win over xargs is a toy run with unequal pipelines, and the author now recommends GNU parallel.

| | |
|---|---|
| **Beats** | xargs -0I@ with a bash -c pipeline per item |
| **Claimed result** | 1001 streams (~50M total): xstream 0:09.58 elapsed vs xargs 0:14.52; user 10.21s vs 15.72s; '30% speed up' |
| **Workload** | Splitting a null-delimited 50 MB stream of 1001 integer lists and summing each with paste \| bc in a child process |
| **Metric** | elapsed, user and system time |
| **Last commit** | 2026-05-29 |
| **Platforms** | Unix-like systems |
| **Install** | cargo install xstream-util |
| **Links** | [repository](https://github.com/erikbrinkman/xstream) · [documentation](https://docs.rs/xstream-util) · [benchmark](https://github.com/erikbrinkman/xstream/blob/c60197a8585b817633fde9fd635c81137636fc93/README.md) |

## Verdict

The 9.58 s vs 14.52 s (the README's '30% speed up') comes from one toy run whose two pipelines differ: xargs passes each 50 KB chunk as a command-line argument through a here-string plus head, while xstream pipes it on stdin. The author has since deprecated the tool and points users to GNU parallel --pipe.

**Why tier C:** First-party, single /usr/bin/time run on an unstated machine; commands are given.

## Use it when

- Existing scripts already depend on it to pipe delimited chunks to child processes' stdin and GNU parallel is not available

## Skip it when

- Starting new work: the author deprecated it in favor of parallel --pipe

## How it is fast

Streams each section into a child's stdin rather than passing it as an argument, avoiding argument-size limits and the extra here-string and head processing the xargs version needs.

## What it costs

- Deprecated and read-only

## Problems with the evidence

- The xargs command does extra work (here-string, head -n-1) that the xstream command does not
- One run, machine unstated

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> | `xstream` | 10.21s |  1.67s | 0:09.58 |
>
> — [github.com/erikbrinkman/xstream/blob/c60197a8585b817633fde9fd635c81…](https://github.com/erikbrinkman/xstream/blob/c60197a8585b817633fde9fd635c81137636fc93/README.md)

> | `xargs`   | 15.72s |  2.85s | 0:14.52 |
>
> — [github.com/erikbrinkman/xstream/blob/c60197a8585b817633fde9fd635c81…](https://github.com/erikbrinkman/xstream/blob/c60197a8585b817633fde9fd635c81137636fc93/README.md)

> This benchmark is a toy example, but `xstream` already provides a 30% speed up when each stream is only 50k.
>
> — [github.com/erikbrinkman/xstream/blob/c60197a8585b817633fde9fd635c81…](https://github.com/erikbrinkman/xstream/blob/c60197a8585b817633fde9fd635c81137636fc93/README.md)

> | time xargs -0I@ bash -c '<<< "@" head -n-1 | paste -sd+ | bc' > /dev/null
>
> — [github.com/erikbrinkman/xstream/blob/c60197a8585b817633fde9fd635c81…](https://github.com/erikbrinkman/xstream/blob/c60197a8585b817633fde9fd635c81137636fc93/README.md)

> | time xstream -0 -w '' -- bash -c 'paste -sd+ | bc' > /dev/null
>
> — [github.com/erikbrinkman/xstream/blob/c60197a8585b817633fde9fd635c81…](https://github.com/erikbrinkman/xstream/blob/c60197a8585b817633fde9fd635c81137636fc93/README.md)

> the following simple benchmark compares generating 1001 streams of integers and summing them with `bc`.
>
> — [github.com/erikbrinkman/xstream/blob/c60197a8585b817633fde9fd635c81…](https://github.com/erikbrinkman/xstream/blob/c60197a8585b817633fde9fd635c81137636fc93/README.md)

> This stream is roughly 50M, making each stream roughly 50k.
>
> — [github.com/erikbrinkman/xstream/blob/c60197a8585b817633fde9fd635c81…](https://github.com/erikbrinkman/xstream/blob/c60197a8585b817633fde9fd635c81137636fc93/README.md)

> > **ℹ️ This project is deprecated and no longer maintained.**
>
> — [github.com/erikbrinkman/xstream/blob/c60197a8585b817633fde9fd635c81…](https://github.com/erikbrinkman/xstream/blob/c60197a8585b817633fde9fd635c81137636fc93/README.md)

</details>
