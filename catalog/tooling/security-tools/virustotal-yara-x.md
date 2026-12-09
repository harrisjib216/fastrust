# YARA-X (Rust rewrite of YARA)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Security scanning and forensics](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `BSD-3-Clause` · 🟢 active

> VirusTotal's Rust rewrite of YARA; scans faster than libyara in nearly every independent case, but compiles and loads rules several times slower.

| | |
|---|---|
| **Beats** | YARA (libyara, the C implementation; 4.x through the yara crate 0.32 in boreal's benchmark, version not stated in VirusTotal's) |
| **Claimed result** | VirusTotal blog (May 2026): full YARA Forge rule set over 500 random VirusTotal files (~24GB), YARA-X with daachorse 26.152s, YARA-X with aho_corasick 57.584s, legacy YARA 48.275s ('YARA-X with daachorse is 1.85x faster'). Docs: a Bitcoin-address regex rule over a ~200MB file takes more than 20 seconds in YARA and less than a second in YARA-X; a loop over every offset is 5-6x faster. Boreal benchmark, scan time YARA vs YARA-X: reversinglabs rules on firefox.msi 350 ms vs 87.1 ms; panopticon on firefox.msi 335 ms vs 89.3 ms; c0ffee on tests.exe 25.9 s vs 2.98 s; signature-base on tests.exe 1.99 s vs 1.47 s; Orion on libGLESv2.dll 35.9 ms vs 36.4 ms (the one loss). Compilation YARA vs YARA-X: Orion 25.8 ms vs 251 ms; icewater 751 ms vs 13.5 s; signature-base 595 ms vs 3.11 s; c0ffee 6.18 s vs 640 ms. Deserialization: signature-base 45.7 ms vs 1.17 s; reversinglabs 4.1 ms vs 857 ms. |
| **Workload** | Scanning Windows binaries (737 KiB to 157 MiB) with seven public rule sets of 100 to 16,431 rules, plus compiling and (de)serializing those rule sets (boreal); scanning 500 VirusTotal samples (~24 GB) with the YARA Forge full set (VirusTotal) |
| **Metric** | time |
| **Hardware** | Intel Core Ultra 7 265H with an SSD (boreal benchmark); not stated for VirusTotal's run |
| **Toolchain** | yara-x 1.21 or later and libyara through the yara crate 0.32 (vendored), criterion via cargo bench (rustc not stated) |
| **Measured** | 2026-10-11 |
| **Last commit** | 2026-12-05 |
| **Platforms** | Linux, macOS and Windows; CLI (yr), Rust crate, and C, Python and Go APIs |
| **Install** | cargo install yara-x-cli (the yr command), cargo add yara-x, pip install yara-x, or a release binary |
| **Links** | [repository](https://github.com/VirusTotal/yara-x) · [documentation](https://docs.rs/yara-x) · [benchmark](https://github.com/vthib/boreal/blob/7010b5e9675ff62b4c8dd17a2f50f3470f1a99c8/benches/README.md) |

## Verdict

Scanning holds up: boreal's independent benchmark has YARA-X ahead of libyara in 27 of 28 rule-set and file pairs, usually by 1.1x to 4x and by 9x on the regex-heavy c0ffee rules, and VirusTotal's own YARA Forge run has it 1.85x faster since v1.16. But compiling rules is 4x to 18x slower than YARA on six of seven rule sets and loading precompiled rules 20x to 200x slower, so one-off scans with large rule sets can come out slower end to end. Before daachorse (v1.16, May 2026) VirusTotal's own run had it slower than YARA.

**Why tier A:** The fullest numbers come from boreal's criterion benchmark, written by the author of a competing engine, independent of VirusTotal, with public rule sets pinned to commits, the crate versions and the CPU (Intel Core Ultra 7 265H) stated; rustc is not stated. VirusTotal's 1.85x is first-party on a private corpus.

## Use it when

- Long-running scanners that compile rules once and scan many files, where only scan time counts
- Rule sets heavy in regexes, complex hex patterns or loops, where YARA slows down most (25.9 s vs 2.98 s on the c0ffee rules)
- New integrations that can use its Rust, Python, Go or C API

## Skip it when

- One-off CLI scans of a few files with large rule sets, where compilation (13.5 s vs 751 ms for icewater) or loading precompiled rules (1.17 s vs 45.7 ms for signature-base) outweighs the scan
- You need process-memory scanning, which YARA-X does not implement
- Existing programs bound to libyara's API, which YARA-X does not provide

## How it is fast

Atoms extracted from patterns are matched with a double-array Aho-Corasick automaton (daachorse, since v1.16), regexes and hex patterns run on the regex crate's engines and a custom engine instead of YARA's backtracking VM, conditions are compiled to WebAssembly and run by wasmtime, and since v1.16 groups of `matches` against the same value are evaluated together as one RegexSet. Compiling to Wasm is also what makes rule compilation and loading slower.

## What it costs

- Rule compilation 4x to 18x slower than YARA on most rule sets, and loading serialized rules 20x to 200x slower
- Not a drop-in replacement: different C, Python and Go APIs, and about 99% rather than full rule compatibility
- No process scanning

## Problems with the evidence

- Before v1.16 (May 2026) VirusTotal's own run had YARA-X slower than legacy YARA on YARA Forge (57.584s vs 48.275s); older versions may not see these gains
- VirusTotal's 1.85x is first-party on a private corpus with no hardware or YARA version stated
- boreal's benchmark is by a competitor, on one laptop CPU, with the yara-x version given only as a semver range
- Some sub-millisecond results on 157 MiB files reflect rules whose conditions let the engine skip scanning, not scan throughput

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-08</summary>

> Using the full rule set from [YARA Forge](https://yarahq.github.io/) across a corpus of 500 random VirusTotal files (totaling ~24GB), `daachorse` achieved remarkable benchmark results:
>
> — [github.com/VirusTotal/yara-x/blob/4d3ad304649a894473091039400c1d423…](https://github.com/VirusTotal/yara-x/blob/4d3ad304649a894473091039400c1d423d41310b/site/content/blog/yara-x-just-got-faster/index.md)

> | YARA-X (daachorse) | 26.152s | — | | YARA-X (aho_corasick) | 57.584s | YARA-X with daachorse is 2.20x faster | | YARA (legacy) | 48.275s | YARA-X with daachorse is 1.85x faster |
>
> — [github.com/VirusTotal/yara-x/blob/4d3ad304649a894473091039400c1d423…](https://github.com/VirusTotal/yara-x/blob/4d3ad304649a894473091039400c1d423d41310b/site/content/blog/yara-x-just-got-faster/index.md)

> Starting with YARA-X v1.16.0, you can enjoy this improvement.
>
> — [github.com/VirusTotal/yara-x/blob/4d3ad304649a894473091039400c1d423…](https://github.com/VirusTotal/yara-x/blob/4d3ad304649a894473091039400c1d423d41310b/site/content/blog/yara-x-just-got-faster/index.md)

> date: 2026-05-13T13:20:00+02:00
>
> — [github.com/VirusTotal/yara-x/blob/4d3ad304649a894473091039400c1d423…](https://github.com/VirusTotal/yara-x/blob/4d3ad304649a894473091039400c1d423d41310b/site/content/blog/yara-x-just-got-faster/index.md)

> If you scan a relatively large file (let's say ~200MB), this rule will take more than 20 seconds in YARA, but less than a second in YARA-X.
>
> — [github.com/VirusTotal/yara-x/blob/4d3ad304649a894473091039400c1d423…](https://github.com/VirusTotal/yara-x/blob/4d3ad304649a894473091039400c1d423d41310b/site/content/docs/intro/yara_vs_yara-x.md)

> This rule will be 5-6x faster in YARA-X than in YARA:
>
> — [github.com/VirusTotal/yara-x/blob/4d3ad304649a894473091039400c1d423…](https://github.com/VirusTotal/yara-x/blob/4d3ad304649a894473091039400c1d423d41310b/site/content/docs/intro/yara_vs_yara-x.md)

> Process scanning is not implemented in YARA-X yet.
>
> — [github.com/VirusTotal/yara-x/blob/4d3ad304649a894473091039400c1d423…](https://github.com/VirusTotal/yara-x/blob/4d3ad304649a894473091039400c1d423d41310b/site/content/docs/intro/yara_vs_yara-x.md)

> Tests done on a Intel 7 265H with an SSD.
>
> — [github.com/vthib/boreal/blob/7010b5e9675ff62b4c8dd17a2f50f3470f1a99…](https://github.com/vthib/boreal/blob/7010b5e9675ff62b4c8dd17a2f50f3470f1a99c8/benches/README.md)

> | libGLESv2.dll (5.5MiB) | 35.9 ms | **7.22 ms (20.1%)** | 36.4 ms (101%)  |
>
> — [github.com/vthib/boreal/blob/7010b5e9675ff62b4c8dd17a2f50f3470f1a99…](https://github.com/vthib/boreal/blob/7010b5e9675ff62b4c8dd17a2f50f3470f1a99c8/benches/README.md)

> | firefox.msi (56MiB)    | 350 ms  | **41.2 ms (11.8%)** | 87.1 ms (24.9%) |
>
> — [github.com/vthib/boreal/blob/7010b5e9675ff62b4c8dd17a2f50f3470f1a99…](https://github.com/vthib/boreal/blob/7010b5e9675ff62b4c8dd17a2f50f3470f1a99c8/benches/README.md)

> | firefox.msi (56MiB)    | 335 ms  | **37.6 ms (11.2%)** | 89.3 ms (26.7%) |
>
> — [github.com/vthib/boreal/blob/7010b5e9675ff62b4c8dd17a2f50f3470f1a99…](https://github.com/vthib/boreal/blob/7010b5e9675ff62b4c8dd17a2f50f3470f1a99c8/benches/README.md)

> | tests.exe (157MiB)     | 25.9 s | **313 ns (\<0.01%)** | 2.98 s (11.5%)      |
>
> — [github.com/vthib/boreal/blob/7010b5e9675ff62b4c8dd17a2f50f3470f1a99…](https://github.com/vthib/boreal/blob/7010b5e9675ff62b4c8dd17a2f50f3470f1a99c8/benches/README.md)

> | tests.exe (157MiB)     | 1.99 s  | **962 ms (48.5%)**  | 1.47 s (74.1%)  |
>
> — [github.com/vthib/boreal/blob/7010b5e9675ff62b4c8dd17a2f50f3470f1a99…](https://github.com/vthib/boreal/blob/7010b5e9675ff62b4c8dd17a2f50f3470f1a99c8/benches/README.md)

> | [Orion](https://github.com/StrangerealIntel/Orion.git) (176 rules, 759 strings)                       | **25.8 ms** | 35.9 ms (139%)     | 251 ms (972%)  |
>
> — [github.com/vthib/boreal/blob/7010b5e9675ff62b4c8dd17a2f50f3470f1a99…](https://github.com/vthib/boreal/blob/7010b5e9675ff62b4c8dd17a2f50f3470f1a99c8/benches/README.md)

> | [c0ffee](https://github.com/Crypt-0n/C0-FF-EE) (123 rules, 5390 strings)                              | 6.18 s      | **223 ms (3.61%)** | 640 ms (10.4%) | | [icewater](https://github.com/SupportIntelligence/Icewater) (16431 rules, 13155 strings)              | **751 ms**  | 819 ms (109%)      | 13.5 s (1800%) | | [signature-base](https://github.com/Neo23x0/signature-base) (5904 rules, 33166 str…
>
> — [github.com/vthib/boreal/blob/7010b5e9675ff62b4c8dd17a2f50f3470f1a99…](https://github.com/vthib/boreal/blob/7010b5e9675ff62b4c8dd17a2f50f3470f1a99c8/benches/README.md)

> | [reversinglabs](https://github.com/reversinglabs/reversinglabs-yara-rules) (1240 rules, 1975 strings) | **4.1 ms**  | 10.2 ms (250%)      | 857 ms (20900%) |
>
> — [github.com/vthib/boreal/blob/7010b5e9675ff62b4c8dd17a2f50f3470f1a99…](https://github.com/vthib/boreal/blob/7010b5e9675ff62b4c8dd17a2f50f3470f1a99c8/benches/README.md)

> | [signature-base](https://github.com/Neo23x0/signature-base) (5904 rules, 33166 strings)               | **45.7 ms** | 148 ms (325%)       | 1.17 s (2550%)  |
>
> — [github.com/vthib/boreal/blob/7010b5e9675ff62b4c8dd17a2f50f3470f1a99…](https://github.com/vthib/boreal/blob/7010b5e9675ff62b4c8dd17a2f50f3470f1a99c8/benches/README.md)

> yara = { version = "0.32", features = ["vendored"] } yara-x = "1.21"
>
> — [github.com/vthib/boreal/blob/7010b5e9675ff62b4c8dd17a2f50f3470f1a99…](https://github.com/vthib/boreal/blob/7010b5e9675ff62b4c8dd17a2f50f3470f1a99c8/benches/Cargo.toml)

</details>
