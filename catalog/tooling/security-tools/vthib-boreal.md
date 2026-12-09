# boreal (YARA-compatible scanning engine)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Security scanning and forensics](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> YARA-compatible scanning engine in Rust; in its own benchmark scans 2x to 9x faster than libyara on 27 of 28 rule-set and file pairs, with compile times close to YARA's.

| | |
|---|---|
| **Beats** | YARA (libyara through the yara crate 0.32, vendored), with YARA-X 1.21 or later alongside |
| **Claimed result** | Scan time, YARA vs boreal: Orion rules on vulkan-1.dll 6.08 ms vs 1.04 ms, firefox.msi 345 ms vs 37.1 ms, tests.exe 963 ms vs 176 ms; reversinglabs on firefox.msi 350 ms vs 41.2 ms, tests.exe 1.54 s vs 380 ms; panopticon on tests.exe 889 ms vs 109 ms; icewater on firefox.msi 276 ms vs 47.4 ms; signature-base on vulkan-1.dll 18.5 ms vs 5.99 ms, tests.exe 1.99 s vs 962 ms; c0ffee on vulkan-1.dll 213 ms vs 216 ms (the one loss), and on the larger files 313 ns where YARA takes 727 ms to 25.9 s because no rule needs a string scan. Compilation: Orion 25.8 ms vs 35.9 ms, reversinglabs 214 ms vs 319 ms, c0ffee 6.18 s vs 223 ms. Deserialization: signature-base 45.7 ms vs 148 ms. |
| **Workload** | Scanning four Windows binaries (737 KiB to 157 MiB) with seven public rule sets (100 to 16,431 rules), plus compiling, serializing and deserializing those rule sets; criterion via cargo bench |
| **Metric** | time |
| **Hardware** | Intel Core Ultra 7 265H, SSD |
| **Toolchain** | boreal 1.4 from the repository, yara crate 0.32 (vendored libyara), yara-x 1.21 or later; criterion via cargo bench (rustc not stated) |
| **Measured** | 2026-10-11 |
| **Last commit** | 2026-10-16 |
| **Platforms** | Linux, macOS and Windows; Rust crate, CLI and Python bindings (boreal-python) |
| **Install** | cargo add boreal, cargo install boreal-cli, or pip install boreal-python |
| **Links** | [repository](https://github.com/vthib/boreal) · [documentation](https://docs.rs/boreal) · [benchmark](https://github.com/vthib/boreal/blob/7010b5e9675ff62b4c8dd17a2f50f3470f1a99c8/benches/README.md) |

## Verdict

The claim is 'improved performances in most cases, especially when using a few hundred rules', and the benchmark bears it out: boreal scanned faster than libyara in 27 of 28 rule-set and file pairs, typically 3.5x to 9x on the rule sets of 100 to 1,240 rules and about 2x on signature-base's 5,904 rules, losing only one by 1%. Compilation is about level with YARA (79% to 149% of its time, much faster on c0ffee) and loading serialized rules is 2x to 3.7x slower on most sets.

**Why tier A:** First-party, but the criterion benchmark is in the repository with a script that pins every rule set to a commit, the competitor crate versions are in its Cargo.toml, and the CPU is stated (Intel Core Ultra 7 265H, SSD); rustc and OS are not.

## Use it when

- Embedding YARA scanning in a Rust program that needs full YARA 4.5.5 rule compatibility, including process scanning
- Rule sets of a few hundred rules, where it measured about 3.5x to 9x faster than libyara
- Rules whose conditions (such as filesize limits) let most files be skipped without scanning

## Skip it when

- Very large rule sets such as signature-base, where the lead narrows to about 2x and the compiled rules take 48.6 MiB against YARA's 28.6 MiB
- Workloads that reload serialized rules often, where deserialization is 2x to 3.7x slower than YARA on most sets

## How it is fast

It matches extracted literals with an Aho-Corasick automaton and validates and runs regexes with the regex-automata crate's DFA and NFA engines rather than YARA's bytecode virtual machine, scans only for the strings a rule can actually use, and skips the string scan entirely when every rule's condition can be decided without it (for example a filesize bound), which is where the nanosecond results come from.

## What it costs

- Slightly slower rule compilation than YARA on five of seven sets (103% to 149% of its time)
- Larger compiled rules than YARA on the largest set (48.6 MiB vs 28.6 MiB for signature-base), though much smaller on the others

## Problems with the evidence

- First-party benchmark on one laptop CPU, with no OS or rustc stated
- The 313 ns c0ffee results measure skipping the scan, not scanning speed; they depend on those rules happening to allow it
- The libyara version is whatever the yara crate 0.32 vendors, and yara-x is given only as a semver range

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-08</summary>

> * Improved performances in most cases, especially when using a few hundred rules.
>
> — [github.com/vthib/boreal/blob/7010b5e9675ff62b4c8dd17a2f50f3470f1a99…](https://github.com/vthib/boreal/blob/7010b5e9675ff62b4c8dd17a2f50f3470f1a99c8/boreal/README.md)

> This optimization applies as long as all rules can be evaluated without needing to scan for their strings. If a single rule needs a scan, then all strings of all rules will be scanned.
>
> — [github.com/vthib/boreal/blob/7010b5e9675ff62b4c8dd17a2f50f3470f1a99…](https://github.com/vthib/boreal/blob/7010b5e9675ff62b4c8dd17a2f50f3470f1a99c8/boreal/README.md)

> Tests done on a Intel 7 265H with an SSD.
>
> — [github.com/vthib/boreal/blob/7010b5e9675ff62b4c8dd17a2f50f3470f1a99…](https://github.com/vthib/boreal/blob/7010b5e9675ff62b4c8dd17a2f50f3470f1a99c8/benches/README.md)

> | vulkan-1.dll (737KiB)  | 6.08 ms | **1.04 ms (17.1%)** | 4.84 ms (79.6%) | | libGLESv2.dll (5.5MiB) | 35.9 ms | **7.22 ms (20.1%)** | 36.4 ms (101%)  | | firefox.msi (56MiB)    | 345 ms  | **37.1 ms (10.7%)** | 278 ms (80.6%)  | | tests.exe (157MiB)     | 963 ms  | **176 ms (18.2%)**  | 827 ms (85.9%)  |
>
> — [github.com/vthib/boreal/blob/7010b5e9675ff62b4c8dd17a2f50f3470f1a99…](https://github.com/vthib/boreal/blob/7010b5e9675ff62b4c8dd17a2f50f3470f1a99c8/benches/README.md)

> | firefox.msi (56MiB)    | 350 ms  | **41.2 ms (11.8%)** | 87.1 ms (24.9%) | | tests.exe (157MiB)     | 1.54 s  | **380 ms (24.7%)**  | 898 ms (58.3%)  |
>
> — [github.com/vthib/boreal/blob/7010b5e9675ff62b4c8dd17a2f50f3470f1a99…](https://github.com/vthib/boreal/blob/7010b5e9675ff62b4c8dd17a2f50f3470f1a99c8/benches/README.md)

> | tests.exe (157MiB)     | 889 ms  | **109 ms (12.2%)**  | 791 ms (89%)    |
>
> — [github.com/vthib/boreal/blob/7010b5e9675ff62b4c8dd17a2f50f3470f1a99…](https://github.com/vthib/boreal/blob/7010b5e9675ff62b4c8dd17a2f50f3470f1a99c8/benches/README.md)

> | vulkan-1.dll (737KiB)  | 213 ms | 216 ms (101%)        | **63.8 ms (29.9%)** | | libGLESv2.dll (5.5MiB) | 727 ms | **313 ns (\<0.01%)** | 86.4 ms (11.9%)     | | firefox.msi (56MiB)    | 847 ms | **311 ns (\<0.01%)** | 500 ms (59%)        | | tests.exe (157MiB)     | 25.9 s | **313 ns (\<0.01%)** | 2.98 s (11.5%)      |
>
> — [github.com/vthib/boreal/blob/7010b5e9675ff62b4c8dd17a2f50f3470f1a99…](https://github.com/vthib/boreal/blob/7010b5e9675ff62b4c8dd17a2f50f3470f1a99c8/benches/README.md)

> | firefox.msi (56MiB)    | 276 ms  | **47.4 ms (17.2%)** | 73.1 ms (26.5%)      |
>
> — [github.com/vthib/boreal/blob/7010b5e9675ff62b4c8dd17a2f50f3470f1a99…](https://github.com/vthib/boreal/blob/7010b5e9675ff62b4c8dd17a2f50f3470f1a99c8/benches/README.md)

> | vulkan-1.dll (737KiB)  | 18.5 ms | **5.99 ms (32.3%)** | 11.5 ms (61.8%) | | libGLESv2.dll (5.5MiB) | 71.4 ms | **36.6 ms (51.3%)** | 59.4 ms (83.2%) | | firefox.msi (56MiB)    | 382 ms  | **178 ms (46.6%)**  | 285 ms (74.7%)  | | tests.exe (157MiB)     | 1.99 s  | **962 ms (48.5%)**  | 1.47 s (74.1%)  |
>
> — [github.com/vthib/boreal/blob/7010b5e9675ff62b4c8dd17a2f50f3470f1a99…](https://github.com/vthib/boreal/blob/7010b5e9675ff62b4c8dd17a2f50f3470f1a99c8/benches/README.md)

> | [Orion](https://github.com/StrangerealIntel/Orion.git) (176 rules, 759 strings)                       | **25.8 ms** | 35.9 ms (139%)     | 251 ms (972%)  |
>
> — [github.com/vthib/boreal/blob/7010b5e9675ff62b4c8dd17a2f50f3470f1a99…](https://github.com/vthib/boreal/blob/7010b5e9675ff62b4c8dd17a2f50f3470f1a99c8/benches/README.md)

> | [reversinglabs](https://github.com/reversinglabs/reversinglabs-yara-rules) (1240 rules, 1975 strings) | **214 ms**  | 319 ms (149%)      | 2.12 s (992%)  |
>
> — [github.com/vthib/boreal/blob/7010b5e9675ff62b4c8dd17a2f50f3470f1a99…](https://github.com/vthib/boreal/blob/7010b5e9675ff62b4c8dd17a2f50f3470f1a99c8/benches/README.md)

> | [c0ffee](https://github.com/Crypt-0n/C0-FF-EE) (123 rules, 5390 strings)                              | 6.18 s      | **223 ms (3.61%)** | 640 ms (10.4%) |
>
> — [github.com/vthib/boreal/blob/7010b5e9675ff62b4c8dd17a2f50f3470f1a99…](https://github.com/vthib/boreal/blob/7010b5e9675ff62b4c8dd17a2f50f3470f1a99c8/benches/README.md)

> | [signature-base](https://github.com/Neo23x0/signature-base) (5904 rules, 33166 strings)               | **45.7 ms** | 148 ms (325%)       | 1.17 s (2550%)  |
>
> — [github.com/vthib/boreal/blob/7010b5e9675ff62b4c8dd17a2f50f3470f1a99…](https://github.com/vthib/boreal/blob/7010b5e9675ff62b4c8dd17a2f50f3470f1a99c8/benches/README.md)

> | [signature-base](https://github.com/Neo23x0/signature-base) (5904 rules, 33166 strings)               | **28.6 MiB** | 48.6 MiB (170%)      | 29.4 MiB (103%)  |
>
> — [github.com/vthib/boreal/blob/7010b5e9675ff62b4c8dd17a2f50f3470f1a99…](https://github.com/vthib/boreal/blob/7010b5e9675ff62b4c8dd17a2f50f3470f1a99c8/benches/README.md)

> yara = { version = "0.32", features = ["vendored"] } yara-x = "1.21"
>
> — [github.com/vthib/boreal/blob/7010b5e9675ff62b4c8dd17a2f50f3470f1a99…](https://github.com/vthib/boreal/blob/7010b5e9675ff62b4c8dd17a2f50f3470f1a99c8/benches/Cargo.toml)

> checkout https://github.com/Neo23x0/signature-base.git signature-base 94a1c48d7ab499879287ff611dfe7f9c56376030
>
> — [github.com/vthib/boreal/blob/7010b5e9675ff62b4c8dd17a2f50f3470f1a99…](https://github.com/vthib/boreal/blob/7010b5e9675ff62b4c8dd17a2f50f3470f1a99c8/benches/retrieve_assets.sh)

</details>
