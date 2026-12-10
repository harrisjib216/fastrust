# talc (no_std and WebAssembly allocator)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Memory allocators](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> no_std and WebAssembly allocator; 2.4x the allocation throughput of Rust's default wasm allocator, dlmalloc, in its own benchmark, at about a quarter of the code size.

| | |
|---|---|
| **Beats** | Rust's default allocator on wasm32-unknown-unknown (the dlmalloc port bundled in std), not a system allocator; lol_alloc 0.4 and rlsf 0.2 are the other columns |
| **Claimed result** | Average actions per microsecond in the wasm random-actions benchmark, Talc (Dynamic) vs DLMalloc: alloc and dealloc 28.24 vs 11.91 (2.4x), alloc, dealloc and realloc 12.23 vs 6.35 (1.9x); RLSF (Normal) 19.52 and 9.61, lol_alloc 4.07 and 3.05. Module size after wasm-opt -Oz: 1625 bytes vs 5539 for DLMalloc, 858 for lol_alloc and 337 with no allocator. Talc's v4 README measured 6.7 vs 5.9 actions/us (1.1x) (ratios derived from page data). |
| **Workload** | wasm-perf: a wasm32 module run under Deno performs 100 iterations of 100,000 random actions after one warm-up iteration, allocating 1 to 10000 bytes with random power-of-two alignments, freeing random live allocations and, in the second run, reallocating to 1 to 10000 bytes, keeping at least 100 allocations live. wasm-size: the size of a small module after LTO and wasm-opt -Oz. |
| **Metric** | throughput |
| **Toolchain** | wasm-pack build --release --target deno with opt-level "z" and codegen-units 1, run with Deno; rustc and Deno versions not stated; talc 5.x at commit 524e2bc |
| **Measured** | 2026-08-24 |
| **Last commit** | 2026-12-02 |
| **Platforms** | no_std and WebAssembly (single-threaded TalcCell, or TalcLock with a lock_api lock for threaded use); any target with a memory region to manage |
| **Install** | cargo add talc, then set talc::wasm::new_wasm_dynamic_allocator() as the #[global_allocator] on wasm32 |
| **Links** | [repository](https://github.com/SFBdragon/talc) · [documentation](https://docs.rs/talc) · [benchmark](https://github.com/SFBdragon/talc/blob/46d30ea3939f2e0133fde32ad1b21c1b39142548/BENCHMARKS_WASM.md) |

## Verdict

In the author's August 2026 WebAssembly benchmark, Talc's default dynamic-heap configuration did 2.4x as many random allocate and free actions per microsecond as Rust's default wasm allocator, dlmalloc, and 1.9x as many with reallocation mixed in, while its allocator code was about a quarter of dlmalloc's size. That is the claim as stated. The lead has varied between releases (about 1.1x in the v4 README), the runtime memory cost is 10-15% higher by the author's rough estimate, and no CPU, rustc or Deno version is given.

**Why tier C:** Benchmark source and a just recipe are in the repository, with the raw CSV committed and build settings in Cargo.toml, but no CPU, OS, rustc or Deno version is stated; first-party.

## Use it when

- Single-threaded wasm32 modules that allocate a lot and want a faster global allocator than the default dlmalloc
- wasm builds where module size matters but lol_alloc's speed is too low
- no_std, embedded or kernel code that needs a general-purpose allocator over a fixed arena or growable heaps

## Skip it when

- Hosted targets with a system allocator, jemalloc or mimalloc: the README itself says to use those instead
- Smallest possible wasm modules: lol_alloc was about half Talc's size
- Allocation-heavy multithreaded code: Talc has one lock around one heap
- Programs that spend little time allocating, where the author expects the difference to be small or within noise

## How it is fast

A dlmalloc-style free-list allocator with boundary tags and binning, close to TLSF: free chunks sit in size-class bins found with bit scans, so allocation is near-constant time in practice and frees and in-place reallocations are O(1). Small minimum chunks and one usize of metadata per allocation keep overhead low, and on wasm the heap is extended with memory.grow on demand. TalcCell needs no lock for single-threaded wasm.

## What it costs

- Higher runtime memory use than dlmalloc on wasm by default, traded for speed.
- The size-reducing features disable-grow-in-place and disable-realloc-in-place give up some reallocation speed.
- Unsafe allocator internals; v5.2.0 fixed several soundness bugs, including pointer-provenance UB under Stacked Borrows.

## Problems with the evidence

- First-party, single-machine numbers with no CPU, rustc or Deno version stated.
- The lead over dlmalloc has moved between runs: 1.7x and 1.8x in the April 2025 CSV, 2.4x and 1.9x in the August 2026 CSV, and about 1.1x in the v4 README.
- A synthetic random-actions microbenchmark built with opt-level "z", which favours size over speed for every allocator alike.
- The author estimates 10-15% higher runtime memory use than the alternatives, from rough measurements, and has not rechecked it for the current default WasmGrowAndExtend handler.
- wee_alloc and linked_list_allocator are not in the WebAssembly benchmark; the native benchmarks leave linked_list_allocator out as much slower and do not include the system allocator.
- In an application-level test by the unaffiliated quickertype project (a Rust port of quicktype compiled to WebAssembly and run in a browser page on an Apple M2 Max, in the project's 2026 benchmark notes), switching the global allocator from the default dlmalloc to talc 5.1 changed run times by nothing measurable (2.40 vs 2.50 ms, 24.9 vs 24.8, 239 vs 239 and 148 vs 148 ms on four inputs) and the module size by 0.01 MB, so it was not adopted; this is a whole program rather than an allocator microbenchmark.

## Evidence

<details>
<summary>22 quotes from the sources, checked 2026-12-10</summary>

> Talc is also a drop-in replacement for the default Rust WebAssembly allocator, DLmalloc.
>
> — [github.com/SFBdragon/talc/blob/46d30ea3939f2e0133fde32ad1b21c1b3914…](https://github.com/SFBdragon/talc/blob/46d30ea3939f2e0133fde32ad1b21c1b39142548/talc/README_WASM.md)

> Talc is much faster than DLmalloc and much smaller.
>
> — [github.com/SFBdragon/talc/blob/46d30ea3939f2e0133fde32ad1b21c1b3914…](https://github.com/SFBdragon/talc/blob/46d30ea3939f2e0133fde32ad1b21c1b39142548/talc/README_WASM.md)

> Talc (Dynamic),Talc (Dynamic disable-grow-in-place),Talc (Dynamic disable-realloc-in-place),Talc (Arena),Talc (Arena disable-grow-in-place),Talc (Arena disable-realloc-in-place),RLSF (Normal),RLSF (Small),DLMalloc,lol_alloc
>
> — [github.com/SFBdragon/talc/blob/46d30ea3939f2e0133fde32ad1b21c1b3914…](https://github.com/SFBdragon/talc/blob/46d30ea3939f2e0133fde32ad1b21c1b39142548/results/wasm-perf.csv)

> 28.24 12.23, 23.47 11.75, 28.21 10.37, 29.00 12.91, 28.59 12.41, 29.21 10.36, 19.52 9.61, 14.70 8.33, 11.91 6.35, 4.07 3.05
>
> — [github.com/SFBdragon/talc/blob/46d30ea3939f2e0133fde32ad1b21c1b3914…](https://github.com/SFBdragon/talc/blob/46d30ea3939f2e0133fde32ad1b21c1b39142548/results/wasm-perf.csv)

> plt.xlabel('Average Actions per Microsecond')
>
> — [github.com/SFBdragon/talc/blob/46d30ea3939f2e0133fde32ad1b21c1b3914…](https://github.com/SFBdragon/talc/blob/46d30ea3939f2e0133fde32ad1b21c1b39142548/justfile)

> plt.legend(["Alloc + Dealloc", "Alloc + Dealloc + Realloc"])
>
> — [github.com/SFBdragon/talc/blob/46d30ea3939f2e0133fde32ad1b21c1b3914…](https://github.com/SFBdragon/talc/blob/46d30ea3939f2e0133fde32ad1b21c1b39142548/justfile)

> No Allocator,Talc (Dynamic),Talc (Dynamic disable-grow-in-place),Talc (Dynamic disable-realloc-in-place),Talc (Arena),Talc (Arena disable-grow-in-place),Talc (Arena disable-realloc-in-place),RLSF (Normal),RLSF (Small - no realloc-in-place),DLMalloc,lol_alloc
>
> — [github.com/SFBdragon/talc/blob/46d30ea3939f2e0133fde32ad1b21c1b3914…](https://github.com/SFBdragon/talc/blob/46d30ea3939f2e0133fde32ad1b21c1b39142548/results/wasm-size.csv)

> 337,1625,1506,1415,1667,1548,1457,2259,1345,5539,858
>
> — [github.com/SFBdragon/talc/blob/46d30ea3939f2e0133fde32ad1b21c1b3914…](https://github.com/SFBdragon/talc/blob/46d30ea3939f2e0133fde32ad1b21c1b39142548/results/wasm-size.csv)

> dlmalloc = [] # dummy feature for wasm-perf.sh
>
> — [github.com/SFBdragon/talc/blob/46d30ea3939f2e0133fde32ad1b21c1b3914…](https://github.com/SFBdragon/talc/blob/46d30ea3939f2e0133fde32ad1b21c1b39142548/wasm-perf/Cargo.toml)

> [profile.release.package.wasm-perf] opt-level = "z" codegen-units = 1
>
> — [github.com/SFBdragon/talc/blob/46d30ea3939f2e0133fde32ad1b21c1b3914…](https://github.com/SFBdragon/talc/blob/46d30ea3939f2e0133fde32ad1b21c1b39142548/Cargo.toml)

> const ACTIONS: usize = 100000; const ITERATIONS: usize = 100;
>
> — [github.com/SFBdragon/talc/blob/46d30ea3939f2e0133fde32ad1b21c1b3914…](https://github.com/SFBdragon/talc/blob/46d30ea3939f2e0133fde32ad1b21c1b39142548/wasm-perf/src/lib.rs)

> Expect a 10%-15% higher runtime memory usage, though I've only taken rough measurements.
>
> — [github.com/SFBdragon/talc/blob/46d30ea3939f2e0133fde32ad1b21c1b3914…](https://github.com/SFBdragon/talc/blob/46d30ea3939f2e0133fde32ad1b21c1b39142548/BENCHMARKS_WASM.md)

> You'll probably find the difference small or within noise, depending on the program, if only a small fraction of its runtime is spent allocating.
>
> — [github.com/SFBdragon/talc/blob/46d30ea3939f2e0133fde32ad1b21c1b3914…](https://github.com/SFBdragon/talc/blob/46d30ea3939f2e0133fde32ad1b21c1b39142548/BENCHMARKS.md)

> If you're on a mature hosted system, especially one that `jemalloc` or `mimalloc` supports, consider those instead.
>
> — [github.com/SFBdragon/talc/blob/46d30ea3939f2e0133fde32ad1b21c1b3914…](https://github.com/SFBdragon/talc/blob/46d30ea3939f2e0133fde32ad1b21c1b39142548/README.md)

> 21.26 17.74, 21.06 17.00, 21.14 14.88, 21.25 17.95, 21.35 17.09, 21.34 14.98, 17.04 14.10, 17.24 12.42, 12.33 9.66, 6.00 5.00
>
> — [github.com/SFBdragon/talc/blob/8ed60c3d58143eca0c07d4009a8d586cf411…](https://github.com/SFBdragon/talc/blob/8ed60c3d58143eca0c07d4009a8d586cf411016b/results/wasm-perf.csv)

> | **talc** | 6.7|
>
> — [github.com/SFBdragon/talc/blob/89b036fd3c655ea046c25c5a57c4ddf6ef4e…](https://github.com/SFBdragon/talc/blob/89b036fd3c655ea046c25c5a57c4ddf6ef4e9a70/talc/README_WASM.md)

> | dlmalloc (default) | 5.9 |
>
> — [github.com/SFBdragon/talc/blob/89b036fd3c655ea046c25c5a57c4ddf6ef4e…](https://github.com/SFBdragon/talc/blob/89b036fd3c655ea046c25c5a57c4ddf6ef4e9a70/talc/README_WASM.md)

> | baseline (dlmalloc, opt-level 3) | 2.50 | 24.8 | 239 | 148 | 5.11 MB (1.88) |
>
> — [github.com/EloB/quickertype/blob/9bc6282c34e8787a09319a829362ed8d7d…](https://github.com/EloB/quickertype/blob/9bc6282c34e8787a09319a829362ed8d7dd08a50/docs/BENCHMARKS.md)

> | `talc` 5.1 as the global allocator | 2.40 | 24.9 | 239 | 148 | 5.10 MB (1.88) |
>
> — [github.com/EloB/quickertype/blob/9bc6282c34e8787a09319a829362ed8d7d…](https://github.com/EloB/quickertype/blob/9bc6282c34e8787a09319a829362ed8d7dd08a50/docs/BENCHMARKS.md)

> Each was compared with the same engine with `wasm-opt` in one page
>
> — [github.com/EloB/quickertype/blob/9bc6282c34e8787a09319a829362ed8d7d…](https://github.com/EloB/quickertype/blob/9bc6282c34e8787a09319a829362ed8d7dd08a50/docs/BENCHMARKS.md)

> None of them is measurably faster, so none was adopted
>
> — [github.com/EloB/quickertype/blob/9bc6282c34e8787a09319a829362ed8d7d…](https://github.com/EloB/quickertype/blob/9bc6282c34e8787a09319a829362ed8d7dd08a50/docs/BENCHMARKS.md)

> The machine (M2 Max) ran other agents throughout, with a load average
>
> — [github.com/EloB/quickertype/blob/9bc6282c34e8787a09319a829362ed8d7d…](https://github.com/EloB/quickertype/blob/9bc6282c34e8787a09319a829362ed8d7dd08a50/docs/BENCHMARKS.md)

</details>
