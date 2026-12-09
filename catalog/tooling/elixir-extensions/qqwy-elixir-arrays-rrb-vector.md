# ArraysRRBVector (im::Vector as an Elixir Arrays backend via NIFs)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Elixir/Erlang packages (Rustler NIFs)](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `Apache-2.0` · 🔴 abandoned

> A Rust RRB-vector (im::Vector) behind Elixir's Arrays protocol that its own author's benchmarks show slower than Erlang's :array for appends, updates, concatenation and reads below about 32K elements.

| | |
|---|---|
| **Beats** | Erlang's :array module (the ErlangArray backend of the Arrays library) and the Map-based MapArray backend, both pure BEAM |
| **Claimed result** | Average time at 1024 elements, RRBVector vs ErlangArray: append 4.06 μs vs 0.45 μs; random read 797.48 ns vs 245.98 ns; replace 1.88 μs vs 0.38 μs; concat 1635.64 μs vs 402.02 μs. At 1048576 elements random read 1.20 μs vs 3.40 μs (RRBVector faster) |
| **Workload** | Arrays.append/2, Arrays.get/2, Arrays.replace/3 and Arrays.concat/2 on arrays of 32 to 1,048,576 elements |
| **Metric** | average time per operation (Benchee, 500 ms run after 500 ms warmup) |
| **Hardware** | Intel Core i7-6700HQ @ 2.60GHz, 8 logical cores, 7.6 GB |
| **OS** | Linux |
| **Toolchain** | Elixir 1.12.2, Erlang/OTP 24.0.1; Rustler 0.22, im 15.0.0, release profile with LTO and one codegen unit |
| **Measured** | 2021 |
| **Last commit** | 2021-09-09 |
| **Platforms** | Elixir on the BEAM via Rustler |
| **Install** | {:arrays_rrb_vector, "~> 0.1"} in mix.exs |
| **Links** | [repository](https://github.com/Qqwy/elixir-arrays_rrb_vector) · [documentation](https://hexdocs.pm/arrays_rrb_vector) · [benchmark](https://github.com/Qqwy/elixir-arrays_rrb_vector/blob/b9c735bc92941da324d9b858f12aa5b71163e0e4/benchmark_runs/random_access.md) |

## Verdict

The author's own Benchee runs show the Rust RRB-vector slower than Erlang's :array for most operations and sizes: at 1,024 elements appends took 4.06 µs vs 0.45 µs, random reads 797.48 ns vs 245.98 ns, replacements 1.88 µs vs 0.38 µs and concatenation 1635.64 µs vs 402.02 µs. Random reads win only on large arrays (1.20 µs vs 3.40 µs at 1,048,576 elements). The README concludes that NIF call overhead outweighs the data structure, and the library was left at 0.1.0.

**Why tier C:** First-party Benchee suite in the repository with exported results, CPU and Elixir/Erlang versions; numbers come from the exported HTML tables (the README shows only charts), and the run is from 2021.

## Use it when

- Rarely: random reads dominate on arrays of hundreds of thousands of elements and you have measured the gain

## Skip it when

- General array use in Elixir: :array (or Arrays' default backend) was faster for appends, updates and concatenation at every size measured
- You need a maintained dependency

## How it is fast

It isn't, for most operations: every call crosses the NIF boundary and goes through a resource handle, which costs more than :array's tuple-tree operations on the BEAM heap. Only random reads on very large arrays come out ahead, where :array's deeper tree and the BEAM's cache behaviour cost more than the NIF call.

## What it costs

- Each operation crosses the NIF boundary, which costs more than the work for small arrays
- The vector lives in a NIF resource outside the BEAM heap

## Problems with the evidence

- 2021 run on Elixir 1.12 / OTP 24 with short 500 ms measurement windows
- The README shows the results only as charts; the numbers here are from the exported Benchee tables

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-09</summary>

> With benchmarking this implementation against the pure-Elixir implementations of `Arrays` (Erlang's `:array` and a Map-based array) we find out that unfortunately the overhead of calling a NIF overshadows any performance gains that would be obtained from using this close-to-the-metal implementation of a RRBVector.
>
> — [github.com/Qqwy/elixir-arrays_rrb_vector/blob/b9c735bc92941da324d9b…](https://github.com/Qqwy/elixir-arrays_rrb_vector/blob/b9c735bc92941da324d9b858f12aa5b71163e0e4/README.md)

> Since the performance of this library seems subpar, it is unlikely that the library will be developed further
>
> — [github.com/Qqwy/elixir-arrays_rrb_vector/blob/b9c735bc92941da324d9b…](https://github.com/Qqwy/elixir-arrays_rrb_vector/blob/b9c735bc92941da324d9b858f12aa5b71163e0e4/README.md)

> <td style="white-space: nowrap">Intel(R) Core(TM) i7-6700HQ CPU @ 2.60GHz</td>
>
> — [github.com/Qqwy/elixir-arrays_rrb_vector/blob/b9c735bc92941da324d9b…](https://github.com/Qqwy/elixir-arrays_rrb_vector/blob/b9c735bc92941da324d9b858f12aa5b71163e0e4/benchmark_runs/random_access.md)

> <th style="white-space: nowrap">Elixir Version</th> <td style="white-space: nowrap">1.12.2</td> </tr><tr> <th style="white-space: nowrap">Erlang Version</th> <td style="white-space: nowrap">24.0.1</td>
>
> — [github.com/Qqwy/elixir-arrays_rrb_vector/blob/b9c735bc92941da324d9b…](https://github.com/Qqwy/elixir-arrays_rrb_vector/blob/b9c735bc92941da324d9b858f12aa5b71163e0e4/benchmark_runs/random_access.md)

> <td style="white-space: nowrap">Arrays.get/2 (ErlangArray)</td> <td style="white-space: nowrap; text-align: right">4.07 M</td> <td style="white-space: nowrap; text-align: right">245.98 ns</td>
>
> — [github.com/Qqwy/elixir-arrays_rrb_vector/blob/b9c735bc92941da324d9b…](https://github.com/Qqwy/elixir-arrays_rrb_vector/blob/b9c735bc92941da324d9b858f12aa5b71163e0e4/benchmark_runs/random_access.md)

> <td style="white-space: nowrap">Arrays.get/2 (RRBVector)</td> <td style="white-space: nowrap; text-align: right">1.25 M</td> <td style="white-space: nowrap; text-align: right">797.48 ns</td>
>
> — [github.com/Qqwy/elixir-arrays_rrb_vector/blob/b9c735bc92941da324d9b…](https://github.com/Qqwy/elixir-arrays_rrb_vector/blob/b9c735bc92941da324d9b858f12aa5b71163e0e4/benchmark_runs/random_access.md)

> <td style="white-space: nowrap">Arrays.get/2 (RRBVector)</td> <td style="white-space: nowrap; text-align: right">830.11 K</td> <td style="white-space: nowrap; text-align: right">1.20 μs</td>
>
> — [github.com/Qqwy/elixir-arrays_rrb_vector/blob/b9c735bc92941da324d9b…](https://github.com/Qqwy/elixir-arrays_rrb_vector/blob/b9c735bc92941da324d9b858f12aa5b71163e0e4/benchmark_runs/random_access.md)

> <td style="white-space: nowrap">Arrays.get/2 (ErlangArray)</td> <td style="white-space: nowrap; text-align: right">293.80 K</td> <td style="white-space: nowrap; text-align: right">3.40 μs</td>
>
> — [github.com/Qqwy/elixir-arrays_rrb_vector/blob/b9c735bc92941da324d9b…](https://github.com/Qqwy/elixir-arrays_rrb_vector/blob/b9c735bc92941da324d9b858f12aa5b71163e0e4/benchmark_runs/random_access.md)

> __Input: 0001048576 elements__
>
> — [github.com/Qqwy/elixir-arrays_rrb_vector/blob/b9c735bc92941da324d9b…](https://github.com/Qqwy/elixir-arrays_rrb_vector/blob/b9c735bc92941da324d9b858f12aa5b71163e0e4/benchmark_runs/random_access.md)

> <td style="white-space: nowrap">Arrays.append/2 (ErlangArray)</td> <td style="white-space: nowrap; text-align: right">2241.18 K</td> <td style="white-space: nowrap; text-align: right">0.45 μs</td>
>
> — [github.com/Qqwy/elixir-arrays_rrb_vector/blob/b9c735bc92941da324d9b…](https://github.com/Qqwy/elixir-arrays_rrb_vector/blob/b9c735bc92941da324d9b858f12aa5b71163e0e4/benchmark_runs/append.md)

> <td style="white-space: nowrap">Arrays.append/2 (RRBVector)</td> <td style="white-space: nowrap; text-align: right">246.34 K</td> <td style="white-space: nowrap; text-align: right">4.06 μs</td>
>
> — [github.com/Qqwy/elixir-arrays_rrb_vector/blob/b9c735bc92941da324d9b…](https://github.com/Qqwy/elixir-arrays_rrb_vector/blob/b9c735bc92941da324d9b858f12aa5b71163e0e4/benchmark_runs/append.md)

> <td style="white-space: nowrap">Arrays.replace/3 (ErlangArray)</td> <td style="white-space: nowrap; text-align: right">2.62 M</td> <td style="white-space: nowrap; text-align: right">0.38 μs</td>
>
> — [github.com/Qqwy/elixir-arrays_rrb_vector/blob/b9c735bc92941da324d9b…](https://github.com/Qqwy/elixir-arrays_rrb_vector/blob/b9c735bc92941da324d9b858f12aa5b71163e0e4/benchmark_runs/random_update.md)

> <td style="white-space: nowrap">Arrays.replace/3 (RRBVector)</td> <td style="white-space: nowrap; text-align: right">0.53 M</td> <td style="white-space: nowrap; text-align: right">1.88 μs</td>
>
> — [github.com/Qqwy/elixir-arrays_rrb_vector/blob/b9c735bc92941da324d9b…](https://github.com/Qqwy/elixir-arrays_rrb_vector/blob/b9c735bc92941da324d9b858f12aa5b71163e0e4/benchmark_runs/random_update.md)

> <td style="white-space: nowrap">Arrays.concat/2 (ErlangArray)</td> <td style="white-space: nowrap; text-align: right">2.49 K</td> <td style="white-space: nowrap; text-align: right">402.02 μs</td>
>
> — [github.com/Qqwy/elixir-arrays_rrb_vector/blob/b9c735bc92941da324d9b…](https://github.com/Qqwy/elixir-arrays_rrb_vector/blob/b9c735bc92941da324d9b858f12aa5b71163e0e4/benchmark_runs/concat.md)

> <td style="white-space: nowrap">Arrays.concat/2 (RRBVector)</td> <td style="white-space: nowrap; text-align: right">0.61 K</td> <td style="white-space: nowrap; text-align: right">1635.64 μs</td>
>
> — [github.com/Qqwy/elixir-arrays_rrb_vector/blob/b9c735bc92941da324d9b…](https://github.com/Qqwy/elixir-arrays_rrb_vector/blob/b9c735bc92941da324d9b858f12aa5b71163e0e4/benchmark_runs/concat.md)

> __Input: 0000001024 elements__
>
> — [github.com/Qqwy/elixir-arrays_rrb_vector/blob/b9c735bc92941da324d9b…](https://github.com/Qqwy/elixir-arrays_rrb_vector/blob/b9c735bc92941da324d9b858f12aa5b71163e0e4/benchmark_runs/append.md)

</details>
