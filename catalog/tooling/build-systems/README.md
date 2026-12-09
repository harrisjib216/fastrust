# Build systems and monorepo task runners

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md)</sub>

**The default:** Bazel, Make, or npm scripts / Lerna.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**nrr (npm script runner)**](ryanccn-nrr.md) | Runs package.json scripts without starting Node: 1.6 ms per call vs 154.6 ms for npm run and 6.1 ms for node --run on an EC2 t4g.micro. | A | ✅ Holds up |
| [**Nx (monorepo task runner with a Rust core)**](nrwl-nx.md) | JavaScript monorepo task runner whose hashing and file watching are in Rust; replays fully cached builds 5x-7x faster than Turborepo and Lage in two runs of the same benchmark. | B | ✅ Holds up |
| [**armake2 (Arma 3 mod build tool)**](koffeinflummi-armake2.md) | Rust successor to the C armake; 1.12-1.56x faster full Arma 3 mod builds in its 2018 README. | C | ✅ Holds up |
| [**rgl (Minecraft Bedrock add-on compiler, Regolith-compatible)**](ink0rr-rgl.md) | A Regolith-compatible Bedrock add-on compiler that built Mojang's sample project 8x faster than Regolith (4.2x vs its unsafe fast mode). | C | ✅ Holds up |
| [**Buck2 (Meta's build system, rewritten in Rust)**](facebook-buck2.md) | Meta's Rust rewrite of Buck, 2x faster than Buck1 by Meta's internal measure; in the only public comparison with a tuned Bazel, about the same speed. | B | 🟡 Holds up in part |
| [**Turborepo (JavaScript monorepo task runner, ported from Go to Rust)**](vercel-turborepo.md) | Vercel's monorepo task runner, ported from Go to Rust; its caching skips work, but the port has no published speed-up and on cache replay it trailed Nx 5x-7x in 2025. | B | 🟡 Holds up in part |
| [**dum (npm scripts runner)**](egoist-dum.md) | Native replacement for npm run and npx that starts scripts without booting the npm CLI; 41.7 ms vs 333.7 ms for npm run in a 2021 hyperfine run. | C | 🟡 Holds up in part |
| [**Nub (script runner and bin runner: nub run, nubx)**](nubjs-nub.md) | Rust front end for Node.js projects whose script and bin runners dispatch in about 15 ms, 20-30x faster than npm run/npx and pnpm, but only about 2x faster than Node's built-in node --run. | C | 🟡 Holds up in part |
| [**Blaze (Rust port of Bazel)**](liamwarfield-blaze.md) | LLM-assisted Rust port of Bazel 9.3.2 with no JVM; faster cold starts per its charts, but a full workerd build ran slower than Bazel. | D | 🟡 Holds up in part |
