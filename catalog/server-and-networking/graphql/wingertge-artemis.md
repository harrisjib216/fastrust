# artemis-normalized-cache (normalized GraphQL cache for the artemis client)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [GraphQL servers, parsers and federation routers](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust` · `MIT OR Apache-2.0` · 🔴 abandoned

> Rust GraphQL normalized cache whose '5x faster than urql' was walked back by its author to 1.5x reads and 0.35-0.7x writes.

| | |
|---|---|
| **Beats** | @urql/exchange-graphcache, urql's JavaScript normalized cache |
| **Claimed result** | Reads about 5 times as fast as @urql/exchange-graphcache, later revised to 1.5 times; writes claimed 3.5 times as fast, then corrected to 0.35 times (later 0.7x) |
| **Workload** | Normalized cache reads and writes of GraphQL query results (no details published). |
| **Metric** | throughput (unspecified) |
| **Measured** | 2020 |
| **Last commit** | 2021-11-24 |
| **Platforms** | Native and WebAssembly |
| **Install** | cargo add artemis artemis-normalized-cache |
| **Links** | [repository](https://github.com/wingertge/artemis) · [documentation](https://docs.rs/artemis-normalized-cache) · [benchmark](https://github.com/wingertge/artemis/blob/2223c9f8b2a9428c28771323d4af33b2139a135c/README.md) |

## Verdict

The changelog's claims shrank release by release: almost 3x then about 5x as fast as urql's Graphcache on reads, then 3.5x on writes with reads revised down to 1.5x after 'improved measurements', and finally the author reports an off-by-10 error: writes were 0.35 times as fast as urql, raised only to 0.7x by a later optimisation. The author also says an apples-to-apples comparison between Rust and JavaScript is impossible. No benchmark numbers, hardware or method are published, the README warns the project probably will not compile, and there have been no commits since 2021.

**Why tier D:** Changelog statements only; no benchmark data, hardware or method are published, and the author retracted the earlier figures.

## Skip it when

- Choosing a GraphQL client cache for speed: the author's own corrected numbers show slower writes than urql, and the project is unmaintained

## How it is fast

Stores query results as normalized entities keyed by type and id with links between them, so reads assemble results from the map rather than re-fetching; the speed claims compare this Rust/WASM code with urql's JavaScript.

## Problems with the evidence

- Author retracted earlier figures after an off-by-10 error
- README warns the project probably does not compile

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> * Further improved read performance, now approximately 5 times as fast as `@urql/exchange-graphcache`.
>
> — [github.com/wingertge/artemis/blob/2223c9f8b2a9428c28771323d4af33b21…](https://github.com/wingertge/artemis/blob/2223c9f8b2a9428c28771323d4af33b2139a135c/README.md)

> * Improve write performance by approximately a factor of 9, now 3.5 times as fast as `urql`. After improved  measurements it seems read performance is actually just 1.5 times as fast as `urql` in read performance, but an apples  to apples comparison between Rust and  JavaScript is impossible so these numbers aren't perfect.
>
> — [github.com/wingertge/artemis/blob/2223c9f8b2a9428c28771323d4af33b21…](https://github.com/wingertge/artemis/blob/2223c9f8b2a9428c28771323d4af33b2139a135c/README.md)

> * There was an off-by-10 error on the last benchmark, we were actually 0.35 times as fast as `urql` on writes.  Now we're at least up to 0.7x after another major optimization.
>
> — [github.com/wingertge/artemis/blob/2223c9f8b2a9428c28771323d4af33b21…](https://github.com/wingertge/artemis/blob/2223c9f8b2a9428c28771323d4af33b2139a135c/README.md)

> **THIS IS SUPER DUPER WORK IN PROGRESS! IT WILL PROBABLY NOT COMPILE WHEN YOU READ THIS!**
>
> — [github.com/wingertge/artemis/blob/2223c9f8b2a9428c28771323d4af33b21…](https://github.com/wingertge/artemis/blob/2223c9f8b2a9428c28771323d4af33b2139a135c/README.md)

</details>
