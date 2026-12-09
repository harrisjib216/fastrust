# highperapp/uuid (PHP UUID library with optional Rust FFI acceleration)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered PHP extensions](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `PHP with a Rust cdylib loaded through FFI` · `MIT` · 🟡 stale

> PHP UUID library whose 'up to 10x' Rust FFI claim rests on unmeasured expected ranges that themselves imply under 2x.

| | |
|---|---|
| **Beats** | The same library's pure-PHP generators (random_bytes based); ramsey/uuid is the usual Composer package |
| **Claimed result** | README: Rust FFI 'up to 10x'. Expected ranges: production 600,000 - 900,000 UUIDs/second; with Rust FFI 1,000,000+ UUIDs/second |
| **Workload** | Generating UUIDs (v4, v7) in a PHP loop |
| **Metric** | UUIDs per second |
| **Toolchain** | PHP 8.3+ with ext-ffi |
| **Last commit** | 2025-07-04 |
| **Platforms** | PHP 8.3+; Rust acceleration needs ext-ffi and a locally built library |
| **Install** | composer require highperapp/uuid |
| **Links** | [repository](https://github.com/highperapp/uuid) · [benchmark](https://github.com/highperapp/uuid/blob/019be63aba1623ff1bf7314f306ef9d14083275a/README.md) |

## Verdict

The README says Rust FFI 'can improve UUID generation speed by up to 10x', but publishes no measurement: its only figures are 'expected performance ranges', which put pure PHP at 600,000-900,000 UUIDs/second in production and the Rust FFI path at '1,000,000+', a gap of about 1.1-1.7x by its own numbers (derived from page data). No comparison with ramsey/uuid or PHP's own random_bytes is given, and each FFI call returns a heap-allocated C string that PHP must copy and free.

**Why tier D:** Unmeasured 'expected' ranges with no hardware, PHP version or results; PHPBench classes exist but no output is published.

## Skip it when

- You want faster UUID generation in PHP on evidence: none is published
- You can't enable ext-ffi or build Rust on deploy targets

## How it is fast

With ext-ffi enabled, v4 and v7 generation can call a small Rust library (uuid_v4, uuid_v7 and batch variants) through PHP FFI instead of assembling UUIDs from random_bytes in PHP.

## Problems with the evidence

- The 'expected' ranges are not labelled as measurements
- Per-call FFI string allocation and copying can eat the gain for single UUIDs

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> For maximum performance, you can enable Rust FFI acceleration which can improve UUID generation speed by up to 10x.
>
> — [github.com/highperapp/uuid/blob/019be63aba1623ff1bf7314f306ef9d1408…](https://github.com/highperapp/uuid/blob/019be63aba1623ff1bf7314f306ef9d14083275a/README.md)

> - **Production environment**: 600,000 - 900,000 UUIDs/second   - **With Rust FFI**: 1,000,000+ UUIDs/second
>
> — [github.com/highperapp/uuid/blob/019be63aba1623ff1bf7314f306ef9d1408…](https://github.com/highperapp/uuid/blob/019be63aba1623ff1bf7314f306ef9d14083275a/README.md)

> pub extern "C" fn uuid_v4() -> *mut c_char {
>
> — [github.com/highperapp/uuid/blob/019be63aba1623ff1bf7314f306ef9d1408…](https://github.com/highperapp/uuid/blob/019be63aba1623ff1bf7314f306ef9d14083275a/rust/src/lib.rs)

</details>
