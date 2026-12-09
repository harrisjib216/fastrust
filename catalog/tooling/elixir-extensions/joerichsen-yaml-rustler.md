# YamlRustler (yaml-rust2 YAML parsing NIF for Elixir)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Elixir/Erlang packages (Rustler NIFs)](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust NIF (yaml-rust2 via Rustler) with an Elixir API` · `MIT` · 🟢 active

> A yaml-rust2 YAML parser NIF for Elixir; its only benchmark is a statistical tie with fast_yaml (1.06x, ±126% deviation) and the default yaml_elixir is never measured.

| | |
|---|---|
| **Beats** | fast_yaml (a libyaml C NIF) in the README; the usual Elixir YAML library, yaml_elixir (pure-Erlang yamerl), is not measured |
| **Claimed result** | README: 'slightly faster than fast_yaml, performing about 1.06x better on average'; yaml_rustler 49.00 K ips (20.41 μs, ±126.22%), fast_yaml 46.28 K ips (21.61 μs, ±99.17%) |
| **Workload** | Benchee: parse one 33-line YAML document (the Oz-Ware invoice example with an anchor, alias and block scalars) with YamlRustler.parse/1 and :fast_yaml.decode/1. |
| **Metric** | throughput |
| **Last commit** | 2026-10-22 |
| **Platforms** | Erlang/OTP with precompiled NIFs for common platforms |
| **Install** | {:yaml_rustler, "~> 0.2.2"} in mix.exs (YamlRustler.parse(yaml)) |
| **Links** | [repository](https://github.com/joerichsen/yaml_rustler) · [documentation](https://hex.pm/packages/yaml_rustler) · [benchmark](https://github.com/joerichsen/yaml_rustler/blob/f713a0b8d9cec9c1722e2031a5f39aa41c7f791e/README.md) |

## Verdict

The only measurement shows no speedup: 49.00 K against fast_yaml's 46.28 K parses per second on one 33-line invoice, a 1.06x difference with standard deviations of ±126% and ±99%, so the two are indistinguishable. The benchmark also compares unlike outputs (fast_yaml returns proplists unless given its maps option, YamlRustler returns maps), and the default Elixir choice, yaml_elixir, isn't in it.

**Why tier C:** First-party; the bench script is in the repository, but no hardware, versions or date are given and it is one small input.

## Skip it when

- You need multi-document YAML or YAML output, neither of which is supported
- You chose it for speed: nothing published shows it is faster than fast_yaml or yaml_elixir

## How it is fast

Parsing runs in the yaml-rust2 crate and the NIF converts the result straight into Elixir maps, lists and scalars, which could plausibly beat the pure-Erlang yamerl behind yaml_elixir; against fast_yaml, which already parses in C (libyaml), there is little left to gain.

## What it costs

- A NIF dependency in place of pure Erlang/Elixir
- Single-document parsing only

## Problems with the evidence

- One tiny input, no hardware or versions, and run-to-run deviation larger than the difference
- fast_yaml and YamlRustler return different data shapes, so the work compared is not identical

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> yaml_rustler       49.00 K       20.41 μs   ±126.22%       18.92 μs       41.46 μs fast_yaml          46.28 K       21.61 μs    ±99.17%       20.25 μs       37.38 μs
>
> — [github.com/joerichsen/yaml_rustler/blob/f713a0b8d9cec9c1722e2031a5f…](https://github.com/joerichsen/yaml_rustler/blob/f713a0b8d9cec9c1722e2031a5f39aa41c7f791e/README.md)

> These benchmarks show that YamlRustler is slightly faster than fast_yaml, performing about 1.06x better on average.
>
> — [github.com/joerichsen/yaml_rustler/blob/f713a0b8d9cec9c1722e2031a5f…](https://github.com/joerichsen/yaml_rustler/blob/f713a0b8d9cec9c1722e2031a5f39aa41c7f791e/README.md)

> Currently only supports parsing a single YAML document per string. Multi-document YAML files are not supported yet.
>
> — [github.com/joerichsen/yaml_rustler/blob/f713a0b8d9cec9c1722e2031a5f…](https://github.com/joerichsen/yaml_rustler/blob/f713a0b8d9cec9c1722e2031a5f39aa41c7f791e/README.md)

> "fast_yaml" => fn -> :fast_yaml.decode(YamlBenchmark.yaml_sample()) end
>
> — [github.com/joerichsen/yaml_rustler/blob/f713a0b8d9cec9c1722e2031a5f…](https://github.com/joerichsen/yaml_rustler/blob/f713a0b8d9cec9c1722e2031a5f39aa41c7f791e/bench/parse_benchmark.exs)

</details>
