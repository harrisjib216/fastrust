# espeak-ng-rs (pure-Rust port of eSpeak NG)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Audio](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust` · `GPL-3.0-or-later` · 🟢 active

> A pure-Rust port of the eSpeak NG speech synthesizer whose '9,000x faster' claim is a comparison with launching the C program in a subprocess, and does not match its own benchmark report.

| | |
|---|---|
| **Beats** | The eSpeak NG C text-to-speech engine, invoked as the espeak-ng command-line program in a subprocess |
| **Claimed result** | README: first-phoneme latency Rust ~606 ns vs C subprocess ~5.5 ms, ~9 000x; synthesizer 380x real time. BENCHMARK.md (2026-05-11, Darwin arm64, rustc 1.95.0): latency/first_phoneme c_cli de/guten 10.121 ms and en/hello 7.877 ms vs rust de/guten 129.998 µs, en/hello 150.481 µs, fr/bonjour 112.122 µs. Roughly 50x to 78x, all of it subprocess start-up (derived from page data) |
| **Workload** | Time from a text input to the first phoneme for short words and phrases (de 'guten', en 'hello', fr 'bonjour'): the Rust library called in process versus the espeak-ng CLI launched as a subprocess per call, which includes process spawn, library initialisation and data-file loading. |
| **Metric** | latency |
| **Hardware** | Apple silicon Mac (Darwin 25.4.0 arm64) |
| **OS** | macOS (Darwin 25.4.0) |
| **Toolchain** | rustc 1.95.0 (2026-04-14), Criterion |
| **Measured** | 2026-05-11 |
| **Last commit** | 2026-11-28 |
| **Platforms** | Any Rust target (pure Rust; needs eSpeak NG data files for authentic voices) |
| **Install** | cargo add espeak-ng (cargo install espeak-ng for the CLI) |
| **Links** | [repository](https://github.com/eugenehp/espeak-ng-rs) · [documentation](https://docs.rs/espeak-ng) · [benchmark](https://github.com/eugenehp/espeak-ng-rs/blob/ab792ae67e81e2991785605cc7eb09ee0487b5a2/README.md) |

## Verdict

The README's '~9 000x' first-phoneme speedup compares an in-process Rust call with spawning the espeak-ng binary for every request, which the README itself says accounts for the whole difference, so it measures process start-up rather than either engine. Its numbers also do not match the committed benchmark report, where the Rust first-phoneme latency is 112 to 172 us rather than ~606 ns, a ratio of roughly 50x (derived from page data), and the report's header says eSpeak NG was not installed for that run. No comparison against libespeak-ng called in process is published.

**Why tier D:** First-party and internally inconsistent: the README's headline figures cannot be found in the committed Criterion report, and the baseline is a subprocess rather than the C library.

## Use it when

- You need eSpeak NG-compatible phonemization or synthesis inside a Rust program without linking the C library
- You currently shell out to espeak-ng per request and want to avoid the process start-up cost

## Skip it when

- You already link libespeak-ng in process: no comparison against the library itself is published
- You need exact parity with upstream in every case: the README notes -x output can still diverge in a few stress edge cases

## How it is fast

There is no engine-level speedup claimed: the gain comes from calling the dictionary lookup and rule engine in process instead of starting a new espeak-ng process, initialising the shared library and loading its data files for every request.

## What it costs

- GPL-3.0-or-later, like eSpeak NG
- Needs eSpeak NG's data files for authentic voices; the data-free path uses a generic formant voice

## Problems with the evidence

- The baseline is a subprocess per call, so the ratio measures process creation and initialisation, not synthesis
- The README's ~606 ns and ~5.5 ms do not appear in the committed BENCHMARK.md, whose Rust first-phoneme rows are 112 to 172 µs and C rows 7.2 to 10.1 ms
- BENCHMARK.md's header reports 'eSpeak NG: not installed' while still listing C subprocess rows, and notes that some Rust rows measured stub code at the time
- Single Apple silicon machine; first-party

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-08</summary>

> | First-phoneme latency | **~606 ns** | ~5.5 ms | **~9 000×** | | Synthesizer throughput | **380× real-time** | — | — |
>
> — [github.com/eugenehp/espeak-ng-rs/blob/ab792ae67e81e2991785605cc7eb0…](https://github.com/eugenehp/espeak-ng-rs/blob/ab792ae67e81e2991785605cc7eb09ee0487b5a2/README.md)

> The Rust speedup over C subprocess comes entirely from eliminating process-spawn and shared-library initialisation overhead — the in-process dictionary lookup + rule engine returns the first phoneme in under a microsecond.
>
> — [github.com/eugenehp/espeak-ng-rs/blob/ab792ae67e81e2991785605cc7eb0…](https://github.com/eugenehp/espeak-ng-rs/blob/ab792ae67e81e2991785605cc7eb09ee0487b5a2/README.md)

> Generated: 2026-05-11 18:46 UTC   Platform: `Darwin 25.4.0 arm64`   Rust: `rustc 1.95.0 (59807616e 2026-04-14)`   eSpeak NG: `not installed`
>
> — [github.com/eugenehp/espeak-ng-rs/blob/ab792ae67e81e2991785605cc7eb0…](https://github.com/eugenehp/espeak-ng-rs/blob/ab792ae67e81e2991785605cc7eb09ee0487b5a2/BENCHMARK.md)

> > During the stub phase, Rust `text_to_ipa` rows measure error-path overhead > only and will be replaced by real numbers as each module is implemented.
>
> — [github.com/eugenehp/espeak-ng-rs/blob/ab792ae67e81e2991785605cc7eb0…](https://github.com/eugenehp/espeak-ng-rs/blob/ab792ae67e81e2991785605cc7eb09ee0487b5a2/BENCHMARK.md)

> | c_cli    | de/guten       | 10.121 ms  | ±2.490 ms   | | c_cli    | en/hello       | 7.877 ms   | ±339.980 µs |
>
> — [github.com/eugenehp/espeak-ng-rs/blob/ab792ae67e81e2991785605cc7eb0…](https://github.com/eugenehp/espeak-ng-rs/blob/ab792ae67e81e2991785605cc7eb09ee0487b5a2/BENCHMARK.md)

> | rust     | de/guten       | 129.998 µs | ±2.594 µs   | | rust     | en/hello       | 150.481 µs | ±4.226 µs   |
>
> — [github.com/eugenehp/espeak-ng-rs/blob/ab792ae67e81e2991785605cc7eb0…](https://github.com/eugenehp/espeak-ng-rs/blob/ab792ae67e81e2991785605cc7eb09ee0487b5a2/BENCHMARK.md)

> | rust     | fr/bonjour     | 112.122 µs | ±2.932 µs   |
>
> — [github.com/eugenehp/espeak-ng-rs/blob/ab792ae67e81e2991785605cc7eb0…](https://github.com/eugenehp/espeak-ng-rs/blob/ab792ae67e81e2991785605cc7eb09ee0487b5a2/BENCHMARK.md)

> - **c\_cli** benchmarks include subprocess spawn + espeak-ng initialisation +   data file loading on every call
>
> — [github.com/eugenehp/espeak-ng-rs/blob/ab792ae67e81e2991785605cc7eb0…](https://github.com/eugenehp/espeak-ng-rs/blob/ab792ae67e81e2991785605cc7eb09ee0487b5a2/BENCHMARK.md)

> license     = "GPL-3.0-or-later"
>
> — [github.com/eugenehp/espeak-ng-rs/blob/ab792ae67e81e2991785605cc7eb0…](https://github.com/eugenehp/espeak-ng-rs/blob/ab792ae67e81e2991785605cc7eb09ee0487b5a2/Cargo.toml)

</details>
