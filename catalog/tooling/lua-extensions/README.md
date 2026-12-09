# Rust-powered Lua modules

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md)</sub>

**The default:** lua-cjson and other C modules, or the pure-Lua library for the job (e.g. dkjson).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**qjson (lazy JSON decoder for LuaJIT/OpenResty)**](api7-lua-qjson.md) | Lazy, SIMD-indexed JSON decoder for OpenResty from the APISIX team; 13x to 36x lua-cjson's throughput when a gateway reads a few fields of large request bodies. | A | ✅ Holds up |
| [**rsjson (serde_json for Lua)**](skitsanos-rsjson.md) | serde_json-backed JSON module for Lua via mlua; 5x faster than pure-Lua dkjson but, by its own numbers, about 2.6x to 2.9x slower than lua-cjson. | C | ❌ Doesn't hold up |
