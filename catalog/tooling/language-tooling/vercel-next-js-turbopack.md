# Turbopack (Next.js's Rust bundler)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Incremental Rust bundler built into Next.js; launched as '700x faster than webpack', now claimed by Vercel at 2x-5x for builds and up to 10x for Fast Refresh, on private apps only.

| | |
|---|---|
| **Beats** | webpack as configured by Next.js (next dev / next build --webpack), the bundler Turbopack replaced as the Next.js default in Next.js 16 |
| **Claimed result** | Launch (October 2022): updates 700x faster than Webpack on large applications, and on an application with 5,000 modules Turbopack takes 4 seconds to boot up, while Vite (with SWC) takes 16.6 seconds. Turbopack Dev on vercel.com (21 Oct 2024): Up to 76.7% faster local server startup, Up to 96.3% faster code updates with Fast Refresh, Up to 45.8% faster initial route compile without caching. Turbopack production builds (beta, 18 Aug 2025): customer site 2x faster on a 4 core machine and 2.2x faster on a 14 core machine; 10K modules 4x, 40K modules 2.5x and 70K modules 5x faster on a 30 core machine; marginal or neutral on smaller machines or projects. Next.js 16 (October 2025): 2–5× faster production builds and Up to 10× faster Fast Refresh |
| **Workload** | Next.js dev server startup, route compilation and Fast Refresh, and next build, on Vercel's own applications (vercel.com, v0.app, nextjs.org) and unnamed customer sites of 10K to 70K modules |
| **Metric** | wall time (startup, Fast Refresh update, initial route compile, production build), reported as percentages or multiples |
| **Hardware** | 4-, 14- and 30-core machines (otherwise unspecified) |
| **Toolchain** | Next.js 15 (October 2024), 15.5 (August 2025) and 16 (October 2025) |
| **Measured** | 2025-08-18 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Bundled with Next.js for Linux, macOS and Windows (x64 and arm64); platforms on WebAssembly bindings (such as FreeBSD and OpenBSD) must use --webpack |
| **Install** | Default bundler in Next.js 16 (next dev / next build); next dev --turbopack on Next.js 15 |
| **Links** | [repository](https://github.com/vercel/next.js) · [documentation](https://nextjs.org/docs/app/api-reference/turbopack) · [benchmark](https://nextjs.org/blog/next-15-5) |

## Verdict

Vercel launched Turbopack in October 2022 saying it shows updates 700x faster than webpack on large applications. Vercel's later figures are far smaller: in October 2024 up to 76.7% faster dev startup and 96.3% faster Fast Refresh on vercel.com, in August 2025 production builds 2x to 5x faster on internal sites (with marginal or neutral gains on small projects), and with Next.js 16 '2–5× faster production builds' and 'up to 10× faster Fast Refresh'. Those are first-party numbers on private apps; the one independent production-build run found, Catch Metrics on Cal.com with Next.js 15.5.2, measured cold builds only about 19% faster (187.22 s to 152.00 s), and no independent dev-server or Fast Refresh measurement was found.

**Why tier B:** Vercel's own figures are first-party on private apps with no harness; an independent cold-build comparison on the public Cal.com repository by Catch Metrics (hyperfine, five runs, M2 MacBook Air, Next.js 15.5.2, command lines published) measures the same production-build claim on one app and one machine.

## Use it when

- Large Next.js apps where webpack dev startup and Fast Refresh take seconds
- You are on Next.js 16, where it is already the default, and have no custom webpack configuration

## Skip it when

- You depend on custom webpack loaders or plugins, or Sass custom functions, that Turbopack cannot run
- Small projects on small machines, where Vercel itself measured marginal or neutral build gains because of webpack's persistent cache

## How it is fast

Turbopack is built on an incremental computation engine (turbo-tasks) that memoises the result of every function and recomputes only what a change invalidates, so Fast Refresh cost tracks the size of the change rather than the app. It builds client and server graphs in one process instead of Next.js's two webpack compilers, parallelises across cores (webpack parallelises only the SWC transform step in Next.js), and compiles routes lazily in development.

## What it costs

- Tied to Next.js; webpack configuration and many webpack plugins do not carry over
- In some edge cases Vercel measured webpack producing more optimised bundles

## Problems with the evidence

- All of Vercel's numbers are on private apps, with no harness or absolute times published for the current claims
- The 700x figure was an update-time comparison on large applications at launch, with no app, machine or absolute time given on the launch post; Vercel's later claims are two orders of magnitude smaller
- Percentages such as '96.3% faster' are ambiguous between a time reduction and a speed increase
- Turbopack is not usable as a standalone bundler outside Next.js, so it cannot be compared on the shared bundler benchmarks that cover Rspack, Vite and Parcel
- An independent run by Catch Metrics, a web-performance consultancy (published September 29, 2025), built the open-source Cal.com app with Next.js 15.5.2 on an M2 MacBook Air, five cold hyperfine runs each with TypeScript and ESLint checks disabled: median 187.22 s with webpack against 152.00 s with Turbopack, about 19% less time (1.23x, derived from page data), well below Vercel's 2x to 5x production-build figures; its bundle-size findings were later questioned by Vercel, but the build times were not.

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-10</summary>

> On large applications, it shows updates 700x faster than Webpack .
>
> — [vercel.com/blog/turbopack](https://vercel.com/blog/turbopack)

> On an application with 5,000 modules, Turbopack takes 4 seconds to boot up, while Vite (with SWC) takes 16.6 seconds.
>
> — [vercel.com/blog/turbopack](https://vercel.com/blog/turbopack)

> 25 Oct 2022
>
> — [vercel.com/blog/turbopack](https://vercel.com/blog/turbopack)

> Up to 76.7% faster local server startup. Up to 96.3% faster code updates with Fast Refresh. Up to 45.8% faster initial route compile without caching (Turbopack does not have disk caching yet).
>
> — [nextjs.org/blog/turbopack-for-development-stable](https://nextjs.org/blog/turbopack-for-development-stable)

> Another big difference between webpack and Turbopack is that Turbopack can parallelize work across multiple CPUs, whereas with webpack, only the TypeScript / JavaScript transformation step using SWC is parallelized.
>
> — [nextjs.org/blog/turbopack-for-development-stable](https://nextjs.org/blog/turbopack-for-development-stable)

> 21 Oct 2024
>
> — [nextjs.org/blog/turbopack-for-development-stable](https://nextjs.org/blog/turbopack-for-development-stable)

> Customer site : 2x faster on a 4 core machine Customer site : 2.2x faster on a 14 core machine Small site (10K modules) : 4x faster on a 30 core machine Medium site (40K modules) : 2.5x faster on a 30 core machine Large site (70K modules) : 5x faster on a 30 core machine
>
> — [nextjs.org/blog/next-15-5](https://nextjs.org/blog/next-15-5)

> On smaller machines or smaller projects, we measured marginal or neutral improvements to the build times due to Webpack's built-in persistent cache.
>
> — [nextjs.org/blog/next-15-5](https://nextjs.org/blog/next-15-5)

> In some edge cases, we measured that webpack produced more optimized bundles.
>
> — [nextjs.org/blog/next-15-5](https://nextjs.org/blog/next-15-5)

> 18 Aug 2025
>
> — [nextjs.org/blog/next-15-5](https://nextjs.org/blog/next-15-5)

> With Turbopack, you can expect: 2–5× faster production builds Up to 10× faster Fast Refresh
>
> — [nextjs.org/blog/next-16](https://nextjs.org/blog/next-16)

> Next.js 15.5: Webpack vs Turbopack - Performance Improvements, Serious Regressions September 29, 2025
>
> — [catchmetrics.io/blog/nextjs-webpack-vs-turbopack-performance-improv…](https://www.catchmetrics.io/blog/nextjs-webpack-vs-turbopack-performance-improvements-serious-regression)

> Bottom line: In our Cal.com runs on Next 15.5.2, Turbopack reduced cold build time by ~19% (187.22 => 152.00 s).
>
> — [catchmetrics.io/blog/nextjs-webpack-vs-turbopack-performance-improv…](https://www.catchmetrics.io/blog/nextjs-webpack-vs-turbopack-performance-improvements-serious-regression)

> Machine: M2 MacBook Air Next.js: upgraded to 15.5.2 Build checks disabled: TypeScript and ESLint during build (to isolate bundler differences)
>
> — [catchmetrics.io/blog/nextjs-webpack-vs-turbopack-performance-improv…](https://www.catchmetrics.io/blog/nextjs-webpack-vs-turbopack-performance-improvements-serious-regression)

> Cold‑build benchmarking: 5 runs each with .next deleted before every run.
>
> — [catchmetrics.io/blog/nextjs-webpack-vs-turbopack-performance-improv…](https://www.catchmetrics.io/blog/nextjs-webpack-vs-turbopack-performance-improvements-serious-regression)

> Important note: Since we published this article, Vercel have contacted us and pointed out the JS size may be inaccurate due to next build issues reporting inaccurate JS file sizes
>
> — [catchmetrics.io/blog/nextjs-webpack-vs-turbopack-performance-improv…](https://www.catchmetrics.io/blog/nextjs-webpack-vs-turbopack-performance-improvements-serious-regression)

</details>
