# ruby_native_statistics (Rust statistics methods on Ruby's Array)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Ruby gems](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Unlicense` · 🟢 active

> Adds mean, median, variance, standard deviation and percentile methods to Ruby's Array in Rust; 4x to 20x faster than block-based Ruby in its own benchmark, against a baseline that skips Array#sum.

| | |
|---|---|
| **Beats** | Hand-written pure-Ruby versions in the gem's benchmark: Enumerable#inject for mean and standard deviation, and Array#sort plus indexing for median |
| **Claimed result** | Ruby 3.4.4, five runs (seconds per call, units not printed): median 0.000676/0.000611/0.000619/0.000620/0.000583 Ruby vs 0.000179/0.000167/0.000127/0.000118/0.000188 native; stdev 0.000780/0.000767/0.000730/0.000718/0.000733 vs 0.000046/0.000027/0.000034/0.000026/0.000043; mean 0.000261/0.000240/0.000242/0.000250/0.000241 vs 0.000033/0.000023/0.000022/0.000028/0.000022 |
| **Workload** | mean, sample standard deviation and median of an Array of the integers 1 to 10,000 (shuffled for median) |
| **Metric** | time per call (Minitest::Benchmark) |
| **Toolchain** | Ruby 3.4.4; magnus 0.9.3, rb-sys 0.9.130, Rust edition 2024 |
| **Last commit** | 2026-12-09 |
| **Platforms** | CRuby 3.3+ via rb_sys |
| **Install** | bundle add ruby_native_statistics |
| **Links** | [repository](https://github.com/corybuecker/ruby-native-statistics) · [documentation](https://rubygems.org/gems/ruby_native_statistics) · [benchmark](https://github.com/corybuecker/ruby-native-statistics/blob/a5d61b6e002a21adc31216c6d1460f0ac5777cb8/README.md) |

## Verdict

The README's five Minitest runs on 10,000 integers have the Rust methods about 10x faster for mean, about 20x for sample standard deviation and about 4x for median (derived from page data). The mean and stdev baselines use inject with a Ruby block rather than Array#sum, the C-implemented method idiomatic Ruby would use, so the gap to idiomatic Ruby is smaller than shown; the median baseline also sorts, as the Rust code does.

**Why tier C:** First-party; the benchmark file is in the repository and the Ruby version is stated, but there is no machine, no units on the table, and Minitest repeats rather than a statistics harness.

## Use it when

- You compute standard deviations, variances or percentiles over large numeric Arrays in Ruby
- You would otherwise write the formulas with inject or each

## Skip it when

- You only need a mean: Array#sum (C) divided by size is the idiomatic baseline and was not measured
- You already use Numo::NArray or another vectorized library

## How it is fast

The extension copies the Array into a Vec<f64> once and loops over it in native code; the Ruby baseline calls a block per element through inject and allocates a Float per intermediate value.

## What it costs

- Monkey-patches Array with new methods
- Values are converted to f64, so very large Integers lose precision

## Problems with the evidence

- Mean and stdev baselines use inject with a block, not Array#sum
- No machine, date or units; the five columns are repeats of the same 10,000-element input
- First-party, learning-project gem by its author's description

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> | bench_ruby_median        | 0.000676 | 0.000611 | 0.000619 | 0.000620 | 0.000583 | | bench_native_median      | 0.000179 | 0.000167 | 0.000127 | 0.000118 | 0.000188 | | bench_ruby_stdev         | 0.000780 | 0.000767 | 0.000730 | 0.000718 | 0.000733 | | bench_native_stdev       | 0.000046 | 0.000027 | 0.000034 | 0.000026 | 0.000043 | | bench_ruby_mean          | 0.000261 | 0.000240 | 0.000242 | 0.…
>
> — [github.com/corybuecker/ruby-native-statistics/blob/a5d61b6e002a21ad…](https://github.com/corybuecker/ruby-native-statistics/blob/a5d61b6e002a21adc31216c6d1460f0ac5777cb8/README.md)

> | Benchmark (Ruby 3.4.4)  | Run 1    | Run 2    | Run 3    | Run 4    | Run 5    |
>
> — [github.com/corybuecker/ruby-native-statistics/blob/a5d61b6e002a21ad…](https://github.com/corybuecker/ruby-native-statistics/blob/a5d61b6e002a21adc31216c6d1460f0ac5777cb8/README.md)

> array.inject { |sum, el| sum + el }.to_f / array.size
>
> — [github.com/corybuecker/ruby-native-statistics/blob/a5d61b6e002a21ad…](https://github.com/corybuecker/ruby-native-statistics/blob/a5d61b6e002a21adc31216c6d1460f0ac5777cb8/test/ruby_native_statistics_benchmark.rb)

> array = (1..10_000).to_a
>
> — [github.com/corybuecker/ruby-native-statistics/blob/a5d61b6e002a21ad…](https://github.com/corybuecker/ruby-native-statistics/blob/a5d61b6e002a21adc31216c6d1460f0ac5777cb8/test/ruby_native_statistics_benchmark.rb)

> I work on this gem in my spare time, mainly for learning purposes.
>
> — [github.com/corybuecker/ruby-native-statistics/blob/a5d61b6e002a21ad…](https://github.com/corybuecker/ruby-native-statistics/blob/a5d61b6e002a21adc31216c6d1460f0ac5777cb8/README.md)

</details>
