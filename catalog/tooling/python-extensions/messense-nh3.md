# nh3 (HTML sanitizer for Python, ammonia bindings)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust core (ammonia and html5ever, through PyO3) with a Python API` · `MIT` · 🟢 active

> Python bindings to the Rust ammonia HTML sanitizer; about 20x faster than bleach on one page in its README.

| | |
|---|---|
| **Beats** | bleach, the pure-Python HTML sanitizer built on html5lib (deprecated in January 2023); version not stated |
| **Claimed result** | README: about 20 times faster than bleach; bleach.clean 2.85 ms vs nh3.clean 138 µs per call on the google.com home page, 20.7x (ratio derived from page data) |
| **Workload** | Sanitize the HTML of the google.com home page (fetched with requests) with each library's default clean(), timed with IPython's %timeit. |
| **Metric** | latency |
| **Hardware** | MacBook Air (M2, 2022) |
| **OS** | macOS |
| **Toolchain** | Python 3.11.0 (Clang 14 build); nh3 and bleach versions not stated (the README section dates from January 2023) |
| **Measured** | 2023-01-28 |
| **Last commit** | 2026-11-17 |
| **Platforms** | Prebuilt wheels for Linux, macOS and Windows (abi3) |
| **Install** | pip install nh3 |
| **Links** | [repository](https://github.com/messense/nh3) · [documentation](https://nh3.readthedocs.io/) · [benchmark](https://github.com/messense/nh3/blob/6b5063d3e715f7c5d547affa86c9ff63f1932e6f/README.md) |

## Verdict

nh3's README says it is about 20 times faster than bleach and shows the measurement: cleaning the google.com home page took 2.85 ms with bleach and 138 µs with nh3, a 20.7x gap (derived from page data). The comparison is a single IPython session on one page from 2023, but the size of the gap is what you would expect from replacing an html5lib-based sanitizer with a compiled one.

**Why tier B:** Besides nh3's own README timing, a 2026 pyperf benchmark published by turbohtml (a competitor of both libraries), with Python version and machine stated, measured nh3 about 22-28x faster than bleach on realistic user content; library versions are not given on the page.

## Use it when

- You sanitize user-supplied HTML on a request path and still use bleach, which is deprecated
- You sanitize large volumes of HTML in batch jobs

## Skip it when

- You depend on bleach-specific behavior such as its linkify filter or custom tree-walker filters, which nh3 does not reproduce
- You need a different HTML policy model than ammonia's allow-lists of tags, attributes and URL schemes

## How it is fast

Sanitizing is done by ammonia, which parses with html5ever (a spec-compliant HTML parser in Rust), filters the tree against an allow-list and serializes it, all without creating Python objects. bleach builds its tree with html5lib, a parser written in pure Python.

## What it costs

- The API and defaults differ from bleach's, so allowed tags and attributes need to be re-specified when migrating
- A compiled dependency instead of a pure-Python one

## Problems with the evidence

- A single %timeit run from January 2023 on one page whose HTML is not pinned; the nh3 and bleach versions are not given
- The README figure itself is first-party
- bleach was deprecated in January 2023, so the comparison is against a library many projects are leaving anyway
- Independently, the turbohtml project (a C-based Python HTML library by tox-dev that competes with both nh3 and bleach) measured sanitizing with pyperf on CPython 3.14.6 on an Apple M4 in 2026: nh3 took 5.22 µs vs bleach's 147 µs on a short comment and 135 µs vs 2.97 ms on a 4 KiB post, about 28x and 22x (derived from page data), in line with nh3's 20x; turbohtml itself was faster than nh3 on both, and its documentation page is unversioned.

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-10</summary>

> A quick benchmark showing that nh3 is about 20 times faster than the deprecated [bleach](https://pypi.org/project/bleach/) package. Measured on a MacBook Air (M2, 2022).
>
> — [github.com/messense/nh3/blob/6b5063d3e715f7c5d547affa86c9ff63f1932e…](https://github.com/messense/nh3/blob/6b5063d3e715f7c5d547affa86c9ff63f1932e6f/README.md)

> Python 3.11.0 (main, Oct 25 2022, 16:25:24) [Clang 14.0.0 (clang-1400.0.29.102)]
>
> — [github.com/messense/nh3/blob/6b5063d3e715f7c5d547affa86c9ff63f1932e…](https://github.com/messense/nh3/blob/6b5063d3e715f7c5d547affa86c9ff63f1932e6f/README.md)

> In [4]: html = requests.get("https://www.google.com").text
>
> — [github.com/messense/nh3/blob/6b5063d3e715f7c5d547affa86c9ff63f1932e…](https://github.com/messense/nh3/blob/6b5063d3e715f7c5d547affa86c9ff63f1932e6f/README.md)

> In [5]: %timeit bleach.clean(html) 2.85 ms ± 22.8 µs per loop (mean ± std. dev. of 7 runs, 100 loops each)
>
> — [github.com/messense/nh3/blob/6b5063d3e715f7c5d547affa86c9ff63f1932e…](https://github.com/messense/nh3/blob/6b5063d3e715f7c5d547affa86c9ff63f1932e6f/README.md)

> In [6]: %timeit nh3.clean(html) 138 µs ± 860 ns per loop (mean ± std. dev. of 7 runs, 10,000 loops each)
>
> — [github.com/messense/nh3/blob/6b5063d3e715f7c5d547affa86c9ff63f1932e…](https://github.com/messense/nh3/blob/6b5063d3e715f7c5d547affa86c9ff63f1932e6f/README.md)

> ammonia = "4.1.4"
>
> — [github.com/messense/nh3/blob/6b5063d3e715f7c5d547affa86c9ff63f1932e…](https://github.com/messense/nh3/blob/6b5063d3e715f7c5d547affa86c9ff63f1932e6f/Cargo.toml)

> Every number here comes from pyperf on CPython 3.14.6 (a release build) on an Apple M4 running macOS 26.
>
> — [turbohtml.readthedocs.io/en/stable/development/performance.html](https://turbohtml.readthedocs.io/en/stable/development/performance.html)

> nh3 (the Rust ammonia binding), bleach (its end-of-life predecessor, on html5lib)
>
> — [turbohtml.readthedocs.io/en/stable/development/performance.html](https://turbohtml.readthedocs.io/en/stable/development/performance.html)

> comment 3.35 µs 5.22 µs (1.6x ±7%) 32.9 µs (9.9x ±20%) 59.3 µs (17.8x ±8%) 147 µs (43.8x ±15%)
>
> — [turbohtml.readthedocs.io/en/stable/development/performance.html](https://turbohtml.readthedocs.io/en/stable/development/performance.html)

> post 4 KiB 44.4 µs 135 µs (3.1x ±6%) 532 µs (12.0x ±5%) 3.8 ms (85.7x ±7%) 2.97 ms (66.9x ±5%)
>
> — [turbohtml.readthedocs.io/en/stable/development/performance.html](https://turbohtml.readthedocs.io/en/stable/development/performance.html)

</details>
