# yaml (Elixir YAML library on the saphyr-parser crate)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Elixir/Erlang packages (Rustler NIFs)](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> An Elixir YAML decoder/encoder whose parser became a precompiled Rust NIF (saphyr-parser) in v0.5.0; it claims 12-38x over YamlElixir and :yamerl but publishes no benchmark.

| | |
|---|---|
| **Beats** | YamlElixir and :yamerl, the pure-Erlang YAML parser it wraps |
| **Claimed result** | README: 12–38× faster than YamlElixir and :yamerl; CHANGELOG for v0.5.0: decoding about 10x faster with a Rust parser |
| **Workload** | YAML decoding (inputs not stated) |
| **Metric** | not stated |
| **Toolchain** | Rustler 0.38 with rustler_precompiled; saphyr-parser 0.3; release profile with LTO and one codegen unit |
| **Last commit** | 2026-12-07 |
| **Platforms** | Elixir 1.16+ on the BEAM; precompiled NIFs downloaded per platform (YAML_BUILD=true builds from source) |
| **Install** | {:yaml, "~> 0.5.1"} in mix.exs |
| **Links** | [repository](https://github.com/sruplex/yaml-elixir) · [documentation](https://hexdocs.pm/yaml) · [benchmark](https://github.com/sruplex/yaml-elixir/blob/419bfc04b92506a5215033ea03ebe1166ebba901/README.md) |

## Verdict

The README claims 12-38x over YamlElixir and :yamerl, but the repository publishes no benchmark script, inputs or results, and its own changelog describes the same change (the v0.5.0 switch to a Rust parser) as 'about 10x'. A large win over :yamerl is plausible for a native parser, but neither figure can be checked.

**Why tier D:** A first-party headline number with no published method, data, machine or versions.

## Use it when

- You parse large or many YAML documents in Elixir and YamlElixir shows up in profiles; measure on your own files first
- You also want its streaming decode, struct protocols or YAML test-suite compliance

## Skip it when

- You need the speed figure to hold: no data backs it
- You cannot ship a NIF

## How it is fast

Scanning and parsing run in the saphyr-parser crate inside a NIF, and only the resulting terms are built on the BEAM heap; :yamerl tokenizes and builds its document tree in Erlang.

## What it costs

- A NIF in the VM; v0.5.0 also made breaking API changes (UTF-8-only input, :schema instead of :yamerl_opts)

## Problems with the evidence

- No benchmark code, inputs, machine or versions are published
- The README (12-38x) and the changelog (about 10x) disagree

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> - ⚡️ **Super Fast:** 12–38× faster than `YamlElixir` and `:yamerl` by using a precompiled Rust library
>
> — [github.com/sruplex/yaml-elixir/blob/419bfc04b92506a5215033ea03ebe11…](https://github.com/sruplex/yaml-elixir/blob/419bfc04b92506a5215033ea03ebe1166ebba901/README.md)

> - [Improve] Speed up decoding about 10x with a Rust parser.
>
> — [github.com/sruplex/yaml-elixir/blob/419bfc04b92506a5215033ea03ebe11…](https://github.com/sruplex/yaml-elixir/blob/419bfc04b92506a5215033ea03ebe1166ebba901/CHANGELOG.md)

> saphyr-parser = "0.3"
>
> — [github.com/sruplex/yaml-elixir/blob/419bfc04b92506a5215033ea03ebe11…](https://github.com/sruplex/yaml-elixir/blob/419bfc04b92506a5215033ea03ebe1166ebba901/native/yaml_parser/Cargo.toml)

</details>
