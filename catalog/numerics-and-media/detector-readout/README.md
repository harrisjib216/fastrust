# Detector readout and raw-data verification

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md)</sub>

**The default:** The experiment's own decoders (for ALICE ITS: rawdata-parser and the Python decode.py).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**oxihipo (Rust reader for CLAS12 HIPO files, with Python bindings)**](mathieuouillon-oxihipo.md) | A Rust HIPO reader that matches the C++ and Java readers per event, avoids Java's cold-start cost, and pulls ahead with its columnar API on many cores. | A | ✅ Holds up |
| [**fastPASTA (ALICE detector raw-data verifier)**](gitlab-cern-ch-mkonig-fastpasta.md) | Rust verifier for ALICE detector readout data, about 8x faster than rawdata-parser and 480x faster than decode.py on RDH checks. | C | ✅ Holds up |
| [**evt3 (Rust decoder for Prophesee/Metavision EVT 3.0 event-camera files, with Python bindings)**](muthmann-evt3.md) | A Rust EVT 3.0 event-camera decoder that converts recordings to CSV 1.6x faster than Prophesee's sample C++ decoder, mostly through faster output formatting. | C | 🟡 Holds up in part |
