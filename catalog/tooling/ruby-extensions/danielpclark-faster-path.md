# FasterPath (Rust Pathname methods for Ruby)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Ruby gems](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (Ruby extension through Rutie)` · `MIT OR Apache-2.0` · 🟢 active

> A Ruby gem reimplementing hot Pathname and File path methods in Rust; single methods run about 1.4x to 22x faster than CRuby's, but app-level gains depend on how much you still use Pathname.

| | |
|---|---|
| **Beats** | Ruby's own Pathname methods and File.basename/dirname/extname in CRuby 3.4.6, 3.3.6 and 3.2.9 |
| **Claimed result** | 'Time shaved off' vs Ruby's implementation, Ruby 3.4 (Ruby 3.3): Pathname#plus 95.5% (94.7%), relative_path_from 94.4% (94.6%), cleanpath_aggressive 92.4% (92.2%), join 89.1% (89.0%), chop_basename 75.3% (73.5%), absolute? 55.5% (53.2%), directory? 41.5% (39.9%), File.basename 30.7% (22.2%). README projection for Rails pages under Sprockets 2: 55.044% faster; as speedups, 95.5% less time is about 22x and 30.7% less about 1.44x (derived from page data) |
| **Workload** | rake pbench: each method runs 5 rounds of 300,000 calls alternating round by round with Ruby's own method; the figure is how much less time FasterPath's best round took than Ruby's best round, median of 3 runs of LONG_RUN=30 rake pbench, each pinned to one core. |
| **Metric** | time |
| **Hardware** | Linux x86_64 (CPU not stated), one pinned core |
| **OS** | Linux |
| **Toolchain** | Rust 1.97 (Rutie 0.13 extension); Ruby 3.4.6, 3.3.6 and 3.2.9 |
| **Measured** | 2026 |
| **Last commit** | 2026-10-21 |
| **Platforms** | Ruby 3.2-3.4 on Linux, macOS and Windows; prebuilt extensions for Ruby 3.4 on Linux x86_64, macOS arm64/x86_64 and Windows x64, otherwise built with Rust at install |
| **Install** | gem 'faster_path', '~> 0.5.1' (then require "faster_path"; optional refinements or FasterPath.sledgehammer_everything! to monkeypatch Pathname) |
| **Links** | [repository](https://github.com/danielpclark/faster_path) · [documentation](https://rubygems.org/gems/faster_path) · [benchmark](https://github.com/danielpclark/faster_path/blob/3106941f18838485c5c892903a11fa9bb931fb5a/README.md) |

## Verdict

The per-method numbers hold up in the project's alternating-rounds benchmark: Pathname#plus, #relative_path_from, #join and the cleanpath methods spend about 89-95% less time, roughly 9-22x faster, while File.basename and Pathname#directory? save only 31-42% (derived from page data). The application-level promise does not: the README's '55.044% faster' Rails pages is a projection from one 2016 profile, Sprockets 3 and later no longer use Pathname, and join is currently slower than Ruby on Windows.

**Why tier C:** First-party; the Pinch-bench suite (rake pbench) is in the repository and the Ruby and Rust versions are stated, but the CPU is given only as Linux x86_64.

## Use it when

- Ruby apps or tools that call Pathname#join, #+, #relative_path_from or #cleanpath in hot loops (asset pipelines, file walkers, Rails on Sprockets 2)
- You can profile first and see Pathname in the top frames

## Skip it when

- Rails apps on Sprockets 3 or later, which no longer route asset paths through Pathname
- Windows, where FasterPath.join is currently slower than Ruby's
- Your Ruby is outside 3.2-3.4, or you can't ship a native extension

## How it is fast

Pathname's Ruby implementation builds paths through repeated chop_basename calls, regex matches and intermediate String objects. FasterPath does the same work once over the path's bytes in Rust (memchr for separators) and returns a single Ruby string, so methods that loop in Ruby, such as plus, join, relative_path_from and cleanpath, gain the most; methods that were already C in CRuby, such as File.basename, gain least.

## What it costs

- Native extension: needs a prebuilt binary for your platform or a Rust toolchain at gem install time
- Monkeypatching Pathname globally changes behaviour for every gem in the process

## Problems with the evidence

- The headline Rails page-load improvement is extrapolated from a single profile of one 2016 site, not measured on current Rails
- Ruby 3 already made the cheapest methods faster (absolute? is a single regexp match), so those gains are smaller than in the original Ruby 2 numbers
- First-party; CPU model not stated; filesystem-touching methods (children, directory?, entries) vary most between runs

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-08</summary>

> |FasterPath Rust Implementation|Ruby Implementation|Time Shaved Off (Ruby 3.4)|Time Shaved Off (Ruby 3.3)|Time Shaved Off (Ruby 3.2)|
>
> — [github.com/danielpclark/faster_path/blob/3106941f18838485c5c892903a…](https://github.com/danielpclark/faster_path/blob/3106941f18838485c5c892903a11fa9bb931fb5a/README.md)

> | `FasterPath.absolute?` | `Pathname#absolute?` | 55.5% | 53.2% | 43.1% |
>
> — [github.com/danielpclark/faster_path/blob/3106941f18838485c5c892903a…](https://github.com/danielpclark/faster_path/blob/3106941f18838485c5c892903a11fa9bb931fb5a/README.md)

> | `FasterPath.basename` | `File.basename` | 30.7% | 22.2% | 27.5% |
>
> — [github.com/danielpclark/faster_path/blob/3106941f18838485c5c892903a…](https://github.com/danielpclark/faster_path/blob/3106941f18838485c5c892903a11fa9bb931fb5a/README.md)

> | `FasterPath.chop_basename` | `Pathname#chop_basename` | 75.3% | 73.5% | 72.8% | | `FasterPath.cleanpath_aggressive` | `Pathname#cleanpath_aggressive` | 92.4% | 92.2% | 92.4% |
>
> — [github.com/danielpclark/faster_path/blob/3106941f18838485c5c892903a…](https://github.com/danielpclark/faster_path/blob/3106941f18838485c5c892903a11fa9bb931fb5a/README.md)

> | `FasterPath.directory?` | `Pathname#directory?` | 41.5% | 39.9% | 44.2% |
>
> — [github.com/danielpclark/faster_path/blob/3106941f18838485c5c892903a…](https://github.com/danielpclark/faster_path/blob/3106941f18838485c5c892903a11fa9bb931fb5a/README.md)

> | `FasterPath.join` | `Pathname#join` | 89.1% | 89.0% | 88.4% | | `FasterPath.plus` | `Pathname#plus` | 95.5% | 94.7% | 94.5% |
>
> — [github.com/danielpclark/faster_path/blob/3106941f18838485c5c892903a…](https://github.com/danielpclark/faster_path/blob/3106941f18838485c5c892903a11fa9bb931fb5a/README.md)

> | `FasterPath.relative_path_from` | `Pathname#relative_path_from` | 94.4% | 94.6% | 94.2% |
>
> — [github.com/danielpclark/faster_path/blob/3106941f18838485c5c892903a…](https://github.com/danielpclark/faster_path/blob/3106941f18838485c5c892903a11fa9bb931fb5a/README.md)

> They are the median of 3 runs of `LONG_RUN=30 rake pbench` (5 rounds of 300,000 calls of each method) on Linux x86_64, each run pinned to one CPU core, with Ruby 3.4.6, 3.3.6 and 3.2.9, built with Rust 1.97.
>
> — [github.com/danielpclark/faster_path/blob/3106941f18838485c5c892903a…](https://github.com/danielpclark/faster_path/blob/3106941f18838485c5c892903a11fa9bb931fb5a/README.md)

> That alone should make your site run 55.044% faster now _(given your performance profile stats are similar to mine)_.
>
> — [github.com/danielpclark/faster_path/blob/3106941f18838485c5c892903a…](https://github.com/danielpclark/faster_path/blob/3106941f18838485c5c892903a11fa9bb931fb5a/README.md)

> As mentioned earlier Sprockets, which handles assets, changed away from using `Pathname` at all when moving from major version 2 to 3.
>
> — [github.com/danielpclark/faster_path/blob/3106941f18838485c5c892903a…](https://github.com/danielpclark/faster_path/blob/3106941f18838485c5c892903a11fa9bb931fb5a/README.md)

> On Windows, where `join` is currently slower than Ruby's
>
> — [github.com/danielpclark/faster_path/blob/3106941f18838485c5c892903a…](https://github.com/danielpclark/faster_path/blob/3106941f18838485c5c892903a11fa9bb931fb5a/README.md)

> Ruby 3's own `Pathname#absolute?` is a single regexp match, where Ruby 2's walked the path with `chop_basename`, so there is less left to shave off.
>
> — [github.com/danielpclark/faster_path/blob/3106941f18838485c5c892903a…](https://github.com/danielpclark/faster_path/blob/3106941f18838485c5c892903a11fa9bb931fb5a/README.md)

</details>
