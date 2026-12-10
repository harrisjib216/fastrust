# Bloom filters and sketches

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md)</sub>

**The default:** The bloomfilter crate (and hyperloglogplus for cardinality estimation).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**cardinality-estimator (Cloudflare HyperLogLog++)**](cloudflare-cardinality-estimator.md) | Cloudflare's HyperLogLog++ with exact small-set modes; far faster estimates and far less heap than hyperloglogplus, with amadeus-streaming close or ahead at mid sizes. | A | ✅ Holds up |
| [**uddsketch-rs (UDDSketch quantile sketch)**](v0y4g3r-uddsketch-rs.md) | UDDSketch quantile sketch with batch ingestion; 5.7x (scalar) to 7.9x (SIMD) faster than TimescaleDB Toolkit's uddsketch at 1K-8K values per batch. | A | ✅ Holds up |
| [**rBloom (Bloom filter, Python package)**](kenanhanke-rbloom.md) | A set-like Bloom filter in Rust for Python; 16-63x faster than pure-Python pybloom3 and bloom-filter2 and 1.8x faster than C-based pybloomfiltermmap3 in its own benchmark. | B | ✅ Holds up |
| [**ddsketchy (DDSketch quantile sketch)**](pmcgleenon-ddsketchy.md) | DDSketch quantile sketch bit-exact with Datadog's mapping; merges 7.2x and queries up to 14x faster than sketches-ddsketch on the author's EC2 run. | C | ✅ Holds up |
| [**fastDigest (t-digest quantile sketches, Python package)**](moritzmucha-fastdigest.md) | A Rust t-digest for Python; builds a 1M-value digest and estimates the median 480x faster than the pure-Python tdigest package and 3.3x faster than pytdigest. | C | ✅ Holds up |
| [**quantogram (streaming quantiles with log-sized histogram bins)**](paulchernoch-quantogram.md) | Histogram-based streaming quantile estimator with a relative-error bound that queries about 30x faster than the quantiles crate's CKMS at 50,000 samples on the author's benchmark. | C | ✅ Holds up |
| [**zw-fast-quantile (Zhang-Wang epsilon-approximate quantiles, against GK01 in the quantiles crate)**](mno2-zw-fast-quantile.md) | Zhang-Wang streaming quantile summaries: 5x faster inserts than Greenwald-Khanna from the quantiles crate, same query speed. | C | ✅ Holds up |
| [**ofilter (Bloom filters, including thread-safe and streaming)**](gitlab-com-liberecofr-ofilter.md) | Bloom filter crate with thread-safe and streaming (aging) variants, about 2.9x faster than bloomfilter 1.0 per insert-and-check in a one-off snapshot. | C | 🟡 Holds up in part |
| [**quickbloom**](rasesh2005-quickbloom.md) | Bloom filter with cache-line-blocked and lock-free atomic variants; reports inserts about 25% faster than fastbloom 0.9, without publishing the comparison code. | C | 🟡 Holds up in part |
| [**fastbloom (single-hash Bloom filter)**](tomtomwombat-fastbloom.md) | Bloom filter that derives every bit index from one hash of the item; charted 2-20x faster than bloomfilter, but with a faster hasher than the crates it beats. | D | 🟡 Holds up in part |
| [**hyperloglockless (HyperLogLog with O(1) count and atomic registers)**](tomtomwombat-hyperloglockless.md) | HyperLogLog with a cached O(1) count and a lock-free atomic variant; claims 5x faster and ~100x more accurate sparse mode than hyperloglogplus, in charts only. | D | 🟡 Holds up in part |
| [**flowerbloom (Bloom filter)**](rauljordan-flowerbloom.md) | Small Bloom filter crate whose README claims a 250x win over bloomfilter; its own benchmark code shows the labels swapped, so the slow figure is flowerbloom. | C | ❌ Doesn't hold up |
