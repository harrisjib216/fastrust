# Chess move generation

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md)</sub>

**The default:** Stockfish's move generator (C++), or the chess crate in Rust.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**ruci (UCI chess-engine protocol messages, parsing and I/O)**](tigerros-ruci.md) | UCI protocol crate: parses engine info lines 3.4x faster than shakmaty-uci and 23x faster than vampirc-uci, costs that rarely matter next to search. | C | ✅ Holds up |
| [**shakmaty (chess move generation)**](niklasf-shakmaty.md) | Chess and chess-variant rules library used by lichess tooling; its 2019 perft snapshot beat Stockfish 8's perft and trailed the chess crate by about 25%. | C | ✅ Holds up |
