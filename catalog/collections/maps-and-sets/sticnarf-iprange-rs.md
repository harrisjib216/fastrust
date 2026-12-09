# iprange (IP network sets in a radix trie)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Maps and sets](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Set of IPv4/IPv6 networks stored in a radix trie, measured in 2017 at 2.4x faster than the fastest Go equivalent for IPv4 lookups.

| | |
|---|---|
| **Beats** | Go IP-range libraries from smallnest/iprange (a sorted-range implementation, a radix tree and NRadix); no Rust alternative existed when it was measured |
| **Claimed result** | Containment checks: IPv4 iprange-rs 751 ns/iter vs Go NRadix 1828 ns/op, plain 2545 ns/op and Radix 6960 ns/op ("2.4x faster"); IPv6 2,500 ns/iter vs NRadix 3039, plain 3989 and Radix 6818 ns/op ("1.2x faster"). |
| **Workload** | Checking addresses against a set of IP networks, ported from smallnest/iprange's Go benchmark (IPv4 and IPv6) |
| **Metric** | time per benchmark iteration |
| **Toolchain** | libtest #[bench] (nightly), 2017 |
| **Measured** | 2017-11 |
| **Last commit** | 2026-04-20 |
| **Platforms** | Any Rust target |
| **Install** | cargo add iprange |
| **Links** | [repository](https://github.com/sticnarf/iprange-rs) · [documentation](https://docs.rs/iprange) · [benchmark](https://github.com/sticnarf/iprange-rs/blob/0f36df090902fa089ee1d70b0c86be25bc46c8c4/README.md) |

## Verdict

The 2017 numbers support '2.4x faster than the fastest Go implementation' for IPv4 (751 vs 1828 ns) and 1.2x for IPv6, but that baseline is another language's libraries; Rust prefix-trie crates now exist and were never compared, and the numbers predate eight years of compiler changes.

**Why tier C:** First-party libtest bench output with the bench in the repository, but no hardware, OS or toolchain, and the Go numbers come from a separate run of a third-party benchmark on the same unnamed machine.

## Use it when

- You need set operations (union, intersection, exclusion) on lists of CIDR networks and fast membership checks

## Skip it when

- You need longest-prefix match with values attached (a routing table): use a prefix-map crate instead
- You need current numbers: nothing has been published since 2017

## How it is fast

Networks are stored in a binary radix trie keyed by prefix bits, so a containment check walks at most 32 (or 128) levels with no allocation, and merging adjacent or nested networks keeps the trie small.

## What it costs

- A trie uses more memory per prefix than a sorted vector of ranges

## Problems with the evidence

- Baseline is Go libraries, not a Rust default
- Numbers from 2017 with no hardware or toolchain stated
- The README still says there is no Rust alternative; several Rust prefix-trie crates exist now and were not compared

## Evidence

<details>
<summary>1 quote from the sources, checked 2026-12-08</summary>

> There is no Rust alternative to this crate, so I decide to compare it to those written in Go.  On my computer, here is the [benchmark](https://github.com/smallnest/iprange) result for Go implementations:   ``` BenchmarkIPv4Contains-8                   500000              2545 ns/op BenchmarkIPv4Contains_Radix-8             200000              6960 ns/op BenchmarkIPv4Contains_NRadix-8           100…
>
> — [github.com/sticnarf/iprange-rs/blob/0f36df090902fa089ee1d70b0c86be2…](https://github.com/sticnarf/iprange-rs/blob/0f36df090902fa089ee1d70b0c86be25bc46c8c4/README.md)

</details>
