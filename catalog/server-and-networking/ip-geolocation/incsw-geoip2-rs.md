# geoip2 (MaxMind DB reader)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [IP geolocation lookups (MaxMind DB)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Borrowing MaxMind DB reader that decodes GeoIP2 records 7-9% faster than maxminddb by default and up to 1.9x faster with unchecked UTF-8.

| | |
|---|---|
| **Beats** | maxminddb 0.27.2 (oschwald/maxminddb-rust), the usual Rust reader for GeoIP2/GeoLite2 .mmdb files |
| **Claimed result** | Default features: City 1,782.38 vs 1,915.71 ns/iter, Country 908.45 vs 993.89 ns/iter (1.07x and 1.09x). geoip2 unsafe-str vs maxminddb unsafe-str-decode: City 999.06 vs 1,708.32 ns/iter, Country 467.06 vs 875.96 ns/iter (1.71x and 1.88x). maxminddb with simdutf8: 1,870.60 and 960.99 ns/iter. Ratios derived from page data. |
| **Workload** | Looking up and decoding the City or Country record for one IPv4 address (81.2.69.142) in the paid GeoIP2-City and GeoIP2-Country databases, read into memory |
| **Metric** | ns per lookup (libtest bench) |
| **Hardware** | AMD Ryzen 5 3600 |
| **OS** | Ubuntu 20.04.3 LTS |
| **Toolchain** | cargo 1.95.0-nightly |
| **Measured** | 2026-02 |
| **Last commit** | 2026-02-20 |
| **Platforms** | Any Rust target |
| **Install** | cargo add geoip2 |
| **Links** | [repository](https://github.com/IncSW/geoip2-rs) · [documentation](https://docs.rs/geoip2) · [benchmark](https://github.com/IncSW/geoip2-rs/blob/b3b31855aed3a83a442efec00ba20c500253ec71/README.md) |

## Verdict

On a Ryzen 5 3600 with a February 2026 nightly, geoip2's default build decodes a City record in 1,782 ns against maxminddb's 1,916 ns and a Country record in 908 ns against 994 ns, a 7% to 9% lead; with each crate's unchecked-UTF-8 option the gap widens to 1.7x to 1.9x. The benchmark looks up one IP address in a loop, so it measures hot-cache decoding, and maxminddb has since moved from 0.27 to 0.33.

**Why tier A:** Benchmark code in the repository, with the toolchain, CPU and OS stated; first-party, and it needs the paid GeoIP2 databases to reproduce.

## Use it when

- High-volume IP enrichment (log pipelines, request middleware) where per-lookup decode cost adds up

## Skip it when

- You need maxminddb's newer API features or field-level decoding; the default-feature gain is under 10%
- You cannot trust the .mmdb file, in which case keep UTF-8 validation on

## How it is fast

Derive-generated decoders (geoip2-codegen) read records straight into structs of borrowed &str fields, with localized-name maps kept as flat Vec<(&str, &str)> rather than ordered maps; the unsafe-str feature also skips UTF-8 validation of strings from the database.

## What it costs

- unsafe-str trusts the database's strings to be valid UTF-8

## Problems with the evidence

- One IP address looked up repeatedly; cache-hot, and results are not passed through black_box
- Compared against maxminddb 0.27.2; maxminddb is now 0.33
- Needs the paid GeoIP2 databases to reproduce

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> Tested on paid DB on cargo 1.95.0-nightly, Ryzen 5 3600, Ubuntu 20.04.3 LTS.
>
> — [github.com/IncSW/geoip2-rs/blob/b3b31855aed3a83a442efec00ba20c50025…](https://github.com/IncSW/geoip2-rs/blob/b3b31855aed3a83a442efec00ba20c500253ec71/README.md)

> ### [IncSW/geoip2-rs](https://github.com/IncSW/geoip2-rs) `default` ``` city      1,782.38 ns/iter (+/- 28.49) country     908.45 ns/iter (+/- 7.62) ``` `unsafe-str` ``` city        999.06 ns/iter (+/- 8.87) country     467.06 ns/iter (+/- 5.79) ```
>
> — [github.com/IncSW/geoip2-rs/blob/b3b31855aed3a83a442efec00ba20c50025…](https://github.com/IncSW/geoip2-rs/blob/b3b31855aed3a83a442efec00ba20c500253ec71/README.md)

> ### [oschwald/maxminddb-rust](https://github.com/oschwald/maxminddb-rust) 0.27.2. `default` ``` city      1,915.71 ns/iter (+/- 29.17) country     993.89 ns/iter (+/- 47.24) ``` `simdutf8` ``` city      1,870.60 ns/iter (+/- 32.75) country     960.99 ns/iter (+/- 22.91) ``` `unsafe-str-decode` ``` city      1,708.32 ns/iter (+/- 27.23) country     875.96 ns/iter (+/- 44.86) ```
>
> — [github.com/IncSW/geoip2-rs/blob/b3b31855aed3a83a442efec00ba20c50025…](https://github.com/IncSW/geoip2-rs/blob/b3b31855aed3a83a442efec00ba20c500253ec71/README.md)

> let ip = IpAddr::from_str("81.2.69.142").unwrap(); b.iter(|| { reader.lookup(ip).unwrap(); });
>
> — [github.com/IncSW/geoip2-rs/blob/b3b31855aed3a83a442efec00ba20c50025…](https://github.com/IncSW/geoip2-rs/blob/b3b31855aed3a83a442efec00ba20c500253ec71/benches/geoip.rs)

</details>
