# nixfmt-rs (Rust port of the official Nix formatter nixfmt)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MPL-2.0` · 🟢 active

> Drop-in nixfmt replacement with byte-identical output that checks all of nixpkgs about 23x faster than nixfmt-tree.

| | |
|---|---|
| **Beats** | nixfmt 1.2.0 (the official Haskell formatter), alone and as nixfmt-tree (treefmt driving nixfmt) |
| **Claimed result** | Full nixpkgs --check: 1.68 s vs 38.89 s for nixfmt-tree (23.2×); single all-packages.nix: 36.8 ms vs 762.7 ms (20.7×) |
| **Workload** | nixfmt --check over a full nixpkgs checkout (42 942 .nix files), and over the single ~12k-line all-packages.nix |
| **Metric** | wall time (hyperfine), plus user time for the tree run |
| **Hardware** | AMD EPYC 7713P 64-core |
| **Toolchain** | nixfmt 1.2.0, treefmt 2.5.0, treefmt runs with --no-cache; hyperfine |
| **Last commit** | 2026-12-09 |
| **Platforms** | Linux, macOS (static binaries, nixpkgs, cargo); WebAssembly build |
| **Install** | cargo install nixfmt_rs (binary: nixfmt), or nix run github:Mic92/nixfmt-rs |
| **Links** | [repository](https://github.com/Mic92/nixfmt-rs) · [documentation](https://github.com/Mic92/nixfmt-rs/blob/c97319fbcf7201b12ee84a7380bc4d5aa03635ca/scripts/bench.sh) · [benchmark](https://github.com/Mic92/nixfmt-rs/blob/c97319fbcf7201b12ee84a7380bc4d5aa03635ca/README.md#benchmarks) |

## Verdict

The README table times --check over a full nixpkgs checkout (42 942 .nix files) on an AMD EPYC 7713P: 1.68 s for nixfmt-rs against 38.89 s for nixfmt-tree, 23.2x. The gap is not just parallelism: user time is 9.34 s vs 216.2 s, also about 23x (derived from page data), and on a single 12k-line file, where no tree walk or parallelism is involved, it is 36.8 ms vs 762.7 ms (20.7x). The output is claimed byte-identical to nixfmt v1.2.0 across nixpkgs, so the comparison is like for like. scripts/bench.sh reproduces it with hyperfine against nixfmt and nixfmt-tree built from the flake's pinned nixpkgs, and copies the tree to a temp dir that is reset before every run.

**Why tier A:** First-party, but a public, pinned and self-contained hyperfine script (nix develop -c scripts/bench.sh), stated CPU and tool versions, and a fixed corpus from flake.lock.

## Use it when

- You format or check Nix code in CI or pre-commit hooks, especially large trees like nixpkgs
- You want to embed a Nix formatter as a Rust library or in the browser via WebAssembly

## Skip it when

- You need a nixfmt version newer than the one nixfmt-rs tracks (verified against v1.2.0)

## How it is fast

A native Rust parser and pretty-printer replace the Haskell implementation, and the CLI walks the tree itself; per-file throughput alone is about 20x higher, as the single-file run shows.

## What it costs

- A second implementation of the formatting rules that must track upstream nixfmt

## Problems with the evidence

- First-party numbers on one machine; OS not stated
- Compatibility is verified against nixfmt v1.2.0; later upstream style changes need porting

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> `--check` over a full nixpkgs checkout (42 942 `.nix` files), AMD EPYC 7713P 64-core, nixfmt 1.2.0, treefmt 2.5.0.
>
> — [github.com/Mic92/nixfmt-rs/blob/c97319fbcf7201b12ee84a7380bc4d5aa03…](https://github.com/Mic92/nixfmt-rs/blob/c97319fbcf7201b12ee84a7380bc4d5aa03635ca/README.md)

> | `nixfmt-rs --check .`             | **1.68 s** | 9.34 s    | 1.00×        |
>
> — [github.com/Mic92/nixfmt-rs/blob/c97319fbcf7201b12ee84a7380bc4d5aa03…](https://github.com/Mic92/nixfmt-rs/blob/c97319fbcf7201b12ee84a7380bc4d5aa03635ca/README.md)

> | `nixfmt-tree` (treefmt + Haskell) | 38.89 s    | 216.2 s   | 23.2×        |
>
> — [github.com/Mic92/nixfmt-rs/blob/c97319fbcf7201b12ee84a7380bc4d5aa03…](https://github.com/Mic92/nixfmt-rs/blob/c97319fbcf7201b12ee84a7380bc4d5aa03635ca/README.md)

> Single large file (`all-packages.nix`, ~12 k lines): 36.8 ms vs 762.7 ms (20.7×).
>
> — [github.com/Mic92/nixfmt-rs/blob/c97319fbcf7201b12ee84a7380bc4d5aa03…](https://github.com/Mic92/nixfmt-rs/blob/c97319fbcf7201b12ee84a7380bc4d5aa03635ca/README.md)

> Verified byte-for-byte against `nixfmt` v1.2.0 across all of   nixpkgs; swap the binary and nothing in your tree reformats.
>
> — [github.com/Mic92/nixfmt-rs/blob/c97319fbcf7201b12ee84a7380bc4d5aa03…](https://github.com/Mic92/nixfmt-rs/blob/c97319fbcf7201b12ee84a7380bc4d5aa03635ca/README.md)

> hyperfine --warmup 3 --runs 15 -N \   -n nixfmt-hs "$HS --check $BIG" \   -n nixfmt-rs "$RS --check $BIG"
>
> — [github.com/Mic92/nixfmt-rs/blob/c97319fbcf7201b12ee84a7380bc4d5aa03…](https://github.com/Mic92/nixfmt-rs/blob/c97319fbcf7201b12ee84a7380bc4d5aa03635ca/scripts/bench.sh)

</details>
