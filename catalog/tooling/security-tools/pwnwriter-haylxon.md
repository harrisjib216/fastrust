# haylxon (hxn, headless-Chrome web screenshotter)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Security scanning and forensics](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Headless-Chrome screenshot CLI with tab pooling, reported 8x to 14x faster than gowitness, a gap that mostly reflects gowitness's default 3-second delay.

| | |
|---|---|
| **Beats** | gowitness (Go), the common web-screenshot tool for reconnaissance, run with its default settings |
| **Claimed result** | hxn vs gowitness: single URL 360ms vs 3.99s (hxn 11x faster); 5 URLs, 4 tabs 1.81s vs 26.29s (14x); 5 URLs, 8 tabs 1.70s vs 14.67s (8x); gowitness default delay 3 s vs hxn 0 |
| **Workload** | Screenshotting live public websites through headless Chrome: one URL, then a URL list in parallel tabs/threads |
| **Metric** | wall time (hyperfine mean) |
| **Hardware** | GitHub Actions ubuntu-latest runner |
| **OS** | Ubuntu (GitHub Actions ubuntu-latest) |
| **Toolchain** | stable Rust (dtolnay/rust-toolchain), cargo build --release; gowitness built with go install @latest; hyperfine 1.19.0 |
| **Measured** | 2026-06 |
| **Last commit** | 2026-07-28 |
| **Platforms** | Linux, macOS, Windows, Termux; needs a Chrome or Chromium binary or a remote CDP endpoint |
| **Install** | cargo install hxn |
| **Links** | [repository](https://github.com/pwnwriter/haylxon) · [benchmark](https://github.com/pwnwriter/haylxon/blob/3b3cd05d442612e5e4487225d6da48c9c2873596/README.md) |

## Verdict

The 8x to 14x is mostly configuration: gowitness waits 3 seconds after navigation by default while hxn's delay defaults to 0, and the benchmark script does not equalize them, so most of the 3.99 s vs 360 ms single-URL gap is gowitness's sleep. The README's '5 URLs, 4 tabs' rows also do not match the committed script, which uses 10 URLs and 8 tabs.

**Why tier C:** First-party, with a public hyperfine script and GitHub Actions workflow on ubuntu-latest, but only 2 to 3 runs per case against live websites.

## Use it when

- Bulk screenshotting of many URLs where you accept capturing immediately after load

## Skip it when

- Pages render client-side after load: you will need to add a delay, which closes most of the gap
- You need gowitness's database, reporting and technology-fingerprinting features

## How it is fast

It drives Chrome over CDP and reuses a pool of tabs across URLs instead of opening a new page per target, and by default captures as soon as the page loads, with no extra delay.

## What it costs

- No settle delay by default, so screenshots of script-heavy pages can be incomplete

## Problems with the evidence

- Unequal defaults: gowitness --delay 3 vs hxn --delay 0, not adjusted in the benchmark script
- Live internet targets, 2 to 3 runs per case on a shared CI runner
- The README table rows (5 URLs, 4 tabs) do not match the committed script (10 URLs, 8 tabs)

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> Comparison with [gowitness](https://github.com/sensepost/gowitness) on GitHub Actions (`ubuntu-latest`), measured with [hyperfine](https://github.com/sharkdp/hyperfine).
>
> — [github.com/pwnwriter/haylxon/blob/3b3cd05d442612e5e4487225d6da48c9c…](https://github.com/pwnwriter/haylxon/blob/3b3cd05d442612e5e4487225d6da48c9c2873596/README.md)

> | Single URL | 360ms | 3.99s | **hxn 11x faster** |
>
> — [github.com/pwnwriter/haylxon/blob/3b3cd05d442612e5e4487225d6da48c9c…](https://github.com/pwnwriter/haylxon/blob/3b3cd05d442612e5e4487225d6da48c9c2873596/README.md)

> | 5 URLs, 4 tabs | 1.81s | 26.29s | **hxn 14x faster** |
>
> — [github.com/pwnwriter/haylxon/blob/3b3cd05d442612e5e4487225d6da48c9c…](https://github.com/pwnwriter/haylxon/blob/3b3cd05d442612e5e4487225d6da48c9c2873596/README.md)

> | 5 URLs, 8 tabs | 1.70s | 14.67s | **hxn 8x faster** |
>
> — [github.com/pwnwriter/haylxon/blob/3b3cd05d442612e5e4487225d6da48c9c…](https://github.com/pwnwriter/haylxon/blob/3b3cd05d442612e5e4487225d6da48c9c2873596/README.md)

> "gowitness scan single --url https://example.com --write-db=false"
>
> — [github.com/pwnwriter/haylxon/blob/3b3cd05d442612e5e4487225d6da48c9c…](https://github.com/pwnwriter/haylxon/blob/3b3cd05d442612e5e4487225d6da48c9c2873596/.github/benchmark.sh)

> "hxn -f $URL_FILE -b $CHROME_BIN -s -t 8"
>
> — [github.com/pwnwriter/haylxon/blob/3b3cd05d442612e5e4487225d6da48c9c…](https://github.com/pwnwriter/haylxon/blob/3b3cd05d442612e5e4487225d6da48c9c2873596/.github/benchmark.sh)

> /// Define delay for client side loading     #[arg(long, default_value = "0")]
>
> — [github.com/pwnwriter/haylxon/blob/3b3cd05d442612e5e4487225d6da48c9c…](https://github.com/pwnwriter/haylxon/blob/3b3cd05d442612e5e4487225d6da48c9c2873596/src/cli/args.rs)

> scanCmd.PersistentFlags().IntVar(&opts.Scan.Delay, "delay", 3, "Number of seconds delay between navigation and screenshotting")
>
> — [github.com/sensepost/gowitness/blob/601c84367aaf26eae7d1b5181b70633…](https://github.com/sensepost/gowitness/blob/601c84367aaf26eae7d1b5181b70633cb662cf66/cmd/scan.go)

</details>
