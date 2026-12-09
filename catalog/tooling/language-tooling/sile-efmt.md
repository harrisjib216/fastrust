# efmt (Erlang code formatter)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Erlang code formatter written in Rust; formatted the OTP 24 source tree 3x faster than erlfmt in a 2021 run.

| | |
|---|---|
| **Beats** | erlfmt, the WhatsApp Erlang formatter written in Erlang (version not stated), on Erlang/OTP 24 with the JIT |
| **Claimed result** | Formatting all 3,737 .erl files in the OTP 24.1 source: erlfmt 17.30 s wall (97.73 s user) vs efmt --parallel 5.84 s wall (43.88 s user), 3.0x faster in wall time (derived from page data). |
| **Workload** | Formatting every *.erl file (3,737 files) in the otp_src_24.1 tarball, output discarded |
| **Metric** | wall time (s), user CPU time (s); one run |
| **Hardware** | 11th Gen Intel Core i7-1185G7 @ 3.00GHz |
| **OS** | Linux 5.10.16.3-microsoft-standard-WSL2 |
| **Toolchain** | Erlang/OTP 24 (erts-12.1, JIT) for erlfmt; efmt build not stated |
| **Measured** | 2021-11 |
| **Last commit** | 2026-08-30 |
| **Platforms** | Linux x86_64 and arm64 (static musl) and Apple Silicon release binaries; other targets through cargo install |
| **Install** | cargo install efmt |
| **Links** | [repository](https://github.com/sile/efmt) · [documentation](https://docs.rs/efmt) · [benchmark](https://github.com/sile/efmt/blob/c9f68e8d326ae998832b6167aba99ab4dedc9f21/README.md) |

## Verdict

The one published run formatted the 3,737 .erl files of OTP 24.1 in 5.84 s against erlfmt's 17.30 s (3.0x), using less than half the CPU time. It dates from November 2021, names no versions of either formatter and was run under WSL2; both tools have changed since, so treat it as directional.

**Why tier C:** First-party single timing with the CPU, kernel and Erlang version stated and commands shown, but no efmt or erlfmt version and no repeats.

## Use it when

- You format large Erlang code bases in CI or pre-commit hooks and erlfmt's run time matters
- You want a formatter binary that does not need an Erlang installation

## Skip it when

- Your code relies on parse transforms or macros from include files, which efmt does not process
- Your project has standardized on erlfmt's style: the efmt author calls its style much different and recommends erlfmt to those who like that style

## How it is fast

A native Rust parser and pretty-printer with no BEAM start-up, formatting files in parallel with --parallel; erlfmt runs on the BEAM and spent more than twice the CPU time on the same files.

## What it costs

- Only UTF-8 files are supported
- Macros defined in included files are expanded to dummy atoms rather than resolved

## Problems with the evidence

- A single 2021 run under WSL2; neither formatter's version is given and both have released many versions since
- efmt was run with --parallel; erlfmt's 97.73 s of user time on 17.30 s wall shows it also used several cores
- efmt was pre-1.0 at the time and its README warns its style may still change

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-08</summary>

> The following benchmark compares the time to format all "*.erl" files contained in the OTP-24 source distribution.
>
> — [github.com/sile/efmt/blob/c9f68e8d326ae998832b6167aba99ab4dedc9f21/…](https://github.com/sile/efmt/blob/c9f68e8d326ae998832b6167aba99ab4dedc9f21/README.md)

> Linux TABLET-GC0A6KVD 5.10.16.3-microsoft-standard-WSL2
>
> — [github.com/sile/efmt/blob/c9f68e8d326ae998832b6167aba99ab4dedc9f21/…](https://github.com/sile/efmt/blob/c9f68e8d326ae998832b6167aba99ab4dedc9f21/README.md)

> model name      : 11th Gen Intel(R) Core(TM) i7-1185G7 @ 3.00GHz
>
> — [github.com/sile/efmt/blob/c9f68e8d326ae998832b6167aba99ab4dedc9f21/…](https://github.com/sile/efmt/blob/c9f68e8d326ae998832b6167aba99ab4dedc9f21/README.md)

> // Downloads OTP source code. There are 3,737 "*.erl" files.
>
> — [github.com/sile/efmt/blob/c9f68e8d326ae998832b6167aba99ab4dedc9f21/…](https://github.com/sile/efmt/blob/c9f68e8d326ae998832b6167aba99ab4dedc9f21/README.md)

> // Erlang version: Erlang/OTP 24 [erts-12.1] [source] [64-bit] [smp:8:8] [ds:8:8:10] [async-threads:1] [jit]
>
> — [github.com/sile/efmt/blob/c9f68e8d326ae998832b6167aba99ab4dedc9f21/…](https://github.com/sile/efmt/blob/c9f68e8d326ae998832b6167aba99ab4dedc9f21/README.md)

> // erlfmt: 17.30s $ time erlfmt (find . -name '*.erl') > /dev/null 2> /dev/null ________________________________________________________ Executed in   17.30 secs    usr time   97.73 secs
>
> — [github.com/sile/efmt/blob/c9f68e8d326ae998832b6167aba99ab4dedc9f21/…](https://github.com/sile/efmt/blob/c9f68e8d326ae998832b6167aba99ab4dedc9f21/README.md)

> // efmt: 5.84s $ time efmt --parallel $(find . -name '*.erl') > /dev/null 2> /dev/null ________________________________________________________ Executed in    5.84 secs    usr time   43.88 secs
>
> — [github.com/sile/efmt/blob/c9f68e8d326ae998832b6167aba99ab4dedc9f21/…](https://github.com/sile/efmt/blob/c9f68e8d326ae998832b6167aba99ab4dedc9f21/README.md)

> Perhaps some parts of the `efmt` style will change in future releases until it releases v1.
>
> — [github.com/sile/efmt/blob/c9f68e8d326ae998832b6167aba99ab4dedc9f21/…](https://github.com/sile/efmt/blob/c9f68e8d326ae998832b6167aba99ab4dedc9f21/README.md)

> - Only supports UTF-8 files - Doesn't process parse transforms
>
> — [github.com/sile/efmt/blob/c9f68e8d326ae998832b6167aba99ab4dedc9f21/…](https://github.com/sile/efmt/blob/c9f68e8d326ae998832b6167aba99ab4dedc9f21/README.md)

> I think the formatting style of `efmt` is much different from `erlfmt`.
>
> — [github.com/sile/efmt/blob/c9f68e8d326ae998832b6167aba99ab4dedc9f21/…](https://github.com/sile/efmt/blob/c9f68e8d326ae998832b6167aba99ab4dedc9f21/README.md)

</details>
