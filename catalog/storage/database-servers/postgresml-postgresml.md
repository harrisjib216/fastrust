# PostgresML (pgml, a pgrx machine-learning extension for PostgreSQL)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Database servers and SQL caches](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust (with embedded Python for Hugging Face and scikit-learn models)` · `MIT` · 🟡 stale

> Machine learning inside Postgres as a pgrx extension; its 2022 posts claim 10x over SQL and PL/pgSQL for vector math and 8-40x over a Python+Redis inference service, all from chart-only benchmarks.

| | |
|---|---|
| **Beats** | Vector math written as SQL, PL/pgSQL or PL/Python functions inside PostgreSQL; and, for model serving, a Python Flask/Gunicorn microservice with a Redis feature store calling the same XGBoost model |
| **Claimed result** | PostgresML 2.0 post (September 2022): over "10,000 random embeddings with 128 dimensions", "idiomatic Rust is about 10x faster than native SQL, embedded PL/pgSQL, and pure Python", close to BLAS; Python's inference overhead requires "up to 35x more time" than the Rust path. Microservices post (October 2022): PostgresML "outperforms traditional Python microservices by a **factor of 8** in local tests and by a **factor of 40** on AWS EC2" for XGBoost predictions, with Python using "**7 times** more" memory, on a Ryzen 7 5800X locally and a c5.4xlarge plus two c5.large instances on EC2. |
| **Workload** | 2.0 post: ORDER BY dot_product(vector, query) LIMIT 1 over 10,000 FLOAT4[128] rows, with the dot product written in SQL (UNNEST and SUM), PL/pgSQL, PL/Python, PL/Python with NumPy, a pgrx Rust function and a pgrx BLAS call. Microservices post: XGBoost (25 estimators) predictions on the Kaggle Flight Status dataset, served by pgml.predict through pgbench (with PgBouncer from 20 clients) against Flask/Gunicorn reading JSON features from Redis through ab, at 1 to 100 clients. |
| **Metric** | query time; predictions per second, latency and memory |
| **Hardware** | Microservices post: AMD Ryzen 7 5800X (8 cores, 16 threads), 32 GB, NVMe; AWS c5.4xlarge for Postgres or Gunicorn with c5.large client and Redis. 2.0 post: not stated |
| **OS** | Ubuntu 22.04 (microservices post) |
| **Toolchain** | PostgresML 2.0 built with pgrx (cargo pgrx run --release); Gunicorn with 5 workers and 2 threads; XGBoost with 2 inference threads |
| **Measured** | 2022-10-18 |
| **Last commit** | 2025-07-01 |
| **Platforms** | PostgreSQL 12 to 17 on Linux (Docker images and source builds; GPU optional) |
| **Install** | Build pgml-extension with cargo pgrx install --release (pgrx 0.12.9) or use the project's Docker image, then CREATE EXTENSION pgml |
| **Links** | [repository](https://github.com/postgresml/postgresml) · [documentation](https://github.com/postgresml/postgresml/blob/caf2b6ccdf0d6efc2c1910cbc06725a34320181a/README.md) · [benchmark](https://github.com/postgresml/postgresml/blob/caf2b6ccdf0d6efc2c1910cbc06725a34320181a/pgml-cms/blog/postgresml-is-moving-to-rust-for-our-2.0-release.md) |

## Verdict

Both headline numbers are first-party 2022 blog posts whose timings appear only in charts. The 2.0 post's "about 10x faster than native SQL, embedded PL/pgSQL, and pure Python" is one 10,000-row dot-product query with no hardware stated, and since then pgvector's C operators have become the usual in-Postgres baseline, which it never measured. The "8-40x faster than Python HTTP microservices" comes from moving inference next to the data rather than from Rust (XGBoost is C++ in both), against a Python service that stores features as JSON in Redis, and Postgres itself needed PgBouncer past 20 clients. The project has had no commit since July 2025.

**Why tier D:** First-party posts with the SQL and benchmark scripts published in the repository, but every timing is in a chart image; only the ratios (10x, 8x, 40x, 35x, 7x) are in text, and the dot-product test gives no hardware or versions.

## Use it when

- You already keep features in Postgres and want predictions in the same query without running a separate model service
- You need custom vector math inside Postgres that SQL or PL/pgSQL would do element by element

## Skip it when

- You need a maintained project: there has been no commit since July 2025 and the project site is gone
- You only need similarity search: pgvector's C operators and indexes are the standard in-Postgres choice and were never compared
- Your Python service is not dominated by feature fetching and JSON (de)serialization; the 8-40x comes from removing those, not from faster model execution

## How it is fast

Vector functions are compiled Rust (or BLAS) called on the arrays in place, instead of SQL that unnests arrays into rows and sums them through the executor, or PL/Python that converts every element into a Python object. For serving, the model runs in the database backend next to the features, so a prediction is one in-memory copy from a Postgres row into XGBoost rather than a Redis fetch, JSON decoding in Python and an HTTP round trip.

## What it costs

- ML libraries and their models run inside Postgres backends, sharing their memory and CPU with queries
- Many features (Hugging Face, scikit-learn) still go through embedded Python
- Heavy build: pgrx plus XGBoost, LightGBM, Torch and Python dependencies

## Problems with the evidence

- All timings are in chart images; only the ratios are in text
- The 10x dot-product comparison states no hardware, PostgreSQL version or number of runs, and the SQL and PL/pgSQL versions both use UNNEST and SUM, the slowest way to write it
- The 40x EC2 figure adds a network hop to Redis for Python but none for Postgres, whose features are local; the 8x local figure is the fairer one
- Postgres throughput dropped past 20 clients until PgBouncer was added in front of it
- Both posts are from 2022 (PostgresML 2.0); the project's last commit is from July 2025 and postgresml.org no longer serves it, checked December 2026

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-08</summary>

> September 19, 2022
>
> — [github.com/postgresml/postgresml/blob/caf2b6ccdf0d6efc2c1910cbc0672…](https://github.com/postgresml/postgresml/blob/caf2b6ccdf0d6efc2c1910cbc06725a34320181a/pgml-cms/blog/postgresml-is-moving-to-rust-for-our-2.0-release.md)

> we'll create a test set of 10,000 random embeddings with 128 dimensions, and store them in a table.
>
> — [github.com/postgresml/postgresml/blob/caf2b6ccdf0d6efc2c1910cbc0672…](https://github.com/postgresml/postgresml/blob/caf2b6ccdf0d6efc2c1910cbc06725a34320181a/pgml-cms/blog/postgresml-is-moving-to-rust-for-our-2.0-release.md)

> Spoiler alert: idiomatic Rust is about 10x faster than native SQL, embedded PL/pgSQL, and pure Python. Rust comes close to the hand-optimized assembly version of the Basic Linear Algebra Subroutines (BLAS) implementation.
>
> — [github.com/postgresml/postgresml/blob/caf2b6ccdf0d6efc2c1910cbc0672…](https://github.com/postgresml/postgresml/blob/caf2b6ccdf0d6efc2c1910cbc06725a34320181a/pgml-cms/blog/postgresml-is-moving-to-rust-for-our-2.0-release.md)

> SELECT SUM(multiplied.values) 	FROM (SELECT UNNEST(a) * UNNEST(b) AS values) AS multiplied;
>
> — [github.com/postgresml/postgresml/blob/caf2b6ccdf0d6efc2c1910cbc0672…](https://github.com/postgresml/postgresml/blob/caf2b6ccdf0d6efc2c1910cbc06725a34320181a/pgml-cms/blog/postgresml-is-moving-to-rust-for-our-2.0-release.md)

> those fringe operations outside of the core machine learning algorithms really do dominate, requiring up to 35x more time in Python during inference.
>
> — [github.com/postgresml/postgresml/blob/caf2b6ccdf0d6efc2c1910cbc0672…](https://github.com/postgresml/postgresml/blob/caf2b6ccdf0d6efc2c1910cbc06725a34320181a/pgml-cms/blog/postgresml-is-moving-to-rust-for-our-2.0-release.md)

> October 18, 2022
>
> — [github.com/postgresml/postgresml/blob/caf2b6ccdf0d6efc2c1910cbc0672…](https://github.com/postgresml/postgresml/blob/caf2b6ccdf0d6efc2c1910cbc06725a34320181a/pgml-cms/blog/postgresml-is-8-40x-faster-than-python-http-microservices.md)

> PostgresML outperforms traditional Python microservices by a **factor of 8** in local tests and by a **factor of 40** on AWS EC2.
>
> — [github.com/postgresml/postgresml/blob/caf2b6ccdf0d6efc2c1910cbc0672…](https://github.com/postgresml/postgresml/blob/caf2b6ccdf0d6efc2c1910cbc06725a34320181a/pgml-cms/blog/postgresml-is-8-40x-faster-than-python-http-microservices.md)

> Python is known for using more memory than more optimized languages and, in this case, it uses **7 times** more than PostgresML.
>
> — [github.com/postgresml/postgresml/blob/caf2b6ccdf0d6efc2c1910cbc0672…](https://github.com/postgresml/postgresml/blob/caf2b6ccdf0d6efc2c1910cbc06725a34320181a/pgml-cms/blog/postgresml-is-8-40x-faster-than-python-http-microservices.md)

> XGBoost itself is written in C++, and it's Python library only provides a convenient interface.
>
> — [github.com/postgresml/postgresml/blob/caf2b6ccdf0d6efc2c1910cbc0672…](https://github.com/postgresml/postgresml/blob/caf2b6ccdf0d6efc2c1910cbc06725a34320181a/pgml-cms/blog/postgresml-is-8-40x-faster-than-python-http-microservices.md)

> To mitigate this, we introduced PgBouncer (a Postgres proxy and pooler) in front of the database, and the throughput increased back up, and continued to hold as we went to 100 clients.
>
> — [github.com/postgresml/postgresml/blob/caf2b6ccdf0d6efc2c1910cbc0672…](https://github.com/postgresml/postgresml/blob/caf2b6ccdf0d6efc2c1910cbc06725a34320181a/pgml-cms/blog/postgresml-is-8-40x-faster-than-python-http-microservices.md)

> The machine is an 8 core, 16 threads AMD Ryzen 7 5800X with 32GB RAM, 1TB NVMe SSD running Ubuntu 22.04.
>
> — [github.com/postgresml/postgresml/blob/caf2b6ccdf0d6efc2c1910cbc0672…](https://github.com/postgresml/postgresml/blob/caf2b6ccdf0d6efc2c1910cbc06725a34320181a/pgml-cms/blog/postgresml-is-8-40x-faster-than-python-http-microservices.md)

> AWS EC2 benchmarks were done with one `c5.4xlarge` instance hosting Gunicorn and PostgresML, and two `c5.large` instances hosting the client and Redis, respectively.
>
> — [github.com/postgresml/postgresml/blob/caf2b6ccdf0d6efc2c1910cbc0672…](https://github.com/postgresml/postgresml/blob/caf2b6ccdf0d6efc2c1910cbc06725a34320181a/pgml-cms/blog/postgresml-is-8-40x-faster-than-python-http-microservices.md)

> Redis feature store with the inference dataset, serialized with JSON
>
> — [github.com/postgresml/postgresml/blob/caf2b6ccdf0d6efc2c1910cbc0672…](https://github.com/postgresml/postgresml/blob/caf2b6ccdf0d6efc2c1910cbc06725a34320181a/pgml-cms/blog/postgresml-is-8-40x-faster-than-python-http-microservices.md)

> version = "2.10.0"
>
> — [github.com/postgresml/postgresml/blob/caf2b6ccdf0d6efc2c1910cbc0672…](https://github.com/postgresml/postgresml/blob/caf2b6ccdf0d6efc2c1910cbc06725a34320181a/pgml-extension/Cargo.toml)

</details>
