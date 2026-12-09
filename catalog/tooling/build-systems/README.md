# Build systems and monorepo task runners

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md)</sub>

**The default:** Bazel, Make, or npm scripts / Lerna.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Nx (monorepo task runner with a Rust core)**](nrwl-nx.md) | JavaScript monorepo task runner whose hashing and file watching are in Rust; replays fully cached builds 5x-7x faster than Turborepo and Lage in two runs of the same benchmark. | B | ✅ Holds up |
| [**Buck2 (Meta's build system, rewritten in Rust)**](facebook-buck2.md) | Meta's Rust rewrite of Buck, 2x faster than Buck1 by Meta's internal measure; in the only public comparison with a tuned Bazel, about the same speed. | B | 🟡 Holds up in part |
| [**Turborepo (JavaScript monorepo task runner, ported from Go to Rust)**](vercel-turborepo.md) | Vercel's monorepo task runner, ported from Go to Rust; its caching skips work, but the port has no published speed-up and on cache replay it trailed Nx 5x-7x in 2025. | B | 🟡 Holds up in part |
