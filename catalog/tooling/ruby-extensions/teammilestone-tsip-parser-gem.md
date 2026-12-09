# tsip_parser (SIP URI and address parser for Ruby)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Ruby gems](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (Ruby extension through magnus)` · `MIT` · 🟢 active

> Ruby binding to the tsip-parser crate for SIP URIs, addresses and messages; 14-17x the throughput of tsip-core's pure-Ruby parser on an M1.

| | |
|---|---|
| **Beats** | tsip-core's pure-Ruby SIP Uri/Address parser (the same authors' Ruby SIP stack) |
| **Claimed result** | Ruby 4.0.1, M1 macOS, iterations per second, tsip_parser vs tsip-core: Uri.parse 646k vs 41k (15.8×), Address.parse 694k vs 41k (16.8×), uri.param("t") 2.07M vs 125k (16.5×), address.tag 1.99M vs 139k (14.4×) |
| **Workload** | benchmark-ips over five SIP URIs (with ports, params, IPv6, headers) and four name-addr strings, parsing each set per iteration; the lookup rows add one parameter or tag read to each parse. |
| **Metric** | throughput |
| **Hardware** | Apple M1 |
| **OS** | macOS |
| **Toolchain** | Ruby 4.0.1, release build; tsip-parser crate 0.3 via magnus 0.8 |
| **Measured** | 2026-04 |
| **Last commit** | 2026-04-19 |
| **Platforms** | CRuby 3.0+; precompiled gems for linux x64/arm64 and darwin x64/arm64 |
| **Install** | gem 'tsip_parser' |
| **Links** | [repository](https://github.com/TeamMilestone/tsip_parser_gem) · [documentation](https://rubygems.org/gems/tsip_parser) · [benchmark](https://github.com/TeamMilestone/tsip_parser_gem/blob/9c21adf5aa11515d89f59d8950b4f69f5697ae43/README.md) |

## Verdict

The README's table backs the 14-17x claim: Uri.parse runs at 646k iterations per second against 41k for tsip-core (15.8x) and Address.parse at 694k against 41k (16.8x), with parse-plus-lookup 14.4-16.5x. The baseline is the authors' own pure-Ruby parser, which this gem was written to replace module for module, rather than a widely used library; Ruby has no standard SIP parser.

**Why tier C:** First-party; the benchmark-ips scripts are in the repository and Ruby version and chip family are stated, but the table is a summary without raw output, and the baseline needs a sibling checkout of tsip-core.

## Use it when

- A Ruby SIP server or proxy where URI and address parsing shows up in profiles or GC pressure
- You already use tsip-core and want a module-for-module swap

## Skip it when

- You parse a handful of SIP URIs per request; the absolute saving is microseconds

## How it is fast

tsip-core's Ruby parser scans bytes in Ruby and allocates about ten intermediate strings per parse. The Rust crate parses into a native struct and the Ruby facade builds params and headers Hashes only when they are first read, so a parse followed by to_s or a single param lookup skips most allocations.

## What it costs

- Hashes are memoized on first access, so mutation semantics follow the gem's facade rather than plain structs
- A native dependency (precompiled for common platforms)

## Problems with the evidence

- The baseline is the same authors' pure-Ruby parser, not an independent library
- Summary table only, measured on an M1 Mac; the comparison script requires a local tsip-core checkout

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Measured on Ruby 4.0.1, M1 macOS, release build:
>
> — [github.com/TeamMilestone/tsip_parser_gem/blob/9c21adf5aa11515d89f59…](https://github.com/TeamMilestone/tsip_parser_gem/blob/9c21adf5aa11515d89f59d8950b4f69f5697ae43/README.md)

> | `Uri.parse`       | 646k ips     | 41k ips       | **15.8×** |
>
> — [github.com/TeamMilestone/tsip_parser_gem/blob/9c21adf5aa11515d89f59…](https://github.com/TeamMilestone/tsip_parser_gem/blob/9c21adf5aa11515d89f59d8950b4f69f5697ae43/README.md)

> | `Address.parse`   | 694k ips     | 41k ips       | **16.8×** |
>
> — [github.com/TeamMilestone/tsip_parser_gem/blob/9c21adf5aa11515d89f59…](https://github.com/TeamMilestone/tsip_parser_gem/blob/9c21adf5aa11515d89f59d8950b4f69f5697ae43/README.md)

> | `uri.param("t")`  | 2.07M ips *  | 125k ips *    | **16.5×** |
>
> — [github.com/TeamMilestone/tsip_parser_gem/blob/9c21adf5aa11515d89f59…](https://github.com/TeamMilestone/tsip_parser_gem/blob/9c21adf5aa11515d89f59d8950b4f69f5697ae43/README.md)

> | `address.tag`     | 1.99M ips *  | 139k ips *    | **14.4×** |
>
> — [github.com/TeamMilestone/tsip_parser_gem/blob/9c21adf5aa11515d89f59…](https://github.com/TeamMilestone/tsip_parser_gem/blob/9c21adf5aa11515d89f59d8950b4f69f5697ae43/README.md)

> `tsip-core` (our pure-Ruby SIP stack) ships a byte-scan Uri / Address parser that allocates ~10 intermediate strings per parse.
>
> — [github.com/TeamMilestone/tsip_parser_gem/blob/9c21adf5aa11515d89f59…](https://github.com/TeamMilestone/tsip_parser_gem/blob/9c21adf5aa11515d89f59d8950b4f69f5697ae43/README.md)

> URIS.each { |s| TsipCore::Sip::Uri.parse(s) }
>
> — [github.com/TeamMilestone/tsip_parser_gem/blob/9c21adf5aa11515d89f59…](https://github.com/TeamMilestone/tsip_parser_gem/blob/9c21adf5aa11515d89f59d8950b4f69f5697ae43/bench/compare.rb)

</details>
