# scrubber_rb (PII and secret redaction for Ruby logs)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Ruby gems](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (Ruby extension)` · `MIT` · 🟢 active

> Rust-cored PII and secret redaction for Ruby logs: 13-16.9x logstop's throughput on logstop's own detectors, and 38x a pure-Ruby port of its full detector set.

| | |
|---|---|
| **Beats** | logstop 0.4.1, the established pure-Ruby log filter, and a pure-Ruby reference implementation of scrubber_rb's own detector set |
| **Claimed result** | 100 MB synthetic log corpus, ruby 3.3.0 on arm64-darwin24, single thread: logstop's default detectors 153.6 vs 9.1 MB/s (16.9x), plus ip and mac 112.9 vs 8.7 MB/s (13.0x); all 14 detectors vs a pure-Ruby reference 50.4 vs 1.3 MB/s (38.2x); one log line 1.24 vs 102.98 µs (83x) |
| **Workload** | Redact a seeded 100 MB synthetic production-style log corpus (about 12% of lines carry something redactable) in a single thread, best of 2-3 passes; per-line latency on one log line. |
| **Metric** | throughput |
| **Hardware** | Apple Silicon Mac (arm64-darwin24; model not stated) |
| **OS** | macOS |
| **Toolchain** | Ruby 3.3.0; scrubber_rb 0.1.x (regex and aho-corasick crates); logstop 0.4.1 |
| **Measured** | 2026-08-16 |
| **Last commit** | 2026-09-04 |
| **Platforms** | CRuby; precompiled gems for Linux (x86_64/aarch64, glibc and musl) and macOS |
| **Install** | gem 'scrubber_rb' |
| **Links** | [repository](https://github.com/TheSoloHacker47/scrubber-rb) · [documentation](https://rubygems.org/gems/scrubber_rb) · [benchmark](https://github.com/TheSoloHacker47/scrubber-rb/blob/8f0cc7c0ef780e93d017dfef67295cb9e1b588cf/README.md) |

## Verdict

Restricted to logstop's own five default detectors on a 100 MB synthetic log corpus, scrubber_rb filters 153.6 MB/s against logstop's 9.1 MB/s (16.9x), and 13.0x with IP and MAC added. Against a pure-Ruby rewrite of its full 14-detector set, which a spec checks for identical redactions, it is 38.2x faster on the corpus and 83x per log line. The detectors don't match logstop's exactly (scrubber_rb checks Luhn and card lengths, logstop also matches percent-encoded values), which the README spells out.

**Why tier C:** First-party; generated tables, the corpus generator and benchmark scripts are in the repository and the Ruby version is stated, but the machine is given only as arm64-darwin24 and results are best of 2-3 passes.

## Use it when

- Scrubbing every Rails.logger line or error-tracker payload, where per-line cost is on the hot path
- You need checksum-validated detectors (Luhn, Verhoeff, IBAN mod-97) and secret patterns logstop lacks

## Skip it when

- You need percent-encoded values (%40, %2B) redacted inline, which logstop does and scrubber_rb does not
- You can't use a native extension and logstop's detector set is enough

## How it is fast

One Aho-Corasick pass over literal anchors (AKIA, -----BEGIN, ghp_, password) rules out most detectors before any regex runs, then a single RegexSet pass in Rust's linear-time regex engine handles the rest. Ruby's Onigmo is a backtracking engine without a RegexSet, so every alternative in a combined pattern stays live on every byte.

## What it costs

- A native gem (precompiled for common platforms)
- Custom Ruby regexes must translate to Rust regex syntax (no backreferences or lookaround)

## Problems with the evidence

- First-party, on one Apple Silicon machine and a synthetic corpus
- The detector sets differ from logstop's in what they redact, so the comparison is close to but not exactly like for like

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> | logstop defaults (`url_password`, `email`, `credit_card`, `phone`, `ssn`) | **153.6 MB/s** | 9.1 MB/s | 16.9x |
>
> — [github.com/TheSoloHacker47/scrubber-rb/blob/8f0cc7c0ef780e93d017dfe…](https://github.com/TheSoloHacker47/scrubber-rb/blob/8f0cc7c0ef780e93d017dfef67295cb9e1b588cf/README.md)

> | + `ip` and `mac` | **112.9 MB/s** | 8.7 MB/s | 13.0x |
>
> — [github.com/TheSoloHacker47/scrubber-rb/blob/8f0cc7c0ef780e93d017dfe…](https://github.com/TheSoloHacker47/scrubber-rb/blob/8f0cc7c0ef780e93d017dfef67295cb9e1b588cf/README.md)

> 100MB synthetic log corpus, single thread, ruby 3.3.0 on arm64-darwin24, logstop 0.4.1, best of
>
> — [github.com/TheSoloHacker47/scrubber-rb/blob/8f0cc7c0ef780e93d017dfe…](https://github.com/TheSoloHacker47/scrubber-rb/blob/8f0cc7c0ef780e93d017dfef67295cb9e1b588cf/README.md)

> | scrubber_rb (Rust core) | **50.4 MB/s** | 1.0x |
>
> — [github.com/TheSoloHacker47/scrubber-rb/blob/8f0cc7c0ef780e93d017dfe…](https://github.com/TheSoloHacker47/scrubber-rb/blob/8f0cc7c0ef780e93d017dfef67295cb9e1b588cf/README.md)

> | pure-Ruby reference (identical detectors) | 1.3 MB/s | 38.2x slower |
>
> — [github.com/TheSoloHacker47/scrubber-rb/blob/8f0cc7c0ef780e93d017dfe…](https://github.com/TheSoloHacker47/scrubber-rb/blob/8f0cc7c0ef780e93d017dfef67295cb9e1b588cf/README.md)

> 100MB synthetic log corpus (seed 42), all 14 default detectors, single thread, ruby 3.3.0 on arm64-darwin24.
>
> — [github.com/TheSoloHacker47/scrubber-rb/blob/8f0cc7c0ef780e93d017dfe…](https://github.com/TheSoloHacker47/scrubber-rb/blob/8f0cc7c0ef780e93d017dfef67295cb9e1b588cf/README.md)

> | scrubber_rb | **1.24 µs** | 1.0x |
>
> — [github.com/TheSoloHacker47/scrubber-rb/blob/8f0cc7c0ef780e93d017dfe…](https://github.com/TheSoloHacker47/scrubber-rb/blob/8f0cc7c0ef780e93d017dfef67295cb9e1b588cf/README.md)

> | pure-Ruby reference | 102.98 µs | 83x slower |
>
> — [github.com/TheSoloHacker47/scrubber-rb/blob/8f0cc7c0ef780e93d017dfe…](https://github.com/TheSoloHacker47/scrubber-rb/blob/8f0cc7c0ef780e93d017dfef67295cb9e1b588cf/README.md)

> comparison below restricts `scrubber_rb` to logstop's exact detector set first
>
> — [github.com/TheSoloHacker47/scrubber-rb/blob/8f0cc7c0ef780e93d017dfe…](https://github.com/TheSoloHacker47/scrubber-rb/blob/8f0cc7c0ef780e93d017dfef67295cb9e1b588cf/README.md)

</details>
