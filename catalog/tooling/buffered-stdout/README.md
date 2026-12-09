# Buffered stdout and console output

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md)</sub>

**The default:** std's print!/println! (stdout locked per call and line-buffered); a locked stdout wrapped in BufWriter.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**dmoj (unsynchronized print!/println! for online judges)**](dmoj-dmoj-rust.md) | Drop-in print!/println! macros for online judges claiming about 10x faster output by buffering stdout without locks. | D | 🟡 Holds up in part |
