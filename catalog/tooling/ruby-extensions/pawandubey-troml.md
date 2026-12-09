# Troml (TOML parsing for Ruby on the toml crate)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Ruby gems](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust (toml crate; Ruby extension through rutie)` · `MIT` · 🔴 abandoned

> An alpha Ruby TOML parser on the toml crate whose '30 thousand times faster' claim comes from a benchmark-ips block that ignores its iteration count.

| | |
|---|---|
| **Beats** | The toml gem (jm/toml, a parslet-based pure-Ruby parser); today's usual Ruby TOML gems are toml-rb and tomlrb |
| **Claimed result** | README: 'approximately **30 thousand times** faster than the `toml` ruby gem'; benchmark output: jm/toml 233.632B i/s, troml 9.958Q i/s, 'jm/toml: 233631820362.5 i/s - 42621.88x (± 0.00) slower'. Both rates are artefacts of a block that ignores benchmark-ips's \|times\| argument, so no speedup is established |
| **Workload** | Parse the repository's test/data/spec.toml with TOML.load (toml gem) and Troml.parse inside benchmark-ips report blocks. |
| **Metric** | throughput |
| **Hardware** | Thinkpad T470, Intel Core i7-7500U, 12 GB RAM |
| **OS** | KDE Neon 20.04 (Linux) |
| **Toolchain** | Rust 1.57.0, Ruby 3.1.2; rutie 0.8.4, toml crate 0.5.9 |
| **Measured** | 2022-06-22 |
| **Last commit** | 2022-06-23 |
| **Platforms** | CRuby 3.1.2+, built from source at install (Rust toolchain required) |
| **Install** | gem 'troml' (Troml.parse(string), Troml.parse_file(path)) |
| **Links** | [repository](https://github.com/pawandubey/troml) · [documentation](https://rubygems.org/gems/troml) · [benchmark](https://github.com/pawandubey/troml/blob/e25e5f19ab0f3f3a178b910a8b49cca774d2be11/README.md) |

## Verdict

The '30 thousand times faster' figure comes from a broken benchmark. Both report blocks take benchmark-ips's iteration count as |times| and then ignore it, so each block parses once while being credited with a whole batch: the output claims 233.632B parses per second for the toml gem and 9.958Q for Troml, rates no parser can reach on a TOML spec file. The 42621.88x ratio between two meaningless numbers says nothing, and the project published no other measurement.

**Why tier C:** First-party; the script and laptop specs are published, which is what lets the error be seen, but the only run is from June 2022.

## Skip it when

- Any production use: the README calls it alpha, it only parses (no generation), and rutie leaks memory when Rust raises a Ruby exception, which Troml does on every parse error
- You need a measured speedup over toml-rb or tomlrb; none has been published

## How it is fast

Parsing is delegated to the Rust toml crate and the resulting table is converted to Ruby Hashes through rutie, which should beat a parslet-based pure-Ruby parser by a real margin; the published numbers just don't measure how much.

## What it costs

- Needs rustc and cargo at install time (no precompiled gems)
- Parse-only; no TOML output

## Problems with the evidence

- benchmark-ips passes an iteration count to a block that declares |times|; a block that ignores it is counted as having run that many iterations
- No commits since June 2022

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> As of June 2022, Troml is approximately **30 thousand times** faster than the `toml` ruby gem at parsing the `test/data/spec.toml` file in this repository, as measured on a Thinkpad T470 with Intel Core i7-7500U @ 4x 3.5GHz and 12GB of RAM running KDE Neon 20.04 with Rust 1.57.0 and Ruby 3.1.2.
>
> — [github.com/pawandubey/troml/blob/e25e5f19ab0f3f3a178b910a8b49cca774…](https://github.com/pawandubey/troml/blob/e25e5f19ab0f3f3a178b910a8b49cca774d2be11/README.md)

> jm/toml    233.632B (±26.6%) i/s -      1.065T in   5.008150s                troml      9.958Q (±18.5%) i/s -     46.181Q in   4.967881s
>
> — [github.com/pawandubey/troml/blob/e25e5f19ab0f3f3a178b910a8b49cca774…](https://github.com/pawandubey/troml/blob/e25e5f19ab0f3f3a178b910a8b49cca774d2be11/README.md)

> troml: 9957828005865654.0 i/s              jm/toml: 233631820362.5 i/s - 42621.88x  (± 0.00) slower
>
> — [github.com/pawandubey/troml/blob/e25e5f19ab0f3f3a178b910a8b49cca774…](https://github.com/pawandubey/troml/blob/e25e5f19ab0f3f3a178b910a8b49cca774d2be11/README.md)

> > ⚠ Alpha quality software.
>
> — [github.com/pawandubey/troml/blob/e25e5f19ab0f3f3a178b910a8b49cca774…](https://github.com/pawandubey/troml/blob/e25e5f19ab0f3f3a178b910a8b49cca774d2be11/README.md)

> it leaks memory when it tries to raise in Ruby from Rust
>
> — [github.com/pawandubey/troml/blob/e25e5f19ab0f3f3a178b910a8b49cca774…](https://github.com/pawandubey/troml/blob/e25e5f19ab0f3f3a178b910a8b49cca774d2be11/README.md)

> x.report("jm/toml") do |times|     TOML.load(SPEC)   end
>
> — [github.com/pawandubey/troml/blob/e25e5f19ab0f3f3a178b910a8b49cca774…](https://github.com/pawandubey/troml/blob/e25e5f19ab0f3f3a178b910a8b49cca774d2be11/bin/benchmark)

> x.report("troml") do |times|     Troml.parse(SPEC)   end
>
> — [github.com/pawandubey/troml/blob/e25e5f19ab0f3f3a178b910a8b49cca774…](https://github.com/pawandubey/troml/blob/e25e5f19ab0f3f3a178b910a8b49cca774d2be11/bin/benchmark)

</details>
