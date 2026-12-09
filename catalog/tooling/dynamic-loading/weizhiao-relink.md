# Relink (elf_loader, ELF loader and runtime linker)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Dynamic loading](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT/Apache-2.0` · 🟢 active

> ELF loader and runtime linker in Rust for plugins and JITs; loads common shared libraries 6-33% faster than dlopen through libloading and finds symbols in about a third of the time.

| | |
|---|---|
| **Beats** | glibc 2.43's dynamic loader through libloading 0.9.0 (dlopen with RTLD_NOW \| RTLD_LOCAL, dlsym) |
| **Claimed result** | Load (map, relocate, run constructors) vs libloading: 6–33% less time in 9 of 10 libraries, PCRE2 about 0.3% slower; symbol-hit lookup about one-third of libloading's time. With ThpPolicy::Collapse, execution of the loaded code was 4.49% faster for Clang (482.7 to 461.0 ms) and 2.35% for LLVM (827.8 to 808.3 ms), with about 99.95% fewer instruction TLB misses. |
| **Workload** | Loading and unloading 10 system shared libraries (zlib, LZ4, Zstd, Expat, PCRE2, SQLite, libpng, FreeType, GMP, MPFR) with a warm file cache, one symbol hit or miss per iteration; and libclang/libLLVM 21.1.8 parsing or compiling simdjson 3.12.3 after loading |
| **Metric** | time (Criterion mean, µs per load, ns per lookup, ms per workload) |
| **Hardware** | AMD Ryzen 9 7945HX, pinned to CPU 2 |
| **OS** | Linux 7.0.11 x86_64, glibc 2.43 |
| **Toolchain** | Rust 1.96.0, cargo bench (release), commit e5a5b92 |
| **Measured** | 2026-11-07 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Linux and no_std targets with replaceable mmap backends; x86_64, AArch64 and others; MSRV 1.93 |
| **Install** | cargo add elf_loader |
| **Links** | [repository](https://github.com/weizhiao/Relink) · [documentation](https://docs.rs/elf_loader) · [benchmark](https://github.com/weizhiao/Relink/blob/a3be8b71e214f75c66ad48ccdc1036647235e988/README.md) |

## Verdict

Against libloading on glibc, Relink loaded 9 of 10 common system libraries in 6-33% less time (PCRE2 0.3% slower) and resolved symbol hits in about a third of the time. The huge-page option gave a smaller 2-4% execution win on Clang and LLVM. Modest, measured gains rather than order-of-magnitude ones.

**Why tier A:** Criterion benchmarks and the ci/bench.sh script are in the repository, with commit, CPU, kernel, glibc and rustc versions, CPU pinning and sample counts stated. First-party; per-library load times are published only as charts, the prose gives percentages.

## Use it when

- You load and unload many plugins or JIT-produced objects and dlopen/dlsym time shows up in profiles
- You need control over symbol resolution, memory layout or loading in a custom runtime, kernel or no_std environment

## Skip it when

- You load a handful of libraries once at start-up; savings are microseconds per library
- You rely on glibc-specific loader behaviour such as global symbol interposition or LD_PRELOAD, which a separate loader does not reproduce

## How it is fast

Resolves and relocates in user space with its own symbol scopes, searching only the root library's exports rather than glibc's global lookup scope, and skips the locking and bookkeeping dlopen does for the whole process; optionally backs code with transparent huge pages to cut instruction-TLB misses.

## What it costs

- A second loader alongside glibc's: libraries it loads are managed through Relink's own context rather than the process-wide dlopen state
- TLS goes through a resolver you configure, and object-file TLS relocations are currently unsupported

## Problems with the evidence

- Lookup comparison is not like for like: Relink searches only root exports while dlsym may also search dependencies, and libloading misses build an error value
- Warm file cache; context creation, destruction and host imports are outside the timed region
- The THP gains need ThpPolicy::Collapse, which is not the default, and cost extra memory (root-library RSS rose from 21.0 to 26.8 MiB for Clang)
- Per-library load times are in SVG charts only; one machine and one glibc version

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-08</summary>

> Across the 10 system libraries in this run, Relink used **6–33% less load time in 9 libraries**, with PCRE2 about 0.3% slower, compared with `libloading` 0.9.0 (glibc). Symbol-hit time was **about one-third** of `libloading` across all 10 libraries.
>
> — [github.com/weizhiao/Relink/blob/a3be8b71e214f75c66ad48ccdc103664723…](https://github.com/weizhiao/Relink/blob/a3be8b71e214f75c66ad48ccdc1036647235e988/README.md)

> Compared with `libloading` (glibc), Relink with `ThpPolicy::Collapse` reduced mean execution time by **4.49% for Clang** (482.7 to 461.0 ms) and **2.35% for LLVM** (827.8 to 808.3 ms). Both workloads also recorded about **99.95% fewer instruction TLB misses**.
>
> — [github.com/weizhiao/Relink/blob/a3be8b71e214f75c66ad48ccdc103664723…](https://github.com/weizhiao/Relink/blob/a3be8b71e214f75c66ad48ccdc1036647235e988/README.md)

> Tested on 2026-11-07 at `e5a5b92`: Ryzen 9 7945HX, Linux 7.0.11 x86_64, glibc 2.43 and Rust 1.96.0; pinned to CPU 2 with a warm file cache.
>
> — [github.com/weizhiao/Relink/blob/a3be8b71e214f75c66ad48ccdc103664723…](https://github.com/weizhiao/Relink/blob/a3be8b71e214f75c66ad48ccdc1036647235e988/README.md)

> Symbol lookup compares public APIs: Relink searches root exports, while `dlsym` may also search dependencies. Misses include each API's error handling.
>
> — [github.com/weizhiao/Relink/blob/a3be8b71e214f75c66ad48ccdc103664723…](https://github.com/weizhiao/Relink/blob/a3be8b71e214f75c66ad48ccdc1036647235e988/README.md)

> The fixed suite compares Relink with `libloading` (`RTLD_NOW | RTLD_LOCAL`).
>
> — [github.com/weizhiao/Relink/blob/a3be8b71e214f75c66ad48ccdc103664723…](https://github.com/weizhiao/Relink/blob/a3be8b71e214f75c66ad48ccdc1036647235e988/benches/README.md)

> In the timing runs, root-library RSS increased from 21.0 to 26.8 MiB and from 62.6 to 80.9 MiB, respectively
>
> — [github.com/weizhiao/Relink/blob/a3be8b71e214f75c66ad48ccdc103664723…](https://github.com/weizhiao/Relink/blob/a3be8b71e214f75c66ad48ccdc1036647235e988/benches/README.md)

> Libclang/libLLVM 21.1.8 process simdjson 3.12.3.
>
> — [github.com/weizhiao/Relink/blob/a3be8b71e214f75c66ad48ccdc103664723…](https://github.com/weizhiao/Relink/blob/a3be8b71e214f75c66ad48ccdc1036647235e988/benches/README.md)

</details>
