# utoopack (@utoo/pack)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust (Turbopack), with a Node.js API and CLI` · `MIT` · 🟢 active

> Ant Group's Turbopack-based bundler with a Webpack compatibility layer; 3-10x faster than Webpack by internal accounts, no reproducible numbers.

| | |
|---|---|
| **Beats** | Webpack, in Ant Group's internal projects; Mako, Ant's earlier Rust bundler, for cold builds |
| **Claimed result** | Ant Group internal projects, no setup published: 3x to 10x faster cold starts than Webpack; HMR hundreds of times faster than Webpack; 5x to 10x faster local builds than Webpack in an H5 framework; more than 10x for father's UMD builds. Cold builds are slightly slower than Mako |
| **Workload** | Dev-server cold start, HMR and builds of internal Ant Group frontend projects (umi, father, dumi, Ant Design Pro v6) |
| **Metric** | wall time (relative, as ranges) |
| **Last commit** | 2026-12-09 |
| **Platforms** | Node.js through native (napi) bindings; a WebAssembly build (@utoo/web) for the browser |
| **Install** | ut install @utoo/pack --save-dev (or npm), plus @utoo/pack-cli for the up command |
| **Links** | [repository](https://github.com/utooland/utoo) · [documentation](https://utoo.land/en/docs/blog/utoopack-intro) · [benchmark](https://utoo.land/en/docs/blog/utoopack-intro) |

## Verdict

The speedups are ranges from Ant Group's internal projects with no project sizes, versions, hardware or method: 3x to 10x faster cold starts than Webpack, HMR 'hundreds of times faster', 5x to 10x faster local builds in one framework. The same post says cold builds are currently slightly slower than Mako, so the gain over Webpack is Turbopack's, which utoopack builds on, not a new speedup over existing Rust bundlers.

**Why tier D:** First-party ranges from internal production projects; nothing published that could be reproduced.

## Use it when

- Migrating a large Webpack project to a Rust bundler with a compatibility mode
- Projects in Ant's umi, father or dumi ecosystems, which integrate it

## Skip it when

- You need published, reproducible build benchmarks before switching
- Next.js projects, which already get Turbopack directly
- Cold build speed matters more than warm starts: it is slightly slower than Mako there

## How it is fast

Built on Turbopack's turbo-tasks engine: function-level caching with automatic invalidation, so HMR and rebuilds recompute only what changed, plus a persistent file cache for warm starts. SWC handles transforms and minification.

## What it costs

- Tracks Turbopack, which is developed for Next.js first
- Webpack compatibility is partial: covered capabilities are listed, not all plugins

## Problems with the evidence

- No project sizes, versions or hardware for any figure
- Speed comes largely from Turbopack; compare with Turbopack itself, Rspack or Rolldown before choosing

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> utoopack is built on top of Turbopack, the Rust bundler behind Next.js.
>
> — [utoo.land/en/docs/blog/utoopack-intro](https://utoo.land/en/docs/blog/utoopack-intro)

> Thanks to Turbopack’s incremental build engine, utoopack has shown strong performance in Ant Group’s internal production scenarios:
>
> — [utoo.land/en/docs/blog/utoopack-intro](https://utoo.land/en/docs/blog/utoopack-intro)

> 3x to 10x faster cold starts than Webpack, with larger projects seeing more obvious gains
>
> — [utoo.land/en/docs/blog/utoopack-intro](https://utoo.land/en/docs/blog/utoopack-intro)

> HMR that is hundreds of times faster than Webpack
>
> — [utoo.land/en/docs/blog/utoopack-intro](https://utoo.land/en/docs/blog/utoopack-intro)

> Compared with Webpack, it can deliver 5x to 10x faster local builds.
>
> — [utoo.land/en/docs/blog/utoopack-intro](https://utoo.land/en/docs/blog/utoopack-intro)

> delivering more than 10x speedups over Webpack in internal business scenarios.
>
> — [utoo.land/en/docs/blog/utoopack-intro](https://utoo.land/en/docs/blog/utoopack-intro)

> In cold build performance, utoopack is currently slightly slower than Mako.
>
> — [utoo.land/en/docs/blog/utoopack-intro](https://utoo.land/en/docs/blog/utoopack-intro)

</details>
