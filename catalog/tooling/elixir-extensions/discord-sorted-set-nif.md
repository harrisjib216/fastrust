# SortedSet (Discord's Rust NIF sorted set for Elixir)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Elixir/Erlang packages (Rustler NIFs)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust NIF (via Rustler) with an Elixir API` · `MIT` · 🟢 active

> Discord's Rust NIF sorted set for Elixir; inserts stayed under 4 µs up to a million items where Erlang's ordsets took 27 ms at 250,000.

| | |
|---|---|
| **Beats** | Erlang's ordsets module, a naive sorted Elixir List, and Discord's own pure-Elixir OrderedSet (a list of fixed-size cells) |
| **Claimed result** | Insert into a 250,000-item list: naive List about 170,000𝜇s, ordsets 27,000𝜇s, Discord's pure-Elixir OrderedSet 5,000𝜇s (later 4𝜇s at the front and 640𝜇s at the end after a redesign). Rust SortedSet: 0.61𝜇s best case and 3.68𝜇s worst case across sets of 5,000 to 1,000,000 items. Worst-case insert is about 7,300x faster than ordsets at 250,000 items (derived from page data, comparing the 1,000,000-item worst case with ordsets' 250,000-item case) |
| **Workload** | Inserting a member into a sorted, de-duplicated set of guild members (the member list behind Discord's guild sessions), measured at list sizes from 5,000 up to 250,000 (Elixir structures) and 1,000,000 items (SortedSet) |
| **Metric** | latency (insert time per operation) |
| **Toolchain** | Rustler NIF; Erlang/OTP and rustc versions not stated |
| **Measured** | 2019-05 |
| **Last commit** | 2026-05-13 |
| **Platforms** | Erlang/OTP on any platform Rustler builds for (the NIF is compiled from source with Cargo) |
| **Install** | {:sorted_set_nif, "~> 2.0"} in mix.exs (2.0.1 on Hex; module Discord.SortedSet) |
| **Links** | [repository](https://github.com/discord/sorted_set_nif) · [documentation](https://hexdocs.pm/sorted_set_nif) · [benchmark](https://discord.com/blog/using-rust-to-scale-elixir-for-11-million-concurrent-users) |

## Verdict

Discord's benchmarks show the Rust NIF's insert time staying in single-digit microseconds (0.61 to 3.68 µs) up to 1,000,000 items, where ordsets took 27,000 µs to insert at the end of a 250,000-item list and Discord's best pure-Elixir structure took 4 to 640 µs. The gap is large enough to survive the loose methodology, but these are 2019 numbers from one company, with no hardware, OTP version or published raw results.

**Why tier C:** First-party blog post with best/worst-case insert times only; the repo ships Benchee scripts, but the post gives no hardware, Erlang/OTP or rustc version, and the integer-only spike and the full implementation were measured at different sizes.

## Use it when

- A BEAM process keeps a large sorted, unique collection that is mutated constantly and also needs index lookups, slices or positions of inserted items
- Lists grow into the hundreds of thousands, where ordsets and sorted lists become millisecond-scale per insert

## Skip it when

- The set holds floats, pids, references, ports or functions: SortedSet returns {:error, :unsupported_type} for them
- Sets are small, where ordsets measured 0.008 to 288 µs and a NIF adds a build dependency
- You need the data shared across processes without copying semantics; a NIF resource is mutable state outside the BEAM's immutability guarantees

## How it is fast

Terms are converted to Rust values and kept in a vector of sorted buckets (default bucket size 500): an operation scans the buckets linearly to find the owner and binary-searches inside it, so inserts shift at most one bucket rather than copying an immutable list. Growing copies only bucket pointers. Because every operation finishes well under 1 ms, it runs as a plain NIF without yielding or dirty schedulers.

## What it costs

- Mutable native state: the set is a NIF resource, not an immutable Elixir term
- Requires a Rust toolchain to compile the NIF
- Several element types are not supported

## Problems with the evidence

- 2019 numbers with no hardware, OTP or Rust versions; the BEAM has gained a JIT since (OTP 24), which narrows pure-Elixir costs somewhat
- Best/worst-case ranges only, with the Rust results measured up to 1,000,000 items and the Elixir structures to 250,000, so the ratio is approximate
- The first Rust spike was benchmarked on integers only; the full-term implementation was benchmarked later

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> for small lists - 5,000 elements- insertion time was measured between 500𝜇s and 3,000𝜇s
>
> — [discord.com/blog/using-rust-to-scale-elixir-for-11-million-concurre…](https://discord.com/blog/using-rust-to-scale-elixir-for-11-million-concurrent-users)

> Worst case that was benchmarked was adding a new element to the end of a 250,000 item list, which came in around 170,000𝜇s
>
> — [discord.com/blog/using-rust-to-scale-elixir-for-11-million-concurre…](https://discord.com/blog/using-rust-to-scale-elixir-for-11-million-concurrent-users)

> when the size tested was increased to 250,000 worst-case performance increased to 27,000𝜇s, which was five times faster than our custom List implementation but still not fast enough
>
> — [discord.com/blog/using-rust-to-scale-elixir-for-11-million-concurre…](https://discord.com/blog/using-rust-to-scale-elixir-for-11-million-concurrent-users)

> Insertion of an item at the end of a 250,000 item list dropped from 27,000𝜇s to 5,000𝜇s, five times faster than raw ordsets and 34 times faster than the naive List implementation
>
> — [discord.com/blog/using-rust-to-scale-elixir-for-11-million-concurre…](https://discord.com/blog/using-rust-to-scale-elixir-for-11-million-concurrent-users)

> With a list size of 250,000 items, inserting an item at the end of the list took 640𝜇s
>
> — [discord.com/blog/using-rust-to-scale-elixir-for-11-million-concurre…](https://discord.com/blog/using-rust-to-scale-elixir-for-11-million-concurrent-users)

> The best case for adding an item to the set was 0.4𝜇s with a worst case of 2.85𝜇s, compared to OrderedSet's 4𝜇s to 640𝜇s. This was a benchmark just using integers
>
> — [discord.com/blog/using-rust-to-scale-elixir-for-11-million-concurre…](https://discord.com/blog/using-rust-to-scale-elixir-for-11-million-concurrent-users)

> SortedSet best case was 0.61𝜇s and worst case was 3.68𝜇s, testing multiple sizes of sets from 5,000 to 1,000,000 items
>
> — [discord.com/blog/using-rust-to-scale-elixir-for-11-million-concurre…](https://discord.com/blog/using-rust-to-scale-elixir-for-11-million-concurrent-users)

> Matt Nowack May 17, 2019
>
> — [discord.com/blog/using-rust-to-scale-elixir-for-11-million-concurre…](https://discord.com/blog/using-rust-to-scale-elixir-for-11-million-concurrent-users)

> Internally the Elixir terms stored in the SortedSet are converted to Rust equivalents and stored in a Vector of Vectors.
>
> — [github.com/discord/sorted_set_nif/blob/6ba93bf7d46635e3b35bb282339a…](https://github.com/discord/sorted_set_nif/blob/6ba93bf7d46635e3b35bb282339a1271784d0cbe/README.md)

> A default bucket size of 500 was chosen as it provides good performance for most use cases.
>
> — [github.com/discord/sorted_set_nif/blob/6ba93bf7d46635e3b35bb282339a…](https://github.com/discord/sorted_set_nif/blob/6ba93bf7d46635e3b35bb282339a1271784d0cbe/README.md)

> SortedSets do not support some types of Elixir Terms, namely `reference`, `pid`, `port`, `function`, and `float`.
>
> — [github.com/discord/sorted_set_nif/blob/6ba93bf7d46635e3b35bb282339a…](https://github.com/discord/sorted_set_nif/blob/6ba93bf7d46635e3b35bb282339a1271784d0cbe/README.md)

</details>
