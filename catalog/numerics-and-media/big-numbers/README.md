# Big integers and decimals

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md)</sub>

**The default:** num-bigint and rust_decimal.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**malachite (arbitrary-precision integers)**](mhogrefe-malachite.md) | Pure-Rust port of GMP and FLINT algorithms; 2.4x to 22x faster than num-bigint 0.5 in an independent benchmark, and ahead of GMP via rug on large inputs. | A | ✅ Holds up |
| [**residue-rs (exact integer arithmetic in a Residue Number System)**](supportlibrariesp4droid-residue-rs2-0.md) | Residue-number-system integers: 6.6x to 49x faster than GMP and num-bigint on dot and matrix products, if the data stays in RNS. | A | ✅ Holds up |
| [**rug (GMP big integers through Rust bindings)**](gitlab-com-tspiteri-rug.md) | Safe Rust API over GMP; 2.4x to 11x faster than num-bigint 0.5 in an independent benchmark, and the fastest library at factoring-sized numbers. | A | ✅ Holds up |
| [**ancdec (anchored decimals with separate integer and fraction fields)**](ktg0413-ancdec.md) | Decimals with separate integer and fraction fields in four widths; the 19+19-digit type is 1.05x-1.4x faster than rust_decimal on arithmetic, slower on rem and parse. | A | 🟡 Holds up in part |
| [**dashu (dashu-int arbitrary-precision integers)**](cmpute-dashu.md) | Pure-Rust, permissively licensed big integers (the ibig successor); 1.2x to 1.9x faster than num-bigint 0.5 on million-digit inputs, level with it below that. | A | 🟡 Holds up in part |
| [**decimax (fixed-size floating-point decimals, formerly lean-decimal)**](wubingzheng-decimax.md) | Fixed-size floating-point decimals packed into one integer; 2x-4x faster than rust_decimal on add and multiply in its author's benchmark, slower on some divisions. | A | 🟡 Holds up in part |
| [**libbeef (Rust translation of libbf)**](lifthrasiir-libbeef.md) | Pure-Rust translation of Bellard's libbf arbitrary-precision floats; faster than the C original at small precisions, up to 1.3x slower at large ones. | A | 🟡 Holds up in part |
| [**rust_decimal (128-bit Decimal)**](paupino-rust-decimal.md) | Copy-type 128-bit decimal (28 significant digits): 4x-16x faster than bigdecimal per operation, but no longer among the fastest fixed-size decimals. | A | 🟡 Holds up in part |
| [**fastnum (fixed-width decimals)**](neogenie-fastnum.md) | Copyable fixed-width decimals (64 to 512+ bits); 1.4x to 145x faster than heap-allocated bigdecimal, but slower than rust_decimal in independent tests. | B | 🟡 Holds up in part |
| [**fixed_num (Dec19x19 fixed-point decimal)**](wdanilo-fixed-num.md) | i128 fixed-point decimal with 19 integer and 19 fraction digits; 6x-40x faster than rust_decimal on add, compare and sum, but slower to multiply, divide and parse. | B | 🟡 Holds up in part |
| [**numext (numext-fixed-uint / numext-fixed-hash)**](cryptape-rust-numext.md) | Fixed-width U256/H256 types from Nervos CKB that divided 3x and shifted 5x faster than ethereum-types 0.8. | B | 🟡 Holds up in part |
| [**fixdec (fixed-point decimals, against rust_decimal)**](abso1ut3zer0-fixdec.md) | Fixed-precision decimal types (8 or 12 places) for trading code, plausibly 6-12x faster than rust_decimal per operation but benchmarked on an unnamed machine. | C | 🟡 Holds up in part |
| [**num-prime (primality testing and factorization)**](uutils-num-prime.md) | Number-theory crate whose u64 primality test ran about 24x faster than primal-check and factorization 3.8x faster than number-theory, but 2.5x to 4.5x slower than glass_pumpkin on big integers. | C | 🟡 Holds up in part |
| [**rusty-money (FastMoney)**](varunsrin-rusty-money.md) | Money library whose opt-in FastMoney (i64 minor units) is 2x to 4.3x faster than its rust_decimal-backed Money on single operations; the README's 'up to 5x' overstates its own table. | C | 🟡 Holds up in part |
| [**ibig (pure-Rust big integers, 0.3.6)**](tczajka-ibig.md) | Pure-Rust big integers whose large lead over num-bigint 0.4 is gone: num-bigint 0.5 now matches or beats ibig 0.3.6 on its author's own benchmark. | A | ❌ Doesn't hold up |
| [**astro-float (arbitrary-precision floats)**](stencillogic-astro-float.md) | Pure-Rust arbitrary-precision floats 'designed for performance'; its author's benchmark has it slower than rug/MPFR in every row, by 2x to 368x. | C | ❌ Doesn't hold up |
