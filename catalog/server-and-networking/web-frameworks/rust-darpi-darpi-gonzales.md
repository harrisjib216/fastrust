# gonzales (DFA HTTP router from darpi)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Web frameworks](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟡 stale

> DFA-based HTTP router that edged out matchit in 2021 and is now about 1.7x slower than current matchit.

| | |
|---|---|
| **Beats** | matchit (the radix-tree router inside axum), plus actix-router, route-recognizer and a regex RegexSet |
| **Claimed result** | gonzales README: gonzales 363 ns/iter vs matchit 403 ns/iter; case-insensitive 423 vs 3921 ns/iter; regex set 39604, actix 55248, route-recognizer 13219 ns/iter. matchit README (130 lookups): matchit 2.4456 µs vs gonzales 4.2632 µs (matchit about 1.74x faster, derived from page data). |
| **Workload** | Matching request paths against 130 GitHub-API-style routes: 4 lookups per iteration in gonzales's benchmark, all 130 in matchit's |
| **Metric** | time per iteration (libtest bench / criterion) |
| **Measured** | 2021-05 |
| **Last commit** | 2023-12-25 |
| **Platforms** | Any Rust target |
| **Install** | cargo add gonzales |
| **Links** | [repository](https://github.com/rust-darpi/darpi) · [documentation](https://docs.rs/gonzales) · [benchmark](https://static.crates.io/readmes/gonzales/gonzales-0.0.3-beta.html) |

## Verdict

In May 2021 gonzales called itself 'the fastest http router in the business' on a benchmark of 4 lookups against 130 routes, 363 ns vs matchit's 403 ns. matchit has since caught up and passed it: matchit's own 2025 benchmark of all 130 routes takes 2.4456 µs for matchit against 4.2632 µs for gonzales 0.0.3-beta, so matchit is now about 1.7x faster. gonzales's code has not changed since 2021.

**Why tier C:** gonzales's figures are first-party with benchmark code but no hardware or toolchain; the newer comparison is matchit's own (a competitor), run with LTO and codegen-units 1.

## Skip it when

- New code: matchit is faster today, maintained, and used by axum
- You need routes beyond a trailing * wildcard

## How it is fast

Compiles all routes into one byte-level DFA so a path is matched in a single pass (about 1 ns per input byte), with case-insensitive matching built into the automaton.

## What it costs

- Beta-quality crate (0.0.3-beta) tied to the dormant darpi framework

## Problems with the evidence

- gonzales's own benchmark did 4 lookups per iteration although the README says 130 routes per iteration (130 are registered)
- matchit was benchmarked from its unpinned git master branch in 2021
- The case-insensitive matchit figure is not reproducible from the published benchmark code

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> gonzales is the fastest http router in the business and has no unsafe code.
>
> — [static.crates.io/readmes/gonzales/gonzales-0.0.3-beta.html](https://static.crates.io/readmes/gonzales/gonzales-0.0.3-beta.html)

> The benchmarks include 130 routes per iteration.
>
> — [static.crates.io/readmes/gonzales/gonzales-0.0.3-beta.html](https://static.crates.io/readmes/gonzales/gonzales-0.0.3-beta.html)

> test gonzales ... bench: 363 ns/iter (+/- 15) test matchit ... bench: 403 ns/iter (+/- 12) test bench_regex_set ... bench: 39604 ns/iter (+/- 2274) test bench_actix ... bench: 55248 ns/iter (+/- 2905) test bench_route_recognizer ... bench: 13219 ns/iter (+/- 564)
>
> — [static.crates.io/readmes/gonzales/gonzales-0.0.3-beta.html](https://static.crates.io/readmes/gonzales/gonzales-0.0.3-beta.html)

> test gonzales ... bench: 423 ns/iter (+/- 11) test matchit ... bench: 3921 ns/iter (+/- 104)
>
> — [static.crates.io/readmes/gonzales/gonzales-0.0.3-beta.html](https://static.crates.io/readmes/gonzales/gonzales-0.0.3-beta.html)

> "/user/repos", "/repos/rust-lang/rust/stargazers", "/orgs/rust-lang/public_members/nikomatsakis", "/repos/rust-lang/rust/releases/1.51.0", ];
>
> — [github.com/rust-darpi/darpi/blob/79145c9a1f6219ff3f7221593bfaffbf02…](https://github.com/rust-darpi/darpi/blob/79145c9a1f6219ff3f7221593bfaffbf0203e4f9/gonzales/benches/routing.rs)

> Below are the benchmark results matching against 130 registered routes.
>
> — [github.com/ibraheemdev/matchit/blob/4b5a2c356022f544187d6e67325d8e9…](https://github.com/ibraheemdev/matchit/blob/4b5a2c356022f544187d6e67325d8e98dd7f11ca/README.md)

> Compare Routers/matchit  time:   [2.4451 µs 2.4456 µs 2.4462 µs]
>
> — [github.com/ibraheemdev/matchit/blob/4b5a2c356022f544187d6e67325d8e9…](https://github.com/ibraheemdev/matchit/blob/4b5a2c356022f544187d6e67325d8e98dd7f11ca/README.md)

> Compare Routers/gonzales time:   [4.2618 µs 4.2632 µs 4.2646 µs]
>
> — [github.com/ibraheemdev/matchit/blob/4b5a2c356022f544187d6e67325d8e9…](https://github.com/ibraheemdev/matchit/blob/4b5a2c356022f544187d6e67325d8e98dd7f11ca/README.md)

</details>
