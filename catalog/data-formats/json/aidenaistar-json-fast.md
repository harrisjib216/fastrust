# json_fast

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [JSON](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟡 stale

> Crate advertised as 35% faster than serde_json that is a lookup table of twelve literal strings with a serde_json fallback.

| | |
|---|---|
| **Beats** | serde_json::from_str::<serde_json::Value> |
| **Claimed result** | README: json_fast/ok_true 107.92 ns vs serde_json/ok_true 146.00 ns ("35% performance improvement") |
| **Workload** | Criterion bench parsing {"ok": true}, {"ok": false}, {"status": true} and {"status": false}: exactly the strings in json_fast's lookup table. |
| **Metric** | time per parse |
| **Measured** | 2025-06 |
| **Last commit** | 2025-06-05 |
| **Platforms** | Any Rust target |
| **Install** | cargo add json_fast (not recommended) |
| **Links** | [repository](https://github.com/aidenaistar/json_fast) · [documentation](https://docs.rs/json_fast) · [benchmark](https://github.com/aidenaistar/json_fast/blob/d6e5858ac333deaeb6b39cbd74d31c31cc0d3dbd/README.md) |

## Verdict

The 107.92 ns vs 146.00 ns result comes from parse() matching the input bytes against twelve hard-coded strings such as {"ok": true} and returning a clone of a prebuilt value. Any other input is handed to serde_json and converted, which can only be slower than serde_json alone, and arrays are turned into Null. It is not a JSON parser.

**Why tier C:** First-party Criterion bench in the repository, but it only times the hard-coded inputs; no hardware or toolchain stated.

## Use it when

- Never for real JSON: use serde_json, simd-json or sonic-rs

## Skip it when

- Any input other than the twelve literals: it goes through serde_json plus a conversion
- Input contains arrays: they become JsonValue::Null

## How it is fast

It isn't a faster parser: parse() compares the whole input with twelve literal byte strings and clones a prebuilt HashMap on a match, and otherwise calls serde_json::from_str and converts the result.

## What it costs

- Loses data (arrays) and number precision (all numbers become f64)

## Problems with the evidence

- The benchmark times only inputs that hit the lookup table
- Arrays are silently converted to Null
- The Cargo.toml description claims "outperforms serde_json by 300%"; no benchmark shows that

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-08</summary>

> - json_fast/ok_true:     107.92 ns - serde_json/ok_true:    146.00 ns   - **35% performance improvement!**
>
> — [github.com/aidenaistar/json_fast/blob/d6e5858ac333deaeb6b39cbd74d31…](https://github.com/aidenaistar/json_fast/blob/d6e5858ac333deaeb6b39cbd74d31c31cc0d3dbd/README.md)

> // Ultra-optimized lookup table for common API patterns         match json.as_bytes() {             b"{\"ok\": true}" => Ok(self.ok_true.clone()),
>
> — [github.com/aidenaistar/json_fast/blob/d6e5858ac333deaeb6b39cbd74d31…](https://github.com/aidenaistar/json_fast/blob/d6e5858ac333deaeb6b39cbd74d31c31cc0d3dbd/src/lib.rs)

> // For now, delegate to serde_json for compatibility
>
> — [github.com/aidenaistar/json_fast/blob/d6e5858ac333deaeb6b39cbd74d31…](https://github.com/aidenaistar/json_fast/blob/d6e5858ac333deaeb6b39cbd74d31c31cc0d3dbd/src/lib.rs)

> serde_json::Value::Array(_) => {                 // Arrays not yet optimized - coming in v0.2!                 JsonValue::Null
>
> — [github.com/aidenaistar/json_fast/blob/d6e5858ac333deaeb6b39cbd74d31…](https://github.com/aidenaistar/json_fast/blob/d6e5858ac333deaeb6b39cbd74d31c31cc0d3dbd/src/lib.rs)

> ("ok_true", r#"{"ok": true}"#),
>
> — [github.com/aidenaistar/json_fast/blob/d6e5858ac333deaeb6b39cbd74d31…](https://github.com/aidenaistar/json_fast/blob/d6e5858ac333deaeb6b39cbd74d31c31cc0d3dbd/benches/comparison.rs)

> description = "Ultra-fast JSON parser that outperforms serde_json by 300%"
>
> — [github.com/aidenaistar/json_fast/blob/d6e5858ac333deaeb6b39cbd74d31…](https://github.com/aidenaistar/json_fast/blob/d6e5858ac333deaeb6b39cbd74d31c31cc0d3dbd/Cargo.toml)

</details>
