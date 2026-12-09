# Detector readout and raw-data verification

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md)</sub>

**The default:** The experiment's own decoders (for ALICE ITS: rawdata-parser and the Python decode.py).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**fastPASTA (ALICE detector raw-data verifier)**](gitlab-cern-ch-mkonig-fastpasta.md) | Rust verifier for ALICE detector readout data, about 8x faster than rawdata-parser and 480x faster than decode.py on RDH checks. | C | ✅ Holds up |
