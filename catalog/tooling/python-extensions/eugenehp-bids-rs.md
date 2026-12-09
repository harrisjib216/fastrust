# bids-rs (Rust BIDS neuroimaging dataset indexing and EEG reading with Python bindings, against PyBIDS and MNE-Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust workspace with PyO3 Python bindings (pybids-rs)` · `GPL-3.0-or-later` · 🟢 active

> Rust BIDS toolkit with a PyBIDS-compatible shim that indexes datasets about 5x faster; its 40,000x query and 19x EEG figures come from caching and a preload-everything MNE baseline.

| | |
|---|---|
| **Beats** | PyBIDS (BIDSLayout over SQLAlchemy and SQLite) for dataset indexing and queries; MNE-Python 1.13 for EDF, BDF and BrainVision reads |
| **Claimed result** | PyBIDS, median over 19 datasets: indexing a dataset 4.9×, get() to BIDSFile objects 6.9×, entity parsing 10×, file queries 23–59×, get_metadata 84×, filtered queries 3,950×, entity queries 40,000–90,000×. Summary: layout indexing in-process 2.1–9.5×, via CLI 1.0–3.3×; EEG data reading vs MNE-Python 2.0–4.2×; EEG selective read 13.3–18.8×; NIfTI header parsing 7.3–12.6× |
| **Workload** | Indexing and querying the 19 bids-examples datasets through a PyBIDS-compatible shim in the same Python harness; reading synthetic EDF/BDF/BrainVision files of 32-128 channels; NIfTI header parsing and Butterworth filter design |
| **Metric** | best of 3 runs per operation, median speedup across datasets; best of 3 for EEG reads |
| **Hardware** | Apple M-series (model not stated) |
| **OS** | macOS (implied) |
| **Toolchain** | MNE-Python 1.13; PyBIDS version not stated |
| **Last commit** | 2026-12-08 |
| **Platforms** | Rust crates; Python bindings built from source with maturin |
| **Install** | cargo add bids; for Python, maturin develop --release in crates/pybids-rs |
| **Links** | [repository](https://github.com/eugenehp/bids-rs) · [documentation](https://docs.rs/bids) · [benchmark](https://github.com/eugenehp/bids-rs/blob/45306ad7fa0a34bd213ecd741380de3cb6b8f34b/README.md) |

## Verdict

The in-process PyBIDS comparison is careful (results checked equal on 19 bids-examples datasets), but its honest floor is indexing at a 4.9x median; the 40,000-90,000x query figures come from answering get_subjects and similar calls out of a cached in-memory snapshot where PyBIDS runs SQL each call. The older summary script behind the EEG and 'overall' figures fills in Rust query times from hard-coded 'golden' ratios instead of measuring them, and its 13-19x selective EEG read compares MNE loading the whole file with preload=True against Rust reading only two channels. Only ratios and charts are published, on an unspecified Apple M-series machine.

**Why tier D:** First-party, ratios and charts only (no absolute times), 'Apple M-series' as the only hardware detail; part of the summary is computed from hard-coded ratios rather than measured.

## Use it when

- You index many BIDS datasets from Python and PyBIDS layout construction is the bottleneck
- You issue many entity or file queries against one layout in a loop

## Skip it when

- You read EEG with MNE and can already use preload=False with picks or crop, which avoids reading unneeded channels
- You need PyBIDS's full API surface and a pip-installable wheel

## How it is fast

The layout walks the tree once into a Rust in-memory index (persisted as JSON) with cached compiled regexes for entity parsing, so repeated queries are lookups in that snapshot instead of SQLAlchemy queries building Python objects; EEG readers decode channel-major straight into arrays and can read only the requested channels or window.

## What it costs

- GPL-3.0-or-later, unlike PyBIDS's MIT licence
- Early (0.0.x) and Python bindings must be built from source

## Problems with the evidence

- Query speedups compare cached snapshot lookups with per-call SQL; indexing (4.9x median) is the like-for-like floor, as the README itself says
- tests/run_benchmarks.py derives Rust query times from hard-coded ratios ('golden_speedups') rather than timing them
- EEG reads time a separate Rust binary against MNE through Python, and the selective-read baseline preloads the whole file
- No absolute times, CPU model or PyBIDS version published

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> | Entity queries (`get_subjects`, `get_tasks`, …) | **40,000–90,000×** | | Filtered file queries (`get(subject=…)`) | **3,950×** | | Metadata access (`get_metadata`) | **84×** | | File queries (`get(suffix=…)`, `get(return_type="filename")`) | **23–59×** | | Entity parsing (`parse_file_entities`) | **10×** | | `get()` → `BIDSFile` objects | **6.9×** | | Indexing a dataset (`BIDSLayout(…)`) | **4.9…
>
> — [github.com/eugenehp/bids-rs/blob/45306ad7fa0a34bd213ecd741380de3cb6…](https://github.com/eugenehp/bids-rs/blob/45306ad7fa0a34bd213ecd741380de3cb6b8f34b/README.md)

> Query speedups are large because `bids-rs` answers them from an in-memory snapshot of the index rather than through SQL and Python objects; indexing is the honest floor
>
> — [github.com/eugenehp/bids-rs/blob/45306ad7fa0a34bd213ecd741380de3cb6…](https://github.com/eugenehp/bids-rs/blob/45306ad7fa0a34bd213ecd741380de3cb6b8f34b/README.md)

> | Layout indexing (in-process) | 5× | 2.1–9.5× | | Layout indexing (CLI, incl. startup) | 1–3× | 1.0–3.3× |
>
> — [github.com/eugenehp/bids-rs/blob/45306ad7fa0a34bd213ecd741380de3cb6…](https://github.com/eugenehp/bids-rs/blob/45306ad7fa0a34bd213ecd741380de3cb6b8f34b/README.md)

> | EEG data reading | 2–4× | 2.0–4.2× | | EEG selective read | 13–19× | 13.3–18.8× | | NIfTI header parsing | 7–13× | 7.3–12.6× |
>
> — [github.com/eugenehp/bids-rs/blob/45306ad7fa0a34bd213ecd741380de3cb6…](https://github.com/eugenehp/bids-rs/blob/45306ad7fa0a34bd213ecd741380de3cb6b8f34b/README.md)

> > Benchmarks run on Apple M-series. Results vary by hardware.
>
> — [github.com/eugenehp/bids-rs/blob/45306ad7fa0a34bd213ecd741380de3cb6…](https://github.com/eugenehp/bids-rs/blob/45306ad7fa0a34bd213ecd741380de3cb6b8f34b/README.md)

> than MNE-Python 1.13 for full reads
>
> — [github.com/eugenehp/bids-rs/blob/45306ad7fa0a34bd213ecd741380de3cb6…](https://github.com/eugenehp/bids-rs/blob/45306ad7fa0a34bd213ecd741380de3cb6b8f34b/README.md)

>             # Use golden data ratios for pure query speed (from in-process benchmarks).
>
> — [github.com/eugenehp/bids-rs/blob/45306ad7fa0a34bd213ecd741380de3cb6…](https://github.com/eugenehp/bids-rs/blob/45306ad7fa0a34bd213ecd741380de3cb6b8f34b/tests/run_benchmarks.py)

>     def mne_sel():         raw = mne.io.read_raw_edf(edf_path, preload=True, verbose=False)         raw.get_data(picks=["EEG1", "EEG32"])
>
> — [github.com/eugenehp/bids-rs/blob/45306ad7fa0a34bd213ecd741380de3cb6…](https://github.com/eugenehp/bids-rs/blob/45306ad7fa0a34bd213ecd741380de3cb6b8f34b/tests/run_benchmarks.py)

</details>
