# Numa (recursive DNS resolver)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [DNS, time and routing daemons](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> A single-binary DNS resolver with ad blocking, local names, DoH/DoT and recursive DNSSEC; on its author's cold benchmark it beats Unbound's p99 (538 vs 748 ms) but loses the median by about 4%.

| | |
|---|---|
| **Beats** | Unbound, run locally from Homebrew in recursive mode (cache-min-ttl 60, prefetch on), queried over plain UDP |
| **Claimed result** | Cold recursive resolution, 505 samples per server: p99 538ms (Numa) vs 748ms (Unbound), down from 2,367ms before the fixes; standard deviation 114ms vs 457ms; median 77.6ms vs 74.7ms (Unbound wins median by ~4%). Cached queries take 0.1 ms on Numa, Unbound and AdGuard Home alike |
| **Workload** | recursive_compare --vs-unbound-cold: unique subdomains so nothing is cached, 1 query per domain, 5 iterations, 505 samples per server, both servers recursing from the root hints on the same machine. Numa runs with request hedging (a second query to the next nameserver after a short delay), NS delegation caching, serve-stale and a 400 ms UDP timeout. |
| **Metric** | latency (p99 and median per query) |
| **OS** | macOS implied (Unbound from /opt/homebrew); not stated |
| **Toolchain** | cargo build --release; rustc version not stated |
| **Measured** | 2026-04-12 |
| **Last commit** | 2026-12-06 |
| **Platforms** | macOS and Linux (launchd and systemd services), Docker image; Windows not listed |
| **Install** | brew install razvandimescu/tap/numa, the install.sh script, cargo install numa, or the Docker image |
| **Links** | [repository](https://github.com/razvandimescu/numa) · [documentation](https://numa.rs) · [benchmark](https://github.com/razvandimescu/numa/blob/c7adf8da6ebad44c1f0a789210a77456d8788ad7/blog/fixing-doh-tail-latency.md) |

## Verdict

On the author's cold recursive benchmark Numa's p99 was 538 ms against Unbound's 748 ms, and its standard deviation 114 ms against 457 ms, because it hedges: it queries the top two nameservers at once and takes the first answer. But Unbound had the lower median (74.7 ms vs 77.6 ms), cached answers are tied at about 0.1 ms, the comparison is one laptop on a home network against live nameservers, and the tail win is bought with extra upstream queries; this is a tail-latency result, not a faster resolver overall.

**Why tier C:** First-party; the comparison harness (benches/recursive_compare.rs) and the script that starts both servers with the Unbound configuration are in the repository, but the machine, OS version and rustc version are not stated, and the results run against live internet nameservers.

## Use it when

- A laptop or small-network resolver where occasional multi-second lookups hurt more than a few percent on the median
- You want ad blocking, local .numa names, overrides and DoH/DoT in one binary

## Skip it when

- You run a shared resolver for many clients: hedged queries add load on authoritative servers, and Unbound's median was lower
- You need a long-proven, audited resolver: Numa is young, and its README says most later code was drafted with AI and reviewed by hand

## How it is fast

Hedging: on a cold lookup it sends the query to the two best nameservers at once and records round-trip times for both, and on forwarding paths it fires a second request if the first hasn't answered within a short delay, so a random slow server costs a race rather than a timeout. It also caches NS delegations, serves stale answers while refreshing (RFC 8767), and cuts the UDP timeout to 400 ms with TCP only on truncation.

## What it costs

- Hedging sends more queries upstream; the blog notes it hurts on consistently slow networks where there are no random spikes to rescue
- A young codebase with its own hand-written DNS parser (fuzzed in CI) rather than a widely deployed one

## Problems with the evidence

- One set of runs on one machine against live nameservers; the bench script itself warns that the first --cold run of a session has read 2x slow on the Numa side alone
- Unbound ran with a short configuration from the script (prefetch on, default timeouts); Unbound's own tuning knobs were not explored
- The 538 ms figure is Numa after a round of fixes to this benchmark; before them its p99 was 2,367 ms
- Cache-hit latency is a tie, so day-to-day lookups behave the same

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-08</summary>

> Cached queries take 0.1 ms, the same as Unbound and AdGuard Home. Request hedging reduces tail latency. In the April 2026 cold recursive benchmark, p99 was 538 ms for Numa and 748 ms for Unbound.
>
> — [github.com/razvandimescu/numa/blob/c7adf8da6ebad44c1f0a789210a77456…](https://github.com/razvandimescu/numa/blob/c7adf8da6ebad44c1f0a789210a77456d8788ad7/README.md)

> The DNS wire-protocol parser is hand-written. Most later code was drafted with AI and reviewed by hand.
>
> — [github.com/razvandimescu/numa/blob/c7adf8da6ebad44c1f0a789210a77456…](https://github.com/razvandimescu/numa/blob/c7adf8da6ebad44c1f0a789210a77456d8788ad7/README.md)

> date: 2026-04-12
>
> — [github.com/razvandimescu/numa/blob/c7adf8da6ebad44c1f0a789210a77456…](https://github.com/razvandimescu/numa/blob/c7adf8da6ebad44c1f0a789210a77456d8788ad7/blog/fixing-doh-tail-latency.md)

> Genuine cold benchmarks — unique subdomains, 1 query per domain, 5 iterations, 505 samples per server:
>
> — [github.com/razvandimescu/numa/blob/c7adf8da6ebad44c1f0a789210a77456…](https://github.com/razvandimescu/numa/blob/c7adf8da6ebad44c1f0a789210a77456d8788ad7/blog/fixing-doh-tail-latency.md)

> | p99 | 2,367ms | **538ms** | 748ms | | σ | 254ms | **114ms** | 457ms | | median | — | 77.6ms | 74.7ms |
>
> — [github.com/razvandimescu/numa/blob/c7adf8da6ebad44c1f0a789210a77456…](https://github.com/razvandimescu/numa/blob/c7adf8da6ebad44c1f0a789210a77456d8788ad7/blog/fixing-doh-tail-latency.md)

> Unbound wins median by ~4%.
>
> — [github.com/razvandimescu/numa/blob/c7adf8da6ebad44c1f0a789210a77456…](https://github.com/razvandimescu/numa/blob/c7adf8da6ebad44c1f0a789210a77456d8788ad7/blog/fixing-doh-tail-latency.md)

> **4. Sequential NS queries on cold starts.** Fix: fire to the top 2 nameservers simultaneously.
>
> — [github.com/razvandimescu/numa/blob/c7adf8da6ebad44c1f0a789210a77456…](https://github.com/razvandimescu/numa/blob/c7adf8da6ebad44c1f0a789210a77456d8788ad7/blog/fixing-doh-tail-latency.md)

> **Caveat: hedging hurts on degraded networks.**
>
> — [github.com/razvandimescu/numa/blob/c7adf8da6ebad44c1f0a789210a77456…](https://github.com/razvandimescu/numa/blob/c7adf8da6ebad44c1f0a789210a77456d8788ad7/blog/fixing-doh-tail-latency.md)

> UNBOUND_BIN="${UNBOUND_BIN:-/opt/homebrew/sbin/unbound}"
>
> — [github.com/razvandimescu/numa/blob/c7adf8da6ebad44c1f0a789210a77456…](https://github.com/razvandimescu/numa/blob/c7adf8da6ebad44c1f0a789210a77456d8788ad7/scripts/bench-vs-unbound.sh)

> # One --cold run is not a result. The first of a session has been seen to read # 2x slow on the Numa side alone
>
> — [github.com/razvandimescu/numa/blob/c7adf8da6ebad44c1f0a789210a77456…](https://github.com/razvandimescu/numa/blob/c7adf8da6ebad44c1f0a789210a77456d8788ad7/scripts/bench-vs-unbound.sh)

>     cache-min-ttl: 60     cache-max-ttl: 3600     prefetch: yes
>
> — [github.com/razvandimescu/numa/blob/c7adf8da6ebad44c1f0a789210a77456…](https://github.com/razvandimescu/numa/blob/c7adf8da6ebad44c1f0a789210a77456d8788ad7/scripts/bench-vs-unbound.sh)

</details>
