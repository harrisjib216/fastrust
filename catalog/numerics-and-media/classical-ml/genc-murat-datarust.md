# datarust (scikit-learn-style preprocessing and classical ML in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Classical machine learning (clustering, trees, regression)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🟢 active

> Rust sklearn-style preprocessing; its 153-380x ColumnTransformer win is a harness bug, real gains are 3-13x on encoders/scalers, slower on PCA.

| | |
|---|---|
| **Beats** | scikit-learn 1.6.1 (numpy 2.0.2, scipy 1.13.1) fit_transform on the same synthetic data |
| **Claimed result** | Claimed ColumnTransformer 153x / 255x / 380x (0.029 vs 4.41 ms, 0.31 vs 77.9 ms, 2.10 vs 796.7 ms) - invalid, Rust side errors out before encoding. Other rows (best ratio, sklearn_ms / datarust_ms): OneHotEncoder 3.8x / 2.9x / 4.0x; RobustScaler 6.3x / 11x / 13x; Pipeline 5.7x / 5.6x / 5.7x; MinMaxScaler 0.8x at 10 000 x 100 and 50 000 x 200; PCA 0.10x and 0.06x; LinearRegression 2.6x / 1.0x / 0.45x |
| **Workload** | fit_transform of scalers, encoders, PCA, a three-scaler Pipeline, ColumnTransformer and LinearRegression fit+predict on deterministic xorshift64 data from 1 000 x 10 to 50 000 x 200 |
| **Metric** | Median wall time of 15 runs after one warmup (ms) |
| **Hardware** | Apple M5 Pro (18 cores, arm64) |
| **OS** | macOS |
| **Toolchain** | Rust 1.96.0 (release); Python 3.9.6, scikit-learn 1.6.1, numpy 2.0.2, scipy 1.13.1 |
| **Last commit** | 2026-11-21 |
| **Platforms** | Any Rust target; zero-dependency default build (crates.io) |
| **Install** | cargo add datarust |
| **Links** | [repository](https://github.com/genc-murat/datarust) · [documentation](https://docs.rs/datarust) · [benchmark](https://github.com/genc-murat/datarust/blob/9023af66a17745fb9fed3edcefba6329bb49e718/crates/datarust/README.md) |

## Verdict

The headline 153-380x ColumnTransformer result is a benchmark bug. The Rust harness builds a Table whose categorical part has its own column numbering starting at 0, but passes categorical indices cols..2*cols; ColumnTransformer::fit checks categorical indices against table.categorical.ncols() and returns an error after fitting only the numeric StandardScaler, and the harness discards that error with `let _ =`. So the Rust time measures numeric column extraction plus one StandardScaler fit, with no one-hot encoding and no transform, while scikit-learn does the full fit_transform. The datarust side being faster at 50 000 x 20 (2.10 ms) than its own standalone OneHotEncoder at the same size (54.7 ms) is consistent with this. The remaining rows look like real but much smaller and mixed results: OneHotEncoder 2.9-4.0x, RobustScaler 6.3-13x and the three-scaler Pipeline about 5.7x faster, while MinMaxScaler (0.8x), PCA (0.06-0.10x) and LinearRegression at 50 000 x 200 (0.45x) are slower than scikit-learn in the default build.

**Why tier A:** Public mirrored Rust and Python harnesses with hardware, Rust and Python package versions and the median-of-15 protocol stated; reading that harness is what exposes the broken ColumnTransformer case. First-party, single machine.

## Use it when

- You need scikit-learn-style preprocessing inside a Rust service or WASM build without Python
- Your workload is string encoding or robust scaling, where the published rows show 3-13x

## Skip it when

- You chose it for the ColumnTransformer speedup: that benchmark never ran the categorical branch
- You need PCA or linear regression on large matrices: scikit-learn's LAPACK paths are faster in the default build

## How it is fast

Native Rust loops over flat matrices and a StrMatrix of strings avoid scikit-learn's per-call Python validation and object-array handling, which dominates at small sizes; optional rayon parallelises column-wise scalers and an optional matrixmultiply feature adds a pure-Rust GEMM.

## What it costs

- Narrower algorithm coverage than scikit-learn; PCA uses a from-scratch Jacobi eigensolver unless matrixmultiply or the opt-in randomized solver is used

## Problems with the evidence

- The ColumnTransformer harness passes out-of-range categorical indices and discards the resulting error
- Small-size rows (1 000 x 10) largely measure Python call overhead in scikit-learn
- Single Apple machine, first-party; I did not run the harness

## Evidence

<details>
<summary>19 quotes from the sources, checked 2026-12-09</summary>

> **Test setup:** Apple M5 Pro (18 cores, arm64), Rust 1.96.0 (release), Python 3.9.6, scikit-learn 1.6.1, numpy 2.0.2, scipy 1.13.1.
>
> — [github.com/genc-murat/datarust/blob/9023af66a17745fb9fed3edcefba632…](https://github.com/genc-murat/datarust/blob/9023af66a17745fb9fed3edcefba6329bb49e718/crates/datarust/README.md)

> the median `fit_transform` time over 15 runs (after one warmup) is reported.
>
> — [github.com/genc-murat/datarust/blob/9023af66a17745fb9fed3edcefba632…](https://github.com/genc-murat/datarust/blob/9023af66a17745fb9fed3edcefba6329bb49e718/crates/datarust/README.md)

> | ColumnTransformer (num + cat) | 1 000 × 5 | 0.029 | 0.031 | 4.41 | **153×** | | ColumnTransformer | 10 000 × 10 | 0.31 | 0.31 | 77.9 | **255×** | | ColumnTransformer | 50 000 × 20 | 2.10 | 2.11 | 796.7 | **380×** |
>
> — [github.com/genc-murat/datarust/blob/9023af66a17745fb9fed3edcefba632…](https://github.com/genc-murat/datarust/blob/9023af66a17745fb9fed3edcefba6329bb49e718/crates/datarust/README.md)

> | OneHotEncoder (string) | 1 000 × 5 | 0.21 | 0.40 | 0.780 | **3.8×** | | OneHotEncoder | 10 000 × 10 | 4.25 | 3.57 | 10.2 | **2.9×** | | OneHotEncoder | 50 000 × 20 | 54.7 | 45.0 | 179.8 | **4.0×** |
>
> — [github.com/genc-murat/datarust/blob/9023af66a17745fb9fed3edcefba632…](https://github.com/genc-murat/datarust/blob/9023af66a17745fb9fed3edcefba6329bb49e718/crates/datarust/README.md)

> | RobustScaler | 1 000 × 10 | 0.11 | 0.18 | 0.722 | **6.3×** | | RobustScaler | 10 000 × 100 | 6.05 | 1.90 | 21.4 | **11×** | | RobustScaler | 50 000 × 200 | 68.7 | 14.7 | 193.8 | **13×** |
>
> — [github.com/genc-murat/datarust/blob/9023af66a17745fb9fed3edcefba632…](https://github.com/genc-murat/datarust/blob/9023af66a17745fb9fed3edcefba6329bb49e718/crates/datarust/README.md)

> | MinMaxScaler | 10 000 × 100 | 1.75 | 1.88 | 1.32 | 0.8× | | MinMaxScaler | 50 000 × 200 | 17.7 | 13.4 | 11.4 | 0.8× |
>
> — [github.com/genc-murat/datarust/blob/9023af66a17745fb9fed3edcefba632…](https://github.com/genc-murat/datarust/blob/9023af66a17745fb9fed3edcefba6329bb49e718/crates/datarust/README.md)

> | PCA | 10 000 × 100 | 14.0 | 14.1 | 1.35 | 0.10× | | PCA | 50 000 × 200 | 206 | 205 | 12.0 | 0.06× |
>
> — [github.com/genc-murat/datarust/blob/9023af66a17745fb9fed3edcefba632…](https://github.com/genc-murat/datarust/blob/9023af66a17745fb9fed3edcefba6329bb49e718/crates/datarust/README.md)

> | Pipeline (Standard→MinMax→Robust) | 1 000 × 10 | 0.16 | 0.27 | 0.921 | **5.7×** | | Pipeline | 10 000 × 100 | 9.57 | 5.04 | 28.0 | **5.6×** | | Pipeline | 50 000 × 200 | 101.5 | 39.9 | 227.5 | **5.7×** |
>
> — [github.com/genc-murat/datarust/blob/9023af66a17745fb9fed3edcefba632…](https://github.com/genc-murat/datarust/blob/9023af66a17745fb9fed3edcefba6329bb49e718/crates/datarust/README.md)

> | LinearRegression (fit+predict) | 1 000 × 10 | 0.12 | 0.12 | 0.314 | 2.6× | | LinearRegression | 10 000 × 100 | 15.1 | 15.1 | 15.1 | 1.0× | | LinearRegression | 50 000 × 200 | 263 | 264 | 118 | 0.45× |
>
> — [github.com/genc-murat/datarust/blob/9023af66a17745fb9fed3edcefba632…](https://github.com/genc-murat/datarust/blob/9023af66a17745fb9fed3edcefba6329bb49e718/crates/datarust/README.md)

> This is the headline result
>
> — [github.com/genc-murat/datarust/blob/9023af66a17745fb9fed3edcefba632…](https://github.com/genc-murat/datarust/blob/9023af66a17745fb9fed3edcefba6329bb49e718/crates/datarust/README.md)

> let categorical = make_str_matrix(rows, cols, 11, 15);         let table = Table::new(numeric, categorical).unwrap();
>
> — [github.com/genc-murat/datarust/blob/9023af66a17745fb9fed3edcefba632…](https://github.com/genc-murat/datarust/blob/9023af66a17745fb9fed3edcefba6329bb49e718/crates/datarust/examples/bench_compare_rust.rs)

> .add_categorical(                     "cat",                     (cols..cols + cols).collect(),
>
> — [github.com/genc-murat/datarust/blob/9023af66a17745fb9fed3edcefba632…](https://github.com/genc-murat/datarust/blob/9023af66a17745fb9fed3edcefba6329bb49e718/crates/datarust/examples/bench_compare_rust.rs)

> let _ = ct.fit_transform_to_table(&table);
>
> — [github.com/genc-murat/datarust/blob/9023af66a17745fb9fed3edcefba632…](https://github.com/genc-murat/datarust/blob/9023af66a17745fb9fed3edcefba6329bb49e718/crates/datarust/examples/bench_compare_rust.rs)

> fn validate_columns(table: &Table, cols: &[usize], categorical: bool) -> Result<()> {         let max = if categorical {             table.categorical.ncols()
>
> — [github.com/genc-murat/datarust/blob/9023af66a17745fb9fed3edcefba632…](https://github.com/genc-murat/datarust/blob/9023af66a17745fb9fed3edcefba6329bb49e718/crates/datarust/src/compose/column_transformer.rs)

> "column index {} out of range (max {})",
>
> — [github.com/genc-murat/datarust/blob/9023af66a17745fb9fed3edcefba632…](https://github.com/genc-murat/datarust/blob/9023af66a17745fb9fed3edcefba6329bb49e718/crates/datarust/src/compose/column_transformer.rs)

> let sub = Self::extract_numeric_cols(table, columns)?;                     transformer.fit(&sub)?;
>
> — [github.com/genc-murat/datarust/blob/9023af66a17745fb9fed3edcefba632…](https://github.com/genc-murat/datarust/blob/9023af66a17745fb9fed3edcefba6329bb49e718/crates/datarust/src/compose/column_transformer.rs)

> pub fn fit_transform_to_table(&mut self, table: &Table) -> Result<crate::compose::Output> {         self.fit(table)?;
>
> — [github.com/genc-murat/datarust/blob/9023af66a17745fb9fed3edcefba632…](https://github.com/genc-murat/datarust/blob/9023af66a17745fb9fed3edcefba6329bb49e718/crates/datarust/src/compose/column_transformer.rs)

> .add_categorical(             "city",             vec![0],
>
> — [github.com/genc-murat/datarust/blob/9023af66a17745fb9fed3edcefba632…](https://github.com/genc-murat/datarust/blob/9023af66a17745fb9fed3edcefba6329bb49e718/crates/datarust/tests/integration_column_transformer.rs)

> ("cat", OneHotEncoder(sparse_output=False), cat_idx),
>
> — [github.com/genc-murat/datarust/blob/9023af66a17745fb9fed3edcefba632…](https://github.com/genc-murat/datarust/blob/9023af66a17745fb9fed3edcefba6329bb49e718/crates/datarust/benches/compare_sklearn.py)

</details>
