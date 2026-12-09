# fast-query-parsers (query string and form parsing, Python package)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust core (PyO3) with a Python API` · `MIT` · 🟢 active

> Rust query-string and form parsers used by Litestar; 3.1-5.5x faster than urllib.parse.parse_qsl and 2.4-5.3x faster form decoding in its own pyperf runs.

| | |
|---|---|
| **Beats** | urllib.parse.parse_qsl and parse_qs from the standard library, plus json.loads for typed form values |
| **Claimed result** | Query string parsing is more than x5 times faster than the standard library: parse_qsl 2.86 us vs parse_query_string 916 ns; url-encoded query 8.30 us vs 1.50 us. Url Encoded parsing is more than x2 times faster: parse_qs into dict 8.99 us vs parse_url_encoded_dict 3.77 us; with JSON value parsing in Python 19.7 us vs 3.69 us |
| **Workload** | Parse a short query string (key=1&key=2&key=3&another=a&zorg=5=) and a percent-encoded one into key/value pairs, and parse url-encoded form data into a dict with JSON-typed values. |
| **Metric** | latency |
| **Last commit** | 2026-12-06 |
| **Platforms** | CPython wheels for Linux, macOS and Windows |
| **Install** | pip install fast-query-parsers |
| **Links** | [repository](https://github.com/litestar-org/fast-query-parsers) · [documentation](https://pypi.org/project/fast-query-parsers/) · [benchmark](https://github.com/litestar-org/fast-query-parsers/blob/b5d9b1f1961efbe46cf9ac34106c5be2c76b0508/README.md) |

## Verdict

The pyperf numbers in the README support 'more than x5' for an url-encoded query string (8.30 µs vs 1.50 µs, 5.5x) but only 3.1x for a short plain query (2.86 µs vs 916 ns). Form parsing into a dict is 2.4x faster than parse_qs and 5.3x faster than parse_qsl plus json.loads, which is what the Rust function actually does.

**Why tier C:** First-party; the pyperf script is in the repository, but the README gives no CPU, OS, or Python version.

## Use it when

- A Python web framework or service parses query strings and url-encoded forms on every request
- You want form values coerced to JSON types in the same call

## Skip it when

- You need parse_qs edge-case compatibility (max_num_fields, strict_parsing, custom encodings) that the two functions do not expose
- Query parsing is a negligible share of request time

## How it is fast

Splitting, percent-decoding and type coercion of values (numbers, booleans, JSON) happen in one pass in Rust over the raw bytes, building the result list or dict directly; the stdlib decodes the bytes to str, splits and unquotes in Python, and value parsing needs a separate json.loads per value.

## What it costs

- Takes bytes and a separator rather than parse_qsl's keyword options
- parse_url_encoded_dict coerces values, which changes types compared with parse_qs

## Problems with the evidence

- No CPU, OS or Python version is given for the pyperf numbers
- The 'more than x5' headline holds only for the url-encoded query (8.30 vs 1.50 us, 5.5x, derived from page data); the plain query is 3.1x (derived from page data)

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-08</summary>

> Query string parsing is more than x5 times faster than the standard library:
>
> — [github.com/litestar-org/fast-query-parsers/blob/b5d9b1f1961efbe46cf…](https://github.com/litestar-org/fast-query-parsers/blob/b5d9b1f1961efbe46cf9ac34106c5be2c76b0508/README.md)

> stdlib parse_qsl parsing query string: Mean +- std dev: 2.86 us +- 0.03 us
>
> — [github.com/litestar-org/fast-query-parsers/blob/b5d9b1f1961efbe46cf…](https://github.com/litestar-org/fast-query-parsers/blob/b5d9b1f1961efbe46cf9ac34106c5be2c76b0508/README.md)

> parse_query_string parsing query string: Mean +- std dev: 916 ns +- 13 ns
>
> — [github.com/litestar-org/fast-query-parsers/blob/b5d9b1f1961efbe46cf…](https://github.com/litestar-org/fast-query-parsers/blob/b5d9b1f1961efbe46cf9ac34106c5be2c76b0508/README.md)

> stdlib parse_qsl parsing urlencoded query string: Mean +- std dev: 8.30 us +- 0.10 us
>
> — [github.com/litestar-org/fast-query-parsers/blob/b5d9b1f1961efbe46cf…](https://github.com/litestar-org/fast-query-parsers/blob/b5d9b1f1961efbe46cf9ac34106c5be2c76b0508/README.md)

> parse_query_string urlencoded query string: Mean +- std dev: 1.50 us +- 0.03 us
>
> — [github.com/litestar-org/fast-query-parsers/blob/b5d9b1f1961efbe46cf…](https://github.com/litestar-org/fast-query-parsers/blob/b5d9b1f1961efbe46cf9ac34106c5be2c76b0508/README.md)

> Url Encoded parsing is more than x2 times faster than the standard library, without accounting for parsing of values:
>
> — [github.com/litestar-org/fast-query-parsers/blob/b5d9b1f1961efbe46cf…](https://github.com/litestar-org/fast-query-parsers/blob/b5d9b1f1961efbe46cf9ac34106c5be2c76b0508/README.md)

> stdlib parse_qs parsing url-encoded values into dict: Mean +- std dev: 8.99 us +- 0.09 us
>
> — [github.com/litestar-org/fast-query-parsers/blob/b5d9b1f1961efbe46cf…](https://github.com/litestar-org/fast-query-parsers/blob/b5d9b1f1961efbe46cf9ac34106c5be2c76b0508/README.md)

> parse_url_encoded_dict parse url-encoded values into dict: Mean +- std dev: 3.77 us +- 0.08 us
>
> — [github.com/litestar-org/fast-query-parsers/blob/b5d9b1f1961efbe46cf…](https://github.com/litestar-org/fast-query-parsers/blob/b5d9b1f1961efbe46cf9ac34106c5be2c76b0508/README.md)

> python parse_url_encoded_form_data parsing url-encoded values into dict: Mean +- std dev: 19.7 us +- 0.1 us
>
> — [github.com/litestar-org/fast-query-parsers/blob/b5d9b1f1961efbe46cf…](https://github.com/litestar-org/fast-query-parsers/blob/b5d9b1f1961efbe46cf9ac34106c5be2c76b0508/README.md)

> parse_url_encoded_dict parsing url-encoded values into dict: Mean +- std dev: 3.69 us +- 0.03 us
>
> — [github.com/litestar-org/fast-query-parsers/blob/b5d9b1f1961efbe46cf…](https://github.com/litestar-org/fast-query-parsers/blob/b5d9b1f1961efbe46cf9ac34106c5be2c76b0508/README.md)

> lambda: stdlib_parse_qsl(b"key=1&key=2&key=3&another=a&zorg=5=".decode(), keep_blank_values=True),
>
> — [github.com/litestar-org/fast-query-parsers/blob/b5d9b1f1961efbe46cf…](https://github.com/litestar-org/fast-query-parsers/blob/b5d9b1f1961efbe46cf9ac34106c5be2c76b0508/benchmarks.py)

</details>
