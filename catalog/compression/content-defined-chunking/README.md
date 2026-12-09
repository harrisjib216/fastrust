# Content-defined chunking

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md)</sub>

**The default:** FastCDC (the fastcdc crate's v2020 chunker).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**MinCDC (content-defined chunking, against FastCDC)**](orlp-mincdc.md) | Minimum-of-window content-defined chunker: 5-9x faster than FastCDC with about the same deduplication and a bounded chunk-size distribution. | A | ✅ Holds up |
