# Clasp (clasp-jwt, JWT/JWKS verification for Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust with PyO3 bindings` · `MIT OR Apache-2.0` · 🟢 active

> Rust JWT/JWKS verifier for Python; 5.5x faster than properly configured PyJWT on HS256, with bigger wins only against python-jose's pure-Python fallback.

| | |
|---|---|
| **Beats** | PyJWT with the cryptography backend (PyJWT[crypto]); python-jose with its default pure-Python rsa/ecdsa backends |
| **Claimed result** | HS256 decode 5.53x faster than PyJWT[crypto]; RS256 16.0x and ES256 42.6x faster than python-jose pure-Python backend; JWKS cache hit 1.45x faster than PyJWT with an in-process cached key, 5.22x faster than PyJWT re-fetching from Redis |
| **Workload** | Verifying the same signed token 50,000 times in a single-threaded loop; JWKS cache-hit verification |
| **Metric** | Verifications per second |
| **Last commit** | 2026-08-04 |
| **Platforms** | Python wheels; Rust crate clasp-jwt |
| **Install** | pip install clasp-jwt |
| **Links** | [repository](https://github.com/hsputra/clasp) · [documentation](https://pypi.org/project/clasp-jwt/) · [benchmark](https://github.com/hsputra/clasp/blob/de600b4c3509199e390c895fd6ab0d9d37e55e53/README.md) |

## Verdict

The headline is measured against properly configured PyJWT rather than a strawman, and the page explains why that gap is modest; the large 16-43x numbers are explicitly against python-jose's pure-Python fallback. The scripts are simple single-threaded loops anyone can rerun, though no machine or versions accompany the printed figures. PyJWT's jwt.decode re-prepares the raw secret on every call while Clasp's key object is built once outside the loop, which is part of the HS256 gap.

**Why tier C:** First-party; runnable scripts are committed, but no hardware, Python or library versions are given for the published numbers.

## Use it when

- High-rate token verification in Python services
- Projects running python-jose without the cryptography extra

## Skip it when

- Low request rates, where PyJWT verification is already microseconds
- Token issuing or OAuth2 introspection, which Clasp does not implement

## How it is fast

Header parsing, base64url decoding, claim validation and the signature check all run in Rust on a key object prepared once; the JWKS cache lives in-process on the Rust side.

## What it costs

- A compiled dependency instead of a pure-Python one
- Smaller feature set than PyJWT (verification only)

## Problems with the evidence

- No hardware or versions published with the numbers
- PyJWT benchmark passes the raw secret on every call; Clasp reuses a prepared key
- Alpha; API may change

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> | vs. properly-configured PyJWT (`cryptography` backend), HS256 `decode()` | **5.53x faster** |
>
> — [github.com/hsputra/clasp/blob/de600b4c3509199e390c895fd6ab0d9d37e55…](https://github.com/hsputra/clasp/blob/de600b4c3509199e390c895fd6ab0d9d37e55e53/README.md)

> | vs. `python-jose`'s default pure-Python backend (a common unintentional misconfiguration — see below), RS256 | **16.0x faster** |
>
> — [github.com/hsputra/clasp/blob/de600b4c3509199e390c895fd6ab0d9d37e55…](https://github.com/hsputra/clasp/blob/de600b4c3509199e390c895fd6ab0d9d37e55e53/README.md)

> | vs. `python-jose`'s default pure-Python backend, ES256 | **42.6x faster** |
>
> — [github.com/hsputra/clasp/blob/de600b4c3509199e390c895fd6ab0d9d37e55…](https://github.com/hsputra/clasp/blob/de600b4c3509199e390c895fd6ab0d9d37e55e53/README.md)

> | JWKS cache-hit, vs. PyJWT with the key cached in-process (zero I/O, apples-to-apples) | **1.45x faster** |
>
> — [github.com/hsputra/clasp/blob/de600b4c3509199e390c895fd6ab0d9d37e55…](https://github.com/hsputra/clasp/blob/de600b4c3509199e390c895fd6ab0d9d37e55e53/README.md)

> | JWKS cache-hit, vs. PyJWT re-fetching the key from Redis on every call | **5.22x faster** |
>
> — [github.com/hsputra/clasp/blob/de600b4c3509199e390c895fd6ab0d9d37e55…](https://github.com/hsputra/clasp/blob/de600b4c3509199e390c895fd6ab0d9d37e55e53/README.md)

> for _ in range(N):     jwt.decode(token, SECRET, algorithms=["HS256"])
>
> — [github.com/hsputra/clasp/blob/de600b4c3509199e390c895fd6ab0d9d37e55…](https://github.com/hsputra/clasp/blob/de600b4c3509199e390c895fd6ab0d9d37e55e53/benchmarks/hs256_vs_pyjwt.py)

> N = 50_000
>
> — [github.com/hsputra/clasp/blob/de600b4c3509199e390c895fd6ab0d9d37e55…](https://github.com/hsputra/clasp/blob/de600b4c3509199e390c895fd6ab0d9d37e55e53/benchmarks/hs256_vs_pyjwt.py)

</details>
