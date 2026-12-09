# uuid7-rs (UUID v7 generator for Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust core (PyO3) with a Python API` · `Unlicense` · 🟢 active

> UUID v7 generation for Python in Rust; 26-44x faster than stdlib uuid.uuid7() with its own UUID type, but 3.6-5.4x when returning uuid.UUID, level with fastuuid7.

| | |
|---|---|
| **Beats** | uuid.uuid7() in the Python 3.14 standard library; also uuid-utils, fastuuid, fastuuid7 and pure-Python packages |
| **Claimed result** | N = 500_000 calls, seconds (slowdown vs fastest), Python 3.14.10. Default APIs, Linux: uuid7_rs 0.0272 (x1.00), fastuuid 0.0667 (x2.45), uuid_utils 0.0968 (x3.55), stdlib uuid 0.7204 (x26.46); macOS: uuid7_rs 0.0354, stdlib 1.1859 (x33.47); Windows: uuid7_rs 0.0202, stdlib 0.8928 (x44.18). Returning uuid.UUID, Linux: uuid7_rs.compat 0.1944 (x1.00), fastuuid7 0.2036 (x1.05), stdlib 0.7021 (x3.61); macOS: fastuuid7 0.2030 (x1.00), uuid7_rs.compat 0.2311 (x1.14), stdlib 1.0878 (x5.36) |
| **Workload** | Call each library's uuid7() 500,000 times in a loop and time the total with time.perf_counter; a second run uses only APIs that return uuid.UUID instances. |
| **Metric** | time |
| **Hardware** | AMD EPYC 9V74 (Linux runner); Apple M1 virtual machine (macOS runner); AMD EPYC 7763 (Windows runner) |
| **OS** | Linux 7.0.0-1020-azure; macOS (Darwin 25.6.0); Windows Server 2025 |
| **Toolchain** | Python 3.14.10; uuid7_rs 0.1.0, fastuuid 0.14.0, fastuuid7 0.6.1, uuid_utils 1.3.0 |
| **Measured** | 2026-12-08 |
| **Last commit** | 2026-10-31 |
| **Platforms** | CPython wheels for Linux, macOS and Windows |
| **Install** | pip install uuid7-rs |
| **Links** | [repository](https://github.com/lava-sh/uuid7-rs) · [documentation](https://pypi.org/project/uuid7-rs/) · [benchmark](https://github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee556ac72d/uuid7-rs/ubuntu-uuid7.svg) |

## Verdict

In the project's daily benchmark on Python 3.14.10, uuid7_rs.uuid7() is the fastest generator on all three platforms: 0.0272 s for 500,000 UUIDs on Linux against 0.7204 s for the standard library (26.46x), and at least 2.45x ahead of fastuuid, fastuuid7 and uuid-utils. That default API returns the package's own UUID class, though. With the stdlib-compatible API that returns uuid.UUID objects, the gain over the standard library falls to 3.61x on Linux (3.91-5.36x elsewhere), and fastuuid7's Python implementation is level with it or slightly faster (1.05x behind on Linux, 1.10-1.14x ahead on Windows and macOS), so in that mode the Rust core isn't what makes it fast.

**Why tier A:** First-party, but the benchmark script is in the repository and each chart states the Python version, OS and CPU plus every library's version; results are regenerated daily in a public repository.

## Use it when

- Generating UUID v7 keys at high rates (bulk inserts, event IDs) where you can use the package's own UUID type
- You want time-ordered UUIDs on Python versions before 3.14

## Skip it when

- Your code needs uuid.UUID instances (Django, SQLAlchemy UUID columns): the compat API is only 3.6-5.4x stdlib and no faster than fastuuid7
- You generate a few UUIDs per request, where stdlib's microseconds don't matter

## How it is fast

The default uuid7() builds the 128-bit value in Rust from the clock, a monotonic counter and a thread-local ChaCha12 generator (reseeded after fork) and returns a small native UUID object. The standard library assembles the UUID in Python, reads os.urandom on each call and constructs a uuid.UUID instance, which is also the cost that dominates the compat API.

## What it costs

- A custom UUID class by default; uuid.UUID only through uuid7_rs.compat
- Randomness from a user-space ChaCha12 generator rather than os.urandom per call

## Problems with the evidence

- First-party benchmark on CI runners; the charts are regenerated daily and the figures cited are from the 2026-12-08 commit
- The headline default-API comparison returns a different object type from the stdlib

## Evidence

<details>
<summary>20 quotes from the sources, checked 2026-12-09</summary>

> * High-performance UUID v7 generator (see [benchmarks](https://github.com/lava-sh/uuid7-rs/tree/main/benchmark))
>
> — [github.com/lava-sh/uuid7-rs/blob/cdc02ea9f72d7e80eb89d957734830279c…](https://github.com/lava-sh/uuid7-rs/blob/cdc02ea9f72d7e80eb89d957734830279cc51b09/README.md)

> In that case you can use the `uuid7-rs.compat` which comes with a performance penalty in comparison with the `uuid7-rs` default behaviour, but is still faster than the standard-library.
>
> — [github.com/lava-sh/uuid7-rs/blob/cdc02ea9f72d7e80eb89d957734830279c…](https://github.com/lava-sh/uuid7-rs/blob/cdc02ea9f72d7e80eb89d957734830279cc51b09/README.md)

> Python: 3.14.10 (Linux 7.0.0-1020-azure) | CPU: AMD EPYC 9V74 80-Core Processor
>
> — [github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee…](https://github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee556ac72d/uuid7-rs/ubuntu-uuid7.svg)

> Implementation: uuid7_rs 0.1.0; Execution Time (seconds, lower=better): 0.027226042; implementation: uuid7_rs; label: 0.0272s (x1.00)
>
> — [github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee…](https://github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee556ac72d/uuid7-rs/ubuntu-uuid7.svg)

> Implementation: fastuuid 0.14.0; Execution Time (seconds, lower=better): 0.066680592; implementation: fastuuid; label: 0.0667s (x2.45)
>
> — [github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee…](https://github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee556ac72d/uuid7-rs/ubuntu-uuid7.svg)

> Implementation: uuid_utils 1.3.0; Execution Time (seconds, lower=better): 0.096754657; implementation: uuid_utils; label: 0.0968s (x3.55)
>
> — [github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee…](https://github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee556ac72d/uuid7-rs/ubuntu-uuid7.svg)

> Implementation: uuid stdlib; Execution Time (seconds, lower=better): 0.720358222; implementation: uuid; label: 0.7204s (x26.46)
>
> — [github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee…](https://github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee556ac72d/uuid7-rs/ubuntu-uuid7.svg)

> Implementation: uuid7_rs 0.1.0; Execution Time (seconds, lower=better): 0.0354315; implementation: uuid7_rs; label: 0.0354s (x1.00)
>
> — [github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee…](https://github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee556ac72d/uuid7-rs/macos-uuid7.svg)

> Implementation: uuid stdlib; Execution Time (seconds, lower=better): 1.185890041; implementation: uuid; label: 1.1859s (x33.47)
>
> — [github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee…](https://github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee556ac72d/uuid7-rs/macos-uuid7.svg)

> Implementation: uuid7_rs 0.1.0; Execution Time (seconds, lower=better): 0.0202072; implementation: uuid7_rs; label: 0.0202s (x1.00)
>
> — [github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee…](https://github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee556ac72d/uuid7-rs/windows-uuid7.svg)

> Implementation: uuid stdlib; Execution Time (seconds, lower=better): 0.8928428; implementation: uuid; label: 0.8928s (x44.18)
>
> — [github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee…](https://github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee556ac72d/uuid7-rs/windows-uuid7.svg)

> Python: 3.14.10 (Windows 2025Server) | CPU: AMD EPYC 7763 64-Core Processor
>
> — [github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee…](https://github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee556ac72d/uuid7-rs/windows-uuid7.svg)

> Implementation: uuid7_rs.compat 0.1.0; Execution Time (seconds, lower=better): 0.194375841; implementation: uuid7_rs.compat; label: 0.1944s (x1.00)
>
> — [github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee…](https://github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee556ac72d/uuid7-rs/ubuntu-uuid7-compact.svg)

> Implementation: fastuuid7 0.6.1; Execution Time (seconds, lower=better): 0.203587315; implementation: fastuuid7; label: 0.2036s (x1.05)
>
> — [github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee…](https://github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee556ac72d/uuid7-rs/ubuntu-uuid7-compact.svg)

> Implementation: uuid stdlib; Execution Time (seconds, lower=better): 0.702063052; implementation: uuid; label: 0.7021s (x3.61)
>
> — [github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee…](https://github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee556ac72d/uuid7-rs/ubuntu-uuid7-compact.svg)

> Implementation: fastuuid7 0.6.1; Execution Time (seconds, lower=better): 0.203027625; implementation: fastuuid7; label: 0.2030s (x1.00)
>
> — [github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee…](https://github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee556ac72d/uuid7-rs/macos-uuid7-compact.svg)

> Implementation: uuid7_rs.compat 0.1.0; Execution Time (seconds, lower=better): 0.231053375; implementation: uuid7_rs.compat; label: 0.2311s (x1.14)
>
> — [github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee…](https://github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee556ac72d/uuid7-rs/macos-uuid7-compact.svg)

> Implementation: uuid stdlib; Execution Time (seconds, lower=better): 1.08784775; implementation: uuid; label: 1.0878s (x5.36)
>
> — [github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee…](https://github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee556ac72d/uuid7-rs/macos-uuid7-compact.svg)

> N = 500_000
>
> — [github.com/lava-sh/uuid7-rs/blob/cdc02ea9f72d7e80eb89d957734830279c…](https://github.com/lava-sh/uuid7-rs/blob/cdc02ea9f72d7e80eb89d957734830279cc51b09/benchmark/run.py)

> "fastuuid7": (uuidv7._uuid7_python, "fastuuid7"),
>
> — [github.com/lava-sh/uuid7-rs/blob/cdc02ea9f72d7e80eb89d957734830279c…](https://github.com/lava-sh/uuid7-rs/blob/cdc02ea9f72d7e80eb89d957734830279cc51b09/benchmark/run.py)

</details>
