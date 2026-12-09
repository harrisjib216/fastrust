# go-aho-corasick (BurntSushi's aho-corasick for Go via wazero)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust cores for Go, JVM and .NET](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (BurntSushi's aho-corasick compiled to WebAssembly and hosted by wazero; optional cgo)` · `MIT` · 🟢 active

> BurntSushi's aho-corasick wrapped for Go through WebAssembly; faster than the pure-Go port with 4+ patterns, slower with 1-3, and a wash in a real WAF.

| | |
|---|---|
| **Beats** | petar-dambovaliev/aho-corasick, the pure-Go port it is a drop-in for |
| **Claimed result** | Sample benchstat run, columns petar-dambovaliev/aho-corasick / this library on wazero (default) / this library via cgo: random one-byte match 51.3 / 147.5 / 74.7 µs; random four-byte no-match 158 / 56 / 2 µs; sherlock alt2 813 / 1002 / 209 µs; sherlock alt3 9.61 / 3.56 / 0.26 ms; sherlock alt6 9.54 / 0.30 / 0.01 ms; sherlock 5000 words 21.6 / 18.6 / 8.4 ms; WAF POST 100000 1.88 / 1.87 / 1.88 s |
| **Workload** | BurntSushi's aho-corasick microbenchmarks (random corpora with 1-5,000 patterns, Sherlock Holmes text with name alternations and dictionaries) plus Coraza with the OWASP Core Rule Set replacing its pm matcher. |
| **Metric** | time per operation |
| **Hardware** | GitHub Actions hosted runner (benchmarks at GOMAXPROCS 2) |
| **Toolchain** | go test -bench compared with benchstat; Rust aho-corasick compiled to WebAssembly and run on wazero, or linked through cgo with the aho_corasick_cgo build tag |
| **Last commit** | 2026-12-01 |
| **Platforms** | Any Go target, cgo not required; TinyGo WASM; cgo mode needs a built libaho_corasick |
| **Install** | go get github.com/wasilibs/go-aho-corasick (replace the petar-dambovaliev/aho-corasick import) |
| **Links** | [repository](https://github.com/wasilibs/go-aho-corasick) · [documentation](https://pkg.go.dev/github.com/wasilibs/go-aho-corasick) · [benchmark](https://github.com/wasilibs/go-aho-corasick/blob/4255f6359765a49c4373da4e596319b635df3c2e/README.md) |

## Verdict

In the published sample the default WebAssembly build is slower than the pure-Go library with one to three patterns (147.5 vs 51.3 µs for one-byte matches) and on some name searches (1002 vs 813 µs), roughly even on 5,000-word dictionaries (18.6 vs 21.6 ms), and much faster on some 4+ pattern cases (3.56 vs 9.61 ms, 0.30 vs 9.54 ms); on the real-world WAF benchmark all variants are equal. The opt-in cgo build is faster across the board. The README states this mixed picture itself.

**Why tier C:** First-party; the benchmarks run in CI and the harness is public, but the numbers are one sample run on shared GitHub Actions runners and the README table does not label its columns (their order comes from build/main.go).

## Use it when

- Go code matching many literal patterns (4+) against large text, especially when you can't tell in advance whether a DFA will pay off
- TinyGo WebAssembly builds, where the README says it performs significantly better
- You can use the cgo build, which was faster in every published case

## Skip it when

- One to three patterns: the pure-Go library was faster in the sample
- Matching is a small part of the work, as in the WAF benchmark

## How it is fast

The Rust crate picks between an NFA, a contiguous NFA and a DFA for each pattern set and has literal prefilters, where the Go port uses one automaton chosen by a flag. Under wazero every call crosses into a WebAssembly sandbox and the compiled code runs slower than native, which costs the small-pattern cases; linked through cgo the crate runs at native speed.

## What it costs

- Ships a WebAssembly module and pulls in the wazero runtime
- The cgo mode needs a separately built Rust library and linker flags

## Problems with the evidence

- One sample run on shared CI runners; the README warns the runners are noisy
- The README's result table has no column headers; the order (pure Go, wazero, cgo) is from the build script

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-09</summary>

> go-aho-corasick is a library for aho-corasick which wraps the Rust [BurntSushi/aho-corasick][2]
>
> — [github.com/wasilibs/go-aho-corasick/blob/4255f6359765a49c4373da4e59…](https://github.com/wasilibs/go-aho-corasick/blob/4255f6359765a49c4373da4e596319b635df3c2e/README.md)

> performs quite well, but this library seems to perform better with 4+ patterns, and larger ones.
>
> — [github.com/wasilibs/go-aho-corasick/blob/4255f6359765a49c4373da4e59…](https://github.com/wasilibs/go-aho-corasick/blob/4255f6359765a49c4373da4e596319b635df3c2e/README.md)

> Benchmarks are run against every commit in the [bench][4] workflow. GitHub action runners are highly
>
> — [github.com/wasilibs/go-aho-corasick/blob/4255f6359765a49c4373da4e59…](https://github.com/wasilibs/go-aho-corasick/blob/4255f6359765a49c4373da4e596319b635df3c2e/README.md)

> BurntSushi/random/onebyte/match/default-2 51.3µs ± 3% 147.5µs ± 0% 74.7µs ± 1%
>
> — [github.com/wasilibs/go-aho-corasick/blob/4255f6359765a49c4373da4e59…](https://github.com/wasilibs/go-aho-corasick/blob/4255f6359765a49c4373da4e596319b635df3c2e/README.md)

> BurntSushi/random/fourbytes/nomatch/default-2 158µs ± 0% 56µs ± 1% 2µs ± 1%
>
> — [github.com/wasilibs/go-aho-corasick/blob/4255f6359765a49c4373da4e59…](https://github.com/wasilibs/go-aho-corasick/blob/4255f6359765a49c4373da4e596319b635df3c2e/README.md)

> BurntSushi/sherlock/name/alt2/default-2 813µs ± 1% 1002µs ± 0% 209µs ± 0%
>
> — [github.com/wasilibs/go-aho-corasick/blob/4255f6359765a49c4373da4e59…](https://github.com/wasilibs/go-aho-corasick/blob/4255f6359765a49c4373da4e596319b635df3c2e/README.md)

> BurntSushi/sherlock/name/alt3/default-2 9.61ms ± 0% 3.56ms ± 1% 0.26ms ± 0%
>
> — [github.com/wasilibs/go-aho-corasick/blob/4255f6359765a49c4373da4e59…](https://github.com/wasilibs/go-aho-corasick/blob/4255f6359765a49c4373da4e596319b635df3c2e/README.md)

> BurntSushi/sherlock/name/alt6/default-2 9.54ms ± 0% 0.30ms ± 0% 0.01ms ± 0%
>
> — [github.com/wasilibs/go-aho-corasick/blob/4255f6359765a49c4373da4e59…](https://github.com/wasilibs/go-aho-corasick/blob/4255f6359765a49c4373da4e596319b635df3c2e/README.md)

> BurntSushi/sherlock/5000words/default-2 21.6ms ± 0% 18.6ms ± 0% 8.4ms ± 0%
>
> — [github.com/wasilibs/go-aho-corasick/blob/4255f6359765a49c4373da4e59…](https://github.com/wasilibs/go-aho-corasick/blob/4255f6359765a49c4373da4e596319b635df3c2e/README.md)

> WAF/POST/100000-2 1.88s ± 0% 1.87s ± 1% 1.88s ± 1%
>
> — [github.com/wasilibs/go-aho-corasick/blob/4255f6359765a49c4373da4e59…](https://github.com/wasilibs/go-aho-corasick/blob/4255f6359765a49c4373da4e596319b635df3c2e/README.md)

> In all cases, the libraries perform the same, within noise.
>
> — [github.com/wasilibs/go-aho-corasick/blob/4255f6359765a49c4373da4e59…](https://github.com/wasilibs/go-aho-corasick/blob/4255f6359765a49c4373da4e596319b635df3c2e/README.md)

> stdlib := run(benchModeSTDLib, "_stdlib")
>
> — [github.com/wasilibs/go-aho-corasick/blob/4255f6359765a49c4373da4e59…](https://github.com/wasilibs/go-aho-corasick/blob/4255f6359765a49c4373da4e596319b635df3c2e/build/main.go)

> wazero := run(benchModeWazero, "")
>
> — [github.com/wasilibs/go-aho-corasick/blob/4255f6359765a49c4373da4e59…](https://github.com/wasilibs/go-aho-corasick/blob/4255f6359765a49c4373da4e596319b635df3c2e/build/main.go)

> cgo := run(benchModeCGO, "_cgo")
>
> — [github.com/wasilibs/go-aho-corasick/blob/4255f6359765a49c4373da4e59…](https://github.com/wasilibs/go-aho-corasick/blob/4255f6359765a49c4373da4e596319b635df3c2e/build/main.go)

> import ac "github.com/petar-dambovaliev/aho-corasick"
>
> — [github.com/wasilibs/go-aho-corasick/blob/4255f6359765a49c4373da4e59…](https://github.com/wasilibs/go-aho-corasick/blob/4255f6359765a49c4373da4e596319b635df3c2e/benchmarks_default_test.go)

</details>
