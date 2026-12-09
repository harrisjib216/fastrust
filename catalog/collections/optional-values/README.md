# Space-efficient optional values

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md)</sub>

**The default:** std Option<T> (niche-optimized for bool, char, references, Box and NonZero*).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**optional (OptionBool and Optioned<T>)**](llogiq-optional.md) | OptionBool and Optioned<T>, space-saving stand-ins for Option; the compiler now packs Option<bool> into one byte itself, and the 2016 speed numbers are mixed. | C | ❌ Doesn't hold up |
