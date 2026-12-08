# Big integers and decimals

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md)</sub>

**The default:** num-bigint and rust_decimal.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**malachite (arbitrary-precision integers)**](mhogrefe-malachite.md) | Pure-Rust port of GMP and FLINT algorithms; 2.4x to 22x faster than num-bigint 0.5 in an independent benchmark, and ahead of GMP via rug on large inputs. | A | ✅ Holds up |
| [**rug (GMP big integers through Rust bindings)**](gitlab-com-tspiteri-rug.md) | Safe Rust API over GMP; 2.4x to 11x faster than num-bigint 0.5 in an independent benchmark, and the fastest library at factoring-sized numbers. | A | ✅ Holds up |
| [**dashu (dashu-int arbitrary-precision integers)**](cmpute-dashu.md) | Pure-Rust, permissively licensed big integers (the ibig successor); 1.2x to 1.9x faster than num-bigint 0.5 on million-digit inputs, level with it below that. | A | 🟡 Holds up in part |
| [**fastnum (fixed-width decimals)**](neogenie-fastnum.md) | Copyable fixed-width decimals (64 to 512+ bits); 1.4x to 145x faster than heap-allocated bigdecimal, but slower than rust_decimal in independent tests. | B | 🟡 Holds up in part |
| [**ibig (pure-Rust big integers, 0.3.6)**](tczajka-ibig.md) | Pure-Rust big integers whose large lead over num-bigint 0.4 is gone: num-bigint 0.5 now matches or beats ibig 0.3.6 on its author's own benchmark. | A | ❌ Doesn't hold up |
