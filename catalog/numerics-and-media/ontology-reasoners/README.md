# OWL and description-logic reasoners

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md)</sub>

**The default:** Konclude (C++) from the command line, or HermiT (Java) through the OWL API.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Kobayashi-MaRust (KM, agent-written OWL 2 DL reasoner)**](bio-ontology-research-group-kobayashi-marust.md) | Agent-written Rust OWL 2 DL reasoner; half Konclude's single-core total time on the ORE 2015 corpus it was tuned on, about 1.2x faster on the held-out half. | C | 🟡 Holds up in part |
| [**Horned-OWL (OWL2 ontology library)**](phillord-horned-owl.md) | Rust OWL2 library that claims a preliminary 20-40x speedup over the Java OWL API on large ontologies, without published workload numbers. | D | 🟡 Holds up in part |
| [**reasonable (OWL 2 RL reasoner in Rust)**](gtfierro-reasonable.md) | Rust OWL 2 RL materializer for Brick models, claimed about 7x faster than Allegro and 38x faster than Python OWL-RL in a 2020 chart. | D | 🟡 Holds up in part |
