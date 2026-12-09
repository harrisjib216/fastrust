# SP1 (RISC-V zkVM prover)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Blockchain clients, EVMs and Ethereum tooling](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> RISC-V zkVM: a third-party CPU run proved large programs 5-9x faster than RISC Zero, but RISC Zero was faster on small ones and gave 6x smaller proofs.

| | |
|---|---|
| **Beats** | RISC Zero's zkVM (risc0-zkvm 2.0.0, succinct receipts) proving the same Rust guest programs on the same CPU-only machine, in zkSecurity's benchmark published in StarkWare's S-two book |
| **Claimed result** | Prover time in seconds, SP1 vs RISC Zero, CPU-only: Fibonacci n = 1048576 72.028 vs 306.386, n = 4194304 222.332 vs 1206.76, n = 32768 15.003 vs 17.128; SHA-256 of 524288 bytes 513.726 vs 4673.32, with precompiles 233.959 vs 2825.46; SHA-256 of 256 bytes 12.71 vs 11.196, with precompiles 34.019 vs 8.316; SHA-256 chain of 32768 iterations 1698.85 vs 8791.74. SP1 5.4x and 9.1x faster on the largest Fibonacci and SHA-256 runs, RISC Zero 4.1x faster on the smallest SHA-256 run with precompiles (derived from page data) |
| **Workload** | zkSecurity's zkvm-benchmarks: Rust guest programs computing n Fibonacci iterations, SHA-256 of n bytes with the sha2 crate (plain and with each zkVM's patched precompile crate), and n chained SHA-256 hashes, each proved to a single compressed (SP1) or succinct (RISC Zero) STARK proof and verified; prover time, verifier time, proof size, cycles and peak memory recorded. |
| **Metric** | prover time |
| **Hardware** | AMD EPYC-Rome, 24 cores and 48 threads, 184.25 GB RAM; CPU only, no GPU acceleration |
| **OS** | Ubuntu 24.04.2 LTS |
| **Toolchain** | sp1-sdk and sp1-zkvm 5.0.0; risc0-zkvm 2.0.0; guest and host built with opt-level 3; rustc version not stated |
| **Measured** | 2025-07-03 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux and macOS for local CPU proving; CUDA GPUs for the GPU prover; Succinct's hosted prover network |
| **Install** | curl -L https://sp1up.succinct.xyz \| bash, then sp1up; cargo add sp1-sdk |
| **Links** | [repository](https://github.com/succinctlabs/sp1) · [documentation](https://docs.succinct.xyz) · [benchmark](https://docs.starknet.io/learn/S-two-book/benchmarks) |

## Verdict

SP1 says it is the fastest zkVM, and Succinct's 2024 GPU comparison claimed proving 10x cheaper than any other zkVM. A third-party CPU-only run (SP1 5.0.0 vs RISC Zero 2.0.0, July 2025) supports it for large programs: Fibonacci with n = 4194304 proved in 222.332 s against 1206.76 s, and SHA-256 over 512 KiB in 513.726 s against 4673.32 s. For small programs RISC Zero was faster (SHA-256 of 256 bytes: 11.196 s vs 12.71 s, and 8.316 s vs 34.019 s with precompiles), and its proofs were smaller (223.2 KB vs 1315.5 KB) and verified faster, so 'fastest' depends on program size and on GPU provers neither run measured.

**Why tier B:** Run by zkSecurity and published by StarkWare, which competes with both but neither of these two, with the benchmark repository commit, crate versions, OS, CPU and date stated; CPU-only and with no rustc version, while production proving of both normally runs on GPUs.

## Use it when

- Proving large Rust programs such as Ethereum block execution or light clients, where SP1's per-cycle cost and precompiles dominate
- Workloads heavy in hashing or signature checks that its precompiles cover

## Skip it when

- Short programs or small inputs: RISC Zero proved SHA-256 of 256 bytes faster, and 4x faster with precompiles
- Proof size or verification time matters more than proving time: RISC Zero's succinct receipts were 223.2 KB against SP1's 1315.5 KB compressed proofs (both are usually wrapped in a SNARK for on-chain use)

## How it is fast

SP1 proves RISC-V execution with STARKs over a small 31-bit prime field, built on Plonky3, and leans on precompiles: dedicated circuits for SHA-256, Keccak, elliptic-curve and big-integer operations that replace thousands of RISC-V cycles with one call. Execution is split into shards proved in parallel and then recursively compressed into one proof. That fixed recursion and compression cost is why small programs, and small inputs with precompiles, can take longer than on RISC Zero, while the per-cycle cost advantage dominates as programs grow.

## What it costs

- Larger proofs than RISC Zero's before SNARK wrapping
- Precompile speedups require patched forks of crates such as sha2, k256 and sha3

## Problems with the evidence

- CPU-only; both projects mainly sell GPU and network proving, which this run did not measure
- Measured with SP1 5.0.0 and RISC Zero 2.0.0 in July 2025; SP1 is now at 6.x and both have changed their provers since
- The two vendors' own comparisons contradict each other: Succinct's 2024 post says RISC Zero's numbers compared SP1's CPU prover with RISC Zero's GPU prover
- SP1 uses 100 bits of conjectured security and RISC Zero 96 bits in this table, so the proofs are not identical in strength

## Evidence

<details>
<summary>17 quotes from the sources, checked 2026-12-08</summary>

> - All benchmarks presented here are **CPU-only** and do not utilize any GPU acceleration.
>
> — [github.com/starknet-io/starknet-docs/blob/cb11355fbaee0dc3c69ceef2e…](https://github.com/starknet-io/starknet-docs/blob/cb11355fbaee0dc3c69ceef2eac07be3cda2f47f/learn/S-two-book/benchmarks/index.mdx)

> - **Commit Hash**: f27856ec17fbd9e85ec31cba9c2cb9e96d8dd08f - **Timestamp**: Thursday, July 03, 2025 20:52:50 UTC
>
> — [github.com/starknet-io/starknet-docs/blob/cb11355fbaee0dc3c69ceef2e…](https://github.com/starknet-io/starknet-docs/blob/cb11355fbaee0dc3c69ceef2eac07be3cda2f47f/learn/S-two-book/benchmarks/index.mdx)

> Ubuntu 24.04.2 LTS
>
> — [github.com/starknet-io/starknet-docs/blob/cb11355fbaee0dc3c69ceef2e…](https://github.com/starknet-io/starknet-docs/blob/cb11355fbaee0dc3c69ceef2eac07be3cda2f47f/learn/S-two-book/benchmarks/index.mdx)

> - **Model name**: AMD EPYC-Rome Processor
>
> — [github.com/starknet-io/starknet-docs/blob/cb11355fbaee0dc3c69ceef2e…](https://github.com/starknet-io/starknet-docs/blob/cb11355fbaee0dc3c69ceef2eac07be3cda2f47f/learn/S-two-book/benchmarks/index.mdx)

> |       n |   jolt |     sp1 |   openvm |      r0 |   stone |   stwo | |----:|----:|----:|----:|----:|----:|----:| |   32768 |  3.208 |  15.003 |   34.291 |  17.128 |  56.325 | 13.198 |
>
> — [github.com/starknet-io/starknet-docs/blob/cb11355fbaee0dc3c69ceef2e…](https://github.com/starknet-io/starknet-docs/blob/cb11355fbaee0dc3c69ceef2eac07be3cda2f47f/learn/S-two-book/benchmarks/index.mdx)

> | 1048576 |  54.42 |  72.028 |  320.082 | 306.386 |      💾 | 18.612 | | 2097152 | 107.89 | 128.215 |  515.567 |  605.92 |      💾 | 31.047 | | 4194304 |     ❌ | 222.332 |  1042.58 | 1206.76 |      💾 | 60.939 |
>
> — [github.com/starknet-io/starknet-docs/blob/cb11355fbaee0dc3c69ceef2e…](https://github.com/starknet-io/starknet-docs/blob/cb11355fbaee0dc3c69ceef2eac07be3cda2f47f/learn/S-two-book/benchmarks/index.mdx)

> |      n |   jolt |     sp1 |   openvm |      r0 |   stone |   stwo |   sp1-precompile |   r0-precompile |   openvm-precompile | |----:|----:|----:|----:|----:|----:|----:|----:|----:|----:| |    256 |  1.657 |   12.71 |   28.943 |  11.196 |  10.835 | 17.978 |           34.019 |           8.316 |              44.301 |
>
> — [github.com/starknet-io/starknet-docs/blob/cb11355fbaee0dc3c69ceef2e…](https://github.com/starknet-io/starknet-docs/blob/cb11355fbaee0dc3c69ceef2eac07be3cda2f47f/learn/S-two-book/benchmarks/index.mdx)

> | 524288 |     ❌ | 513.726 |  1790.29 | 4673.32 |      💾 | 43.242 |          233.959 |         2825.46 |             393.678 |
>
> — [github.com/starknet-io/starknet-docs/blob/cb11355fbaee0dc3c69ceef2e…](https://github.com/starknet-io/starknet-docs/blob/cb11355fbaee0dc3c69ceef2eac07be3cda2f47f/learn/S-two-book/benchmarks/index.mdx)

> | 32768 |     ❌ | 1698.85 |  7067.26 | 8791.74 |      💾 | 25.041 |          628.712 |         1443.04 |             388.56 |
>
> — [github.com/starknet-io/starknet-docs/blob/cb11355fbaee0dc3c69ceef2e…](https://github.com/starknet-io/starknet-docs/blob/cb11355fbaee0dc3c69ceef2eac07be3cda2f47f/learn/S-two-book/benchmarks/index.mdx)

> | [RISC Zero](https://github.com/risc0/risc0)             | RISC-V         | Rust       | STARK-based   | 96 bits       | | [SP1](https://github.com/succinctlabs/sp1)       | RISC-V         | Rust       | STARK-based   | 100 bits      |
>
> — [github.com/starknet-io/starknet-docs/blob/cb11355fbaee0dc3c69ceef2e…](https://github.com/starknet-io/starknet-docs/blob/cb11355fbaee0dc3c69ceef2eac07be3cda2f47f/learn/S-two-book/benchmarks/index.mdx)

> sp1-sdk = "5.0.0"
>
> — [github.com/zksecurity/zkvm-benchmarks/blob/f27856ec17fbd9e85ec31cba…](https://github.com/zksecurity/zkvm-benchmarks/blob/f27856ec17fbd9e85ec31cba9c2cb9e96d8dd08f/sp1/Cargo.toml)

> risc0-zkvm = { version = "2.0.0" }
>
> — [github.com/zksecurity/zkvm-benchmarks/blob/f27856ec17fbd9e85ec31cba…](https://github.com/zksecurity/zkvm-benchmarks/blob/f27856ec17fbd9e85ec31cba9c2cb9e96d8dd08f/risczero/fib/host/Cargo.toml)

> let prove_info = prover.prove_with_opts(env, FIBONACCI_ELF, &ProverOpts::succinct()).unwrap();
>
> — [github.com/zksecurity/zkvm-benchmarks/blob/f27856ec17fbd9e85ec31cba…](https://github.com/zksecurity/zkvm-benchmarks/blob/f27856ec17fbd9e85ec31cba9c2cb9e96d8dd08f/risczero/fib/host/src/main.rs)

> let proof = client.prove(&pk, &stdin).compressed().run().unwrap();
>
> — [github.com/zksecurity/zkvm-benchmarks/blob/f27856ec17fbd9e85ec31cba…](https://github.com/zksecurity/zkvm-benchmarks/blob/f27856ec17fbd9e85ec31cba9c2cb9e96d8dd08f/sp1/src/main.rs)

> SP1 is the fastest, most-feature complete zero-knowledge virtual machine (zkVM)
>
> — [github.com/succinctlabs/sp1/blob/2ff177d60023b0019385772eaef968957b…](https://github.com/succinctlabs/sp1/blob/2ff177d60023b0019385772eaef968957bd39ef7/README.md)

> We note that RISC0’s latest benchmarks against SP1 misleadingly compared our CPU performance to their GPU results.
>
> — [blog.succinct.xyz/sp1-benchmarks-8-6-24/](https://blog.succinct.xyz/sp1-benchmarks-8-6-24/)

> If you’re building a rollup, SP1’s proving costs per block are 10x cheaper than any other zkVM.
>
> — [blog.succinct.xyz/sp1-benchmarks-8-6-24/](https://blog.succinct.xyz/sp1-benchmarks-8-6-24/)

</details>
