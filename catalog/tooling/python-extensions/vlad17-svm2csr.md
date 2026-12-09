# svm2csr (parallel SVMlight loader for Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (pyo3 Python extension)` · `Apache-2.0` · 🔴 abandoned

> Parallel Rust loader for SVMlight files into SciPy CSR; about 10x faster than scikit-learn on 8 cores in 2021, but only built for Python 3.6-3.9.

| | |
|---|---|
| **Beats** | scikit-learn's sklearn.datasets.load_svmlight_file (single-threaded Cython parser); svmlight-loader alongside |
| **Claimed result** | kdda training set (2.5GB svmlight text), mean of 7 runs: svm2csr 11.4 s vs sklearn load_svmlight_file 1min 56s and svmlight-loader 1min 52s, on an 8-core laptop; about 10x (ratios derived from page data) |
| **Workload** | Load the kdda training set (2.5 GB SVMlight text, from the LIBSVM datasets page) into a SciPy CSR matrix and label vector |
| **Metric** | Wall-clock load time (IPython %timeit, 7 runs) |
| **Hardware** | 8-core laptop (model not stated) |
| **Measured** | 2021-01 |
| **Last commit** | 2021-02-18 |
| **Platforms** | Prebuilt wheels for CPython 3.6-3.9 on manylinux2010 x86_64; elsewhere built from source with Rust |
| **Install** | pip install svm2csr |
| **Links** | [repository](https://github.com/vlad17/svm2csr) · [documentation](https://pypi.org/project/svm2csr/) · [benchmark](https://github.com/vlad17/svm2csr/blob/0c960415ecddb7ca83cd61c4500a8538a861222f/README.md) |

## Verdict

On the author's 8-core laptop svm2csr loaded the 2.5 GB kdda file in 11.4 s against 1 min 56 s for scikit-learn and 1 min 52 s for svmlight-loader, about 10x (derived from page data). The gain comes from parsing byte chunks on all cores, so it shrinks on fewer cores. The project stopped in February 2021: PyPI has wheels only for CPython 3.6 to 3.9 on manylinux x86_64, all end-of-life, so on a current Python it has to be built from a 2021 pyo3 0.13 source tree.

**Why tier C:** First-party %timeit runs (7 runs each) with the dataset named; the machine is only "my 8-core laptop", with no OS, Python, scikit-learn or rustc versions.

## Use it when

- You repeatedly load multi-gigabyte SVMlight files on a many-core machine
- You can build the extension yourself or pin an old Python

## Skip it when

- You are on Python 3.10 or later and cannot build a 2021 pyo3 0.13 crate
- Your files use comments, qid ranking fields, multilabel lines, compression or streams, which it does not support
- You need float32 output or the n_features argument

## How it is fast

The file is split into byte blocks aligned to line boundaries and parsed in parallel with rayon, using memchr to find delimiters, then the per-chunk arrays are stitched into one CSR matrix. scikit-learn parses the file serially in Cython.

## What it costs

- Doubles only; several SVMlight features unsupported
- Missing feature values default to 1.0 (Vowpal Wabbit style), unlike SVMlight

## Problems with the evidence

- One run set on an unnamed 8-core laptop in January 2021; never re-measured against newer scikit-learn
- The speedup comes from parallelism; scikit-learn is single-threaded, so the ratio depends on core count
- Wheels exist only for CPython 3.6 to 3.9 on manylinux x86_64

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> loads by using a parallel Rust extension which chunks files into byte blocks, then seeks to different blocks to parse in parallel.
>
> — [github.com/vlad17/svm2csr/blob/0c960415ecddb7ca83cd61c4500a8538a861…](https://github.com/vlad17/svm2csr/blob/0c960415ecddb7ca83cd61c4500a8538a861222f/README.md)

> # benchmark dataset is kdda training set, 2.5GB flat text
>
> — [github.com/vlad17/svm2csr/blob/0c960415ecddb7ca83cd61c4500a8538a861…](https://github.com/vlad17/svm2csr/blob/0c960415ecddb7ca83cd61c4500a8538a861222f/README.md)

> %timeit sklearn.datasets.load_svmlight_file('kdda') 1min 56s ± 1.72 s per loop (mean ± std. dev. of 7 runs, 1 loop each)
>
> — [github.com/vlad17/svm2csr/blob/0c960415ecddb7ca83cd61c4500a8538a861…](https://github.com/vlad17/svm2csr/blob/0c960415ecddb7ca83cd61c4500a8538a861222f/README.md)

> 1min 52s ± 3.11 s per loop (mean ± std. dev. of 7 runs, 1 loop each)
>
> — [github.com/vlad17/svm2csr/blob/0c960415ecddb7ca83cd61c4500a8538a861…](https://github.com/vlad17/svm2csr/blob/0c960415ecddb7ca83cd61c4500a8538a861222f/README.md)

> %timeit svm2csr.load_svmlight_file('kdda') 11.4 s ± 527 ms per loop (mean ± std. dev. of 7 runs, 1 loop each)
>
> — [github.com/vlad17/svm2csr/blob/0c960415ecddb7ca83cd61c4500a8538a861…](https://github.com/vlad17/svm2csr/blob/0c960415ecddb7ca83cd61c4500a8538a861222f/README.md)

> Above micro-benchmark performed on my 8-core laptop.
>
> — [github.com/vlad17/svm2csr/blob/0c960415ecddb7ca83cd61c4500a8538a861…](https://github.com/vlad17/svm2csr/blob/0c960415ecddb7ca83cd61c4500a8538a861222f/README.md)

> * `cp36-cp39, manylinux2010, x86_64`
>
> — [github.com/vlad17/svm2csr/blob/0c960415ecddb7ca83cd61c4500a8538a861…](https://github.com/vlad17/svm2csr/blob/0c960415ecddb7ca83cd61c4500a8538a861222f/README.md)

> * comments in svmlight files (start with `#`)
>
> — [github.com/vlad17/svm2csr/blob/0c960415ecddb7ca83cd61c4500a8538a861…](https://github.com/vlad17/svm2csr/blob/0c960415ecddb7ca83cd61c4500a8538a861222f/README.md)

> svm2csr-0.3.1-cp39-cp39-manylinux2010_x86_64.whl
>
> — [pypi.org/pypi/svm2csr/json](https://pypi.org/pypi/svm2csr/json)

</details>
