# Dates and times

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md)</sub>

**The default:** chrono.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**jiff (datetime parsing and printing)**](burntsushi-jiff.md) | Time-zone-aware datetime library whose own benchmarks parse about 3x and print 2.4x to 13x faster than chrono; chrono still wins some date arithmetic. | C | ✅ Holds up |
| [**speedate (RFC 3339 / ISO 8601 parser)**](pydantic-speedate.md) | Lax RFC 3339 parser from pydantic: 9 ns vs 182 ns for chrono in 2022, measured before chrono rewrote its RFC 3339 parser twice. | C | 🟡 Holds up in part |
