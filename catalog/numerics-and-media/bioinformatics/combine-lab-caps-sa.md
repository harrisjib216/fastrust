# caps-sa

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust port of the CaPS-SA parallel suffix-array builder: up to 4x faster than the C++ original on small genomes, a few percent on the human genome.

| | |
|---|---|
| **Beats** | The upstream C++ CaPS-SA reference implementation (jamshed/CaPS-SA, Release build) |
| **Claimed result** | Yeast 12 MB, 4 threads: 0.99 s vs upstream ext-mem 3.94 s. Random DNA 100 MB, 4 threads: 11.39 s vs 12.17 s ext-mem, but upstream in-mem 10.10 s. GRCh38 3.1 GB, 32 threads: 10.47 min / 5.03 GB vs 10.93 min / 6.46 GB (README); 10.14 min in the bench notes ('~7% faster') |
| **Workload** | Suffix-array construction for yeast, 100 MB random DNA and the GRCh38 human genome |
| **Metric** | wall time and peak RSS |
| **Hardware** | AMD EPYC 9575F (Zen 5), 64-core x86_64 node with AVX2/AVX-512 |
| **OS** | Linux |
| **Toolchain** | cargo build --release with lto = "fat" and codegen-units = 1; upstream with CMAKE_BUILD_TYPE=Release |
| **Last commit** | 2026-08-13 |
| **Platforms** | Linux, macOS and Windows; SIMD LCP on AVX-512BW, AVX2 and NEON |
| **Install** | cargo add caps-sa |
| **Links** | [repository](https://github.com/COMBINE-lab/caps-sa) · [documentation](https://docs.rs/caps-sa) · [benchmark](https://github.com/COMBINE-lab/caps-sa/blob/d76ba9d668b69e41322c894630e1230ede8f14a3/bench/README.md) |

## Verdict

On yeast the Rust port is clearly faster: 0.99 s vs 3.94 s for upstream's external-memory path at 4 threads, with about 3.5x less RAM. On the human genome the gap is a few percent (10.14-10.47 min vs 10.93 min) and the bench notes call a 10.47-10.78 min swing run variance; on random DNA at 4 threads upstream's in-memory path (10.10 s) beats both caps-sa paths.

**Why tier A:** Same-machine runs with the harness and upstream build steps in the repository, the CPU (AMD EPYC 9575F) and release flags (fat LTO, one codegen unit) stated; first-party, and the rustc version is not given.

## Use it when

- You build suffix arrays for genomes in a Rust pipeline and want lower peak memory than the C++ tool
- Inputs are small to medium genomes, where the gap over upstream is largest

## Skip it when

- Your text is random-like with short LCPs and you have RAM for upstream's in-memory mode, which won at 4 threads

## How it is fast

Parallel sample sort with LCP-enhanced cascade merges, reusable merge buffers, Rayon-parallel partition merging and a SIMD LCP kernel dispatched once per build; the external-memory path streams partitions to disk to bound RAM.

## What it costs

- The external-memory path needs scratch disk space
- The in-memory sample-sort path uses about 10x the RAM for no wall-time gain on GRCh38

## Problems with the evidence

- The README's GRCh38 figure (10.47 min) and the bench notes' (10.14 min) differ, and the notes treat 10.47 vs 10.78 min as run variance, so the human-genome gain is within noise of a few percent
- Medians of three warm runs; no rustc version given

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-08</summary>

> | Yeast (12 MB)                | 4       | **0.99 s**      | 3.94 s           | | Random DNA 100 MB            | 4       | **11.39 s**     | 12.17 s          | | Human genome GRCh38 (3.1 GB) | 32      | **10.47 min / 5.03 GB** | 10.93 min / 6.46 GB |
>
> — [github.com/COMBINE-lab/caps-sa/blob/d76ba9d668b69e41322c894630e1230…](https://github.com/COMBINE-lab/caps-sa/blob/d76ba9d668b69e41322c894630e1230ede8f14a3/README.md)

> Builds: upstream `cmake -DCMAKE_BUILD_TYPE=Release`, this crate `cargo build --release --example caps_sa` (release profile in the workspace `Cargo.toml` enables `lto = "fat"` + `codegen-units = 1`).
>
> — [github.com/COMBINE-lab/caps-sa/blob/d76ba9d668b69e41322c894630e1230…](https://github.com/COMBINE-lab/caps-sa/blob/d76ba9d668b69e41322c894630e1230ede8f14a3/bench/README.md)

> | upstream C++ in-mem      | 38.16     | 2208   | 1.00× | **10.10** | 2208   | 1.00× |
>
> — [github.com/COMBINE-lab/caps-sa/blob/d76ba9d668b69e41322c894630e1230…](https://github.com/COMBINE-lab/caps-sa/blob/d76ba9d668b69e41322c894630e1230ede8f14a3/bench/README.md)

> | **caps-sa Rust ext-mem** | **10.14**  | **4.98**    | **0.93× / 0.77×** |
>
> — [github.com/COMBINE-lab/caps-sa/blob/d76ba9d668b69e41322c894630e1230…](https://github.com/COMBINE-lab/caps-sa/blob/d76ba9d668b69e41322c894630e1230ede8f14a3/bench/README.md)

> **caps-sa ext-mem is now ~7% faster than upstream ext-mem on wall time and uses 23% less RAM**
>
> — [github.com/COMBINE-lab/caps-sa/blob/d76ba9d668b69e41322c894630e1230…](https://github.com/COMBINE-lab/caps-sa/blob/d76ba9d668b69e41322c894630e1230ede8f14a3/bench/README.md)

> human   32t wall                  10.47 min                10.78 min   (≈ run variance)
>
> — [github.com/COMBINE-lab/caps-sa/blob/d76ba9d668b69e41322c894630e1230…](https://github.com/COMBINE-lab/caps-sa/blob/d76ba9d668b69e41322c894630e1230ede8f14a3/bench/README.md)

> #### Empirical impact (AMD EPYC 9575F / Zen 5)
>
> — [github.com/COMBINE-lab/caps-sa/blob/d76ba9d668b69e41322c894630e1230…](https://github.com/COMBINE-lab/caps-sa/blob/d76ba9d668b69e41322c894630e1230ede8f14a3/bench/README.md)

> and uses ~3.5× less RAM on this input** for both the in-memory and external-memory paths.
>
> — [github.com/COMBINE-lab/caps-sa/blob/d76ba9d668b69e41322c894630e1230…](https://github.com/COMBINE-lab/caps-sa/blob/d76ba9d668b69e41322c894630e1230ede8f14a3/bench/README.md)

</details>
