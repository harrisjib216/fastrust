# matchit (radix-tree URL router)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Web frameworks](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `MIT AND BSD-3-Clause` · 🟢 active

> Zero-copy radix-tree URL router (the one inside axum) that matched 130 routes in 2.4 µs, about 186x faster than actix-router and 20x faster than route-recognizer in its own benchmark.

| | |
|---|---|
| **Beats** | actix-router 0.5 (actix-web's router), route-recognizer 0.3 (tide's router) and a regex RegexSet, alongside the radix-tree routers gonzales, path-tree 0.8, wayfind 0.8 and routefinder 0.5 |
| **Claimed result** | Time to look up all 130 registered routes once (criterion median): matchit 2.4456 µs, gonzales 4.2632 µs, path-tree 4.8696 µs, wayfind 4.9539 µs, route-recognizer 49.214 µs, routefinder 70.636 µs, regex 421.82 µs, actix 454.01 µs. That is about 186x faster than actix-router, 20x faster than route-recognizer, 172x faster than a RegexSet and 1.7x to 2.0x faster than the other radix-tree routers (derived from page data), or roughly 19 ns per lookup for matchit (derived from page data). |
| **Workload** | 130 GitHub API routes with parameters registered in each router; each iteration matches every route's literal path once and unwraps the result (the regex row uses RegexSet::matches, which does not extract parameters) |
| **Metric** | time per 130 lookups |
| **Toolchain** | cargo bench with criterion 0.5; release profile lto = true, opt-level = 3, codegen-units = 1 (rustc version not stated) |
| **Measured** | 2025-01 |
| **Last commit** | 2026-04-08 |
| **Platforms** | Any Rust target; MSRV 1.66 |
| **Install** | cargo add matchit |
| **Links** | [repository](https://github.com/ibraheemdev/matchit) · [documentation](https://docs.rs/matchit) · [benchmark](https://github.com/ibraheemdev/matchit/blob/4b5a2c356022f544187d6e67325d8e98dd7f11ca/README.md) |

## Verdict

Matching all 130 GitHub-API-style paths took 2.45 µs with matchit against 454 µs for actix-router, 49.2 µs for route-recognizer and 422 µs for a RegexSet, and it was still 1.7x to 2.0x faster than the other radix-tree routers. matchit is already the router inside axum, so for axum users this is the default rather than an alternative.

**Why tier B:** First-party Criterion benchmark with public code and release profile but no hardware; independently, the competing wayfind project's CodSpeed runs of the same 130-route benchmark rank matchit well ahead of path-tree, route-recognizer and actix-router, though behind wayfind itself.

## Use it when

- You are writing a router or framework and want path matching with parameters and catch-alls that costs nanoseconds
- You are on actix-router, route-recognizer or a regex list and routing shows up in profiles

## Skip it when

- You use axum, which already routes with matchit
- Routing is a negligible share of request time, which it is for most handlers that do any I/O
- You need overlapping or regex-constrained routes, which matchit rejects as conflicts

## How it is fast

Routes are stored in a compressed prefix tree in the style of Go's httprouter: lookups walk the path byte by byte down shared prefixes, try static children before parameters, and return parameter values as slices of the input path, so matching allocates nothing and never tries routes one by one as regex-based routers do.

## What it costs

- Strict conflict rules: some route sets that other routers accept are refused at insert time
- Only path matching; methods, middleware and extraction are left to the framework

## Problems with the evidence

- First-party numbers with no hardware or rustc version, from January 2025; the competitor versions are pinned in Cargo.toml (actix-router 0.5, path-tree 0.8, wayfind 0.8)
- The regex row only tests which patterns match (RegexSet::matches) and extracts no parameters
- One synthetic route table (GitHub's API) with every path hit; misses and very large route tables were not measured
- Independently, the competing router wayfind publishes a CodSpeed run of a matchit-inspired benchmark (130 templates, 130 paths, December 2026): matchit took 121.3 µs on x86_64 against 188.0 µs for path-tree, 1.0 ms for route-recognizer and 35.1 ms for actix-router (1.5x, 8x and 289x, derived from page data), confirming its lead over the older routers by smaller margins than its own README for route-recognizer, but wayfind itself was faster at 89.8 µs; CodSpeed's simulated timings are not comparable in absolute terms with matchit's Criterion medians.

## Evidence

<details>
<summary>19 quotes from the sources, checked 2026-12-10</summary>

> Below are the benchmark results matching against 130 registered routes.
>
> — [github.com/ibraheemdev/matchit/blob/4b5a2c356022f544187d6e67325d8e9…](https://github.com/ibraheemdev/matchit/blob/4b5a2c356022f544187d6e67325d8e98dd7f11ca/README.md)

> Compare Routers/matchit  time:   [2.4451 µs 2.4456 µs 2.4462 µs]
>
> — [github.com/ibraheemdev/matchit/blob/4b5a2c356022f544187d6e67325d8e9…](https://github.com/ibraheemdev/matchit/blob/4b5a2c356022f544187d6e67325d8e98dd7f11ca/README.md)

> Compare Routers/gonzales time:   [4.2618 µs 4.2632 µs 4.2646 µs]
>
> — [github.com/ibraheemdev/matchit/blob/4b5a2c356022f544187d6e67325d8e9…](https://github.com/ibraheemdev/matchit/blob/4b5a2c356022f544187d6e67325d8e98dd7f11ca/README.md)

> Compare Routers/path-tree time:   [4.8666 µs 4.8696 µs 4.8728 µs]
>
> — [github.com/ibraheemdev/matchit/blob/4b5a2c356022f544187d6e67325d8e9…](https://github.com/ibraheemdev/matchit/blob/4b5a2c356022f544187d6e67325d8e98dd7f11ca/README.md)

> Compare Routers/wayfind time:   [4.9440 µs 4.9539 µs 4.9668 µs]
>
> — [github.com/ibraheemdev/matchit/blob/4b5a2c356022f544187d6e67325d8e9…](https://github.com/ibraheemdev/matchit/blob/4b5a2c356022f544187d6e67325d8e98dd7f11ca/README.md)

> Compare Routers/route-recognizer time:   [49.203 µs 49.214 µs 49.226 µs]
>
> — [github.com/ibraheemdev/matchit/blob/4b5a2c356022f544187d6e67325d8e9…](https://github.com/ibraheemdev/matchit/blob/4b5a2c356022f544187d6e67325d8e98dd7f11ca/README.md)

> Compare Routers/routefinder time:   [70.598 µs 70.636 µs 70.670 µs]
>
> — [github.com/ibraheemdev/matchit/blob/4b5a2c356022f544187d6e67325d8e9…](https://github.com/ibraheemdev/matchit/blob/4b5a2c356022f544187d6e67325d8e98dd7f11ca/README.md)

> Compare Routers/actix time:   [453.91 µs 454.01 µs 454.11 µs]
>
> — [github.com/ibraheemdev/matchit/blob/4b5a2c356022f544187d6e67325d8e9…](https://github.com/ibraheemdev/matchit/blob/4b5a2c356022f544187d6e67325d8e98dd7f11ca/README.md)

> Compare Routers/regex time:   [421.76 µs 421.82 µs 421.89 µs]
>
> — [github.com/ibraheemdev/matchit/blob/4b5a2c356022f544187d6e67325d8e9…](https://github.com/ibraheemdev/matchit/blob/4b5a2c356022f544187d6e67325d8e98dd7f11ca/README.md)

> actix-router = "0.5" regex = "1" route-recognizer = "0.3" gonzales = "0.0.3-beta" path-tree = "0.8" routefinder = "0.5" wayfind = "0.8"
>
> — [github.com/ibraheemdev/matchit/blob/4b5a2c356022f544187d6e67325d8e9…](https://github.com/ibraheemdev/matchit/blob/4b5a2c356022f544187d6e67325d8e98dd7f11ca/Cargo.toml)

> lto = true opt-level = 3 codegen-units = 1
>
> — [github.com/ibraheemdev/matchit/blob/4b5a2c356022f544187d6e67325d8e9…](https://github.com/ibraheemdev/matchit/blob/4b5a2c356022f544187d6e67325d8e98dd7f11ca/Cargo.toml)

> let result = black_box(regex_set.matches(path));
>
> — [github.com/ibraheemdev/matchit/blob/4b5a2c356022f544187d6e67325d8e9…](https://github.com/ibraheemdev/matchit/blob/4b5a2c356022f544187d6e67325d8e98dd7f11ca/benches/bench.rs)

> In a router of 130 templates, benchmark matching 130 paths.
>
> — [github.com/SwornSystems/wayfind/blob/cfa603e35dd8ca7fb809e85c2e67a0…](https://github.com/SwornSystems/wayfind/blob/cfa603e35dd8ca7fb809e85c2e67a05a1a12a9ee/README.md)

> | wayfind          |  89.8 µs |  127.3 µs |      0 |      0 B |
>
> — [github.com/SwornSystems/wayfind/blob/cfa603e35dd8ca7fb809e85c2e67a0…](https://github.com/SwornSystems/wayfind/blob/cfa603e35dd8ca7fb809e85c2e67a05a1a12a9ee/README.md)

> | matchit          | 121.3 µs |  162.7 µs |      1 |    128 B |
>
> — [github.com/SwornSystems/wayfind/blob/cfa603e35dd8ca7fb809e85c2e67a0…](https://github.com/SwornSystems/wayfind/blob/cfa603e35dd8ca7fb809e85c2e67a05a1a12a9ee/README.md)

> | path-tree        | 188.0 µs |  250.2 µs |      0 |      0 B |
>
> — [github.com/SwornSystems/wayfind/blob/cfa603e35dd8ca7fb809e85c2e67a0…](https://github.com/SwornSystems/wayfind/blob/cfa603e35dd8ca7fb809e85c2e67a05a1a12a9ee/README.md)

> | route-recognizer |   1.0 ms |    1.2 ms |   3596 | 195.6 KB |
>
> — [github.com/SwornSystems/wayfind/blob/cfa603e35dd8ca7fb809e85c2e67a0…](https://github.com/SwornSystems/wayfind/blob/cfa603e35dd8ca7fb809e85c2e67a05a1a12a9ee/README.md)

> | actix-router     |  35.1 ms |   44.0 ms |   6934 | 447.4 KB |
>
> — [github.com/SwornSystems/wayfind/blob/cfa603e35dd8ca7fb809e85c2e67a0…](https://github.com/SwornSystems/wayfind/blob/cfa603e35dd8ca7fb809e85c2e67a05a1a12a9ee/README.md)

> See the live results at: https://app.codspeed.io/SwornSystems/wayfind/benchmarks
>
> — [github.com/SwornSystems/wayfind/blob/cfa603e35dd8ca7fb809e85c2e67a0…](https://github.com/SwornSystems/wayfind/blob/cfa603e35dd8ca7fb809e85c2e67a05a1a12a9ee/README.md)

</details>
