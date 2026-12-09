# Bloom filters and sketches

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md)</sub>

**The default:** The bloomfilter crate (and hyperloglogplus for cardinality estimation).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**cardinality-estimator (Cloudflare HyperLogLog++)**](cloudflare-cardinality-estimator.md) | Cloudflare's HyperLogLog++ with exact small-set modes; far faster estimates and far less heap than hyperloglogplus, with amadeus-streaming close or ahead at mid sizes. | A | ✅ Holds up |
| [**uddsketch-rs (UDDSketch quantile sketch)**](v0y4g3r-uddsketch-rs.md) | UDDSketch quantile sketch with batch ingestion; 5.7x (scalar) to 7.9x (SIMD) faster than TimescaleDB Toolkit's uddsketch at 1K-8K values per batch. | A | ✅ Holds up |
| [**ddsketchy (DDSketch quantile sketch)**](pmcgleenon-ddsketchy.md) | DDSketch quantile sketch bit-exact with Datadog's mapping; merges 7.2x and queries up to 14x faster than sketches-ddsketch on the author's EC2 run. | C | ✅ Holds up |
| [**quickbloom**](rasesh2005-quickbloom.md) | Bloom filter with cache-line-blocked and lock-free atomic variants; reports inserts about 25% faster than fastbloom 0.9, without publishing the comparison code. | C | 🟡 Holds up in part |
| [**fastbloom (single-hash Bloom filter)**](tomtomwombat-fastbloom.md) | Bloom filter that derives every bit index from one hash of the item; charted 2-20x faster than bloomfilter, but with a faster hasher than the crates it beats. | D | 🟡 Holds up in part |
| [**hyperloglockless (HyperLogLog with O(1) count and atomic registers)**](tomtomwombat-hyperloglockless.md) | HyperLogLog with a cached O(1) count and a lock-free atomic variant; claims 5x faster and ~100x more accurate sparse mode than hyperloglogplus, in charts only. | D | 🟡 Holds up in part |
