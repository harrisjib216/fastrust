# Rustfst (weighted finite-state transducers)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Language detection, tokenization, spelling and hyphenation](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> A Rust port of OpenFst whose 2019 benchmarks beat OpenFst on every linear FST operation measured, by about 2x to 10x on the algorithm and 1.2x to 1.7x end to end.

| | |
|---|---|
| **Beats** | OpenFst, the C++ weighted finite-state transducer library and its fst* command-line tools (1.7.2 in the repository's build script) |
| **Claimed result** | Algorithm time in seconds on an 82.53 MB G.fst, OpenFst vs Rustfst (C++ vs Rust functions): arcsort ilabel 0.125 vs 0.035; invert 0.190 vs 0.020; project 0.179 vs 0.027; reverse 1.297 vs 0.573. Including parsing and serialization: arcsort 1.447 vs 1.084, invert 1.815 vs 1.113, reverse 2.954 vs 1.765. CLI tools, mean wall time: fstarcsort 1.383 vs 1.195, fstmap arc_sum 2.406 vs 1.469, fstreverse 2.939 vs 1.878. About 2.3x to 9.5x on the algorithms and 1.2x to 1.7x end to end (derived from page data). README: 'Rustfst is faster on all those algorithms' |
| **Workload** | Load the 82.53 MB Kaldi ASpIRE chain model grammar FST (G.fst), run one linear FST algorithm (arcsort, invert, map with several mappers, project, reverse, and others), and serialize the result; 3 warm-up rounds and 10 timed runs, both as library calls (OpenFst C++ vs Rustfst Rust) and through the command-line tools. |
| **Metric** | time |
| **Hardware** | x86_64 machine (CPU not identified) |
| **OS** | macOS (Darwin 16.7.0) |
| **Toolchain** | Workspace release profile with lto = true and panic = abort; OpenFst built with -O3 by the repository script; rustc version not stated |
| **Measured** | 2019-07-04 |
| **Last commit** | 2026-04-21 |
| **Platforms** | Any Rust target; Python bindings (rustfst-python) and a C FFI |
| **Install** | cargo add rustfst (pip install rustfst-python for Python) |
| **Links** | [repository](https://github.com/garvys-org/rustfst) · [documentation](https://docs.rs/rustfst) · [benchmark](https://github.com/garvys-org/rustfst/blob/8e1391df1ef3dfb85e309dd4ee8af45251d28c9f/bench_results/bench_funct_80.md) |

## Verdict

The published runs do show Rustfst ahead of OpenFst on every operation they cover, by 2.3x to 9.5x on the algorithm alone and about 1.2x to 1.7x end to end once parsing and serialization of an 82.53 MB Kaldi grammar FST are included (derived from page data). But they date from July 2019, ran on a macOS 10.12 machine, and cover only the cheap linear operations (arcsort, invert, map, project, reverse and similar), not composition, determinization, minimization or shortest path, where speech pipelines spend their time.

**Why tier C:** First-party; the C++ and Rust benchmark programs and the OpenFst build script are in the repository and the input FST is named, but the machine is only identified as an x86_64 Darwin 16.7 system and the results are seven years old.

## Use it when

- You load, transform and save large FSTs (Kaldi or Vosk graphs, text normalization grammars) from Rust or Python and want OpenFst-compatible files
- You want weighted FSTs without a C++ toolchain

## Skip it when

- Your time goes to composition, determinization, minimization or shortest path: the published benchmark does not cover them
- You depend on OpenFst extensions or exact OpenFst semantics where Rustfst differs (for example its Tr naming and API differences listed in the README)

## How it is fast

The algorithms follow OpenFst's closely; the gains in the tables come mostly from faster parsing of the binary FST format (about 0.33 s against OpenFst's 0.55 to 0.59 s on every run) and from cheaper in-memory passes over the arc vectors.

## What it costs

- API close to but not identical to OpenFst's
- Smaller ecosystem of extensions than OpenFst

## Problems with the evidence

- Measured in July 2019 on an unidentified x86_64 macOS 10.12 machine; neither library has been re-benchmarked since in the repository
- Only linear-time operations on one input FST; the README itself says the comparison covers 'almost every linear fst algorithm'
- End-to-end CLI times are dominated by parsing and serialization, where the gap narrows to 1.2x to 1.7x
- The current build_openfst.sh patches OpenFst's std::sort to std::stable_sort before building; whether the 2019 run used the same patched build is not stated

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-08</summary>

> I did a benchmark some time ago on almost every linear fst algorithm and compared the results with `OpenFst`.
>
> — [github.com/garvys-org/rustfst/blob/8e1391df1ef3dfb85e309dd4ee8af452…](https://github.com/garvys-org/rustfst/blob/8e1391df1ef3dfb85e309dd4ee8af45251d28c9f/README.md)

> Spoiler alert: `Rustfst` is faster on all those algorithms
>
> — [github.com/garvys-org/rustfst/blob/8e1391df1ef3dfb85e309dd4ee8af452…](https://github.com/garvys-org/rustfst/blob/8e1391df1ef3dfb85e309dd4ee8af45251d28c9f/README.md)

> - Num warmup rounds : 3 - Num bench runs : 10  **Input FST** :  - Path : kaldi_models/0001_aspire_chain_model/data/lang_pp_test/G.fst - Size : 82.53 MB  **Date**: 07/04/19 00:11:15  **Computer specs**: - Machine type : x86_64 - Platform : Darwin-16.7.0-x86_64-i386-64bit
>
> — [github.com/garvys-org/rustfst/blob/8e1391df1ef3dfb85e309dd4ee8af452…](https://github.com/garvys-org/rustfst/blob/8e1391df1ef3dfb85e309dd4ee8af45251d28c9f/bench_results/bench_funct_80.md)

> | `openfst` | 0.563 ± 0.010 | 0.125 ± 0.006 | 0.760 ± 0.213 | 1.447 ± 0.210 | | `rustfst` | 0.332 ± 0.018 | 0.035 ± 0.004 | 0.716 ± 0.219 | 1.084 ± 0.229 |
>
> — [github.com/garvys-org/rustfst/blob/8e1391df1ef3dfb85e309dd4ee8af452…](https://github.com/garvys-org/rustfst/blob/8e1391df1ef3dfb85e309dd4ee8af45251d28c9f/bench_results/bench_funct_80.md)

> | `openfst` | 0.591 ± 0.026 | 0.190 ± 0.008 | 1.034 ± 0.218 | 1.815 ± 0.235 | | `rustfst` | 0.336 ± 0.013 | 0.020 ± 0.001 | 0.757 ± 0.035 | 1.113 ± 0.042 |
>
> — [github.com/garvys-org/rustfst/blob/8e1391df1ef3dfb85e309dd4ee8af452…](https://github.com/garvys-org/rustfst/blob/8e1391df1ef3dfb85e309dd4ee8af45251d28c9f/bench_results/bench_funct_80.md)

> | `openfst` | 0.573 ± 0.027 | 0.179 ± 0.007 | 0.850 ± 0.014 | 1.602 ± 0.037 | | `rustfst` | 0.330 ± 0.015 | 0.027 ± 0.002 | 0.762 ± 0.039 | 1.119 ± 0.047 |
>
> — [github.com/garvys-org/rustfst/blob/8e1391df1ef3dfb85e309dd4ee8af452…](https://github.com/garvys-org/rustfst/blob/8e1391df1ef3dfb85e309dd4ee8af45251d28c9f/bench_results/bench_funct_80.md)

> | `openfst` | 0.549 ± 0.013 | 1.297 ± 0.092 | 1.109 ± 0.114 | 2.954 ± 0.159 | | `rustfst` | 0.329 ± 0.017 | 0.573 ± 0.033 | 0.863 ± 0.094 | 1.765 ± 0.091 |
>
> — [github.com/garvys-org/rustfst/blob/8e1391df1ef3dfb85e309dd4ee8af452…](https://github.com/garvys-org/rustfst/blob/8e1391df1ef3dfb85e309dd4ee8af45251d28c9f/bench_results/bench_funct_80.md)

> | (Openfst) `fstarcsort` | 1.383 ± 0.132 | 1.232…1.661 | | (Rustfst) `rustfst-cli arcsort` | 1.195 ± 0.215 | 0.865…1.494 |
>
> — [github.com/garvys-org/rustfst/blob/8e1391df1ef3dfb85e309dd4ee8af452…](https://github.com/garvys-org/rustfst/blob/8e1391df1ef3dfb85e309dd4ee8af45251d28c9f/bench_results/bench_cli_80.md)

> | (Openfst) `fstmap` | 2.406 ± 0.113 | 2.251…2.572 | | (Rustfst) `rustfst-cli map` | 1.469 ± 0.039 | 1.399…1.523 |
>
> — [github.com/garvys-org/rustfst/blob/8e1391df1ef3dfb85e309dd4ee8af452…](https://github.com/garvys-org/rustfst/blob/8e1391df1ef3dfb85e309dd4ee8af45251d28c9f/bench_results/bench_cli_80.md)

> | (Openfst) `fstreverse` | 2.939 ± 0.177 | 2.643…3.166 | | (Rustfst) `rustfst-cli reverse` | 1.878 ± 0.115 | 1.706…2.013 |
>
> — [github.com/garvys-org/rustfst/blob/8e1391df1ef3dfb85e309dd4ee8af452…](https://github.com/garvys-org/rustfst/blob/8e1391df1ef3dfb85e309dd4ee8af45251d28c9f/bench_results/bench_cli_80.md)

> perl -pi -e 's/std::sort/std::stable_sort/g'
>
> — [github.com/garvys-org/rustfst/blob/8e1391df1ef3dfb85e309dd4ee8af452…](https://github.com/garvys-org/rustfst/blob/8e1391df1ef3dfb85e309dd4ee8af45251d28c9f/build_openfst.sh)

> CXXFLAGS=-O3 CFLAGS=-O3 ./configure --prefix=`pwd` --enable-static
>
> — [github.com/garvys-org/rustfst/blob/8e1391df1ef3dfb85e309dd4ee8af452…](https://github.com/garvys-org/rustfst/blob/8e1391df1ef3dfb85e309dd4ee8af45251d28c9f/build_openfst.sh)

> [profile.release] lto = true panic = "abort"
>
> — [github.com/garvys-org/rustfst/blob/8e1391df1ef3dfb85e309dd4ee8af452…](https://github.com/garvys-org/rustfst/blob/8e1391df1ef3dfb85e309dd4ee8af45251d28c9f/Cargo.toml)

</details>
