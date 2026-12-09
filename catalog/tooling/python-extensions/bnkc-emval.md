# emval (email address validator, Rust with Python bindings)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust with PyO3 bindings` · `MIT` · 🟢 active

> Rust email-syntax validator for Python whose '100-1000x faster than python-email-validator' chart timed the Python library doing DNS lookups against emval doing none.

| | |
|---|---|
| **Beats** | python-email-validator (email_validator.validate_email) called with its defaults, which include a DNS deliverability check per address; verify-email alongside |
| **Claimed result** | README: "100-1000x faster than python-email-validator". Chart 'Benchmarking 200 Emails of Various Complexities': python-email-validator 8.11s, verify-email 4.98s, emval 0.01s. |
| **Workload** | 200 randomly generated addresses (plain, special characters, quoted local parts, IPv4/IPv6 domain literals) with random .com domains, each validator called once per address in a Python loop. |
| **Metric** | total wall time (s) |
| **Measured** | 2024-08-07 |
| **Last commit** | 2026-08-13 |
| **Platforms** | Python 3.10+ wheels from PyPI; also a Rust crate |
| **Install** | pip install emval, or cargo add emval |
| **Links** | [repository](https://github.com/bnkc/emval) · [documentation](https://docs.rs/emval) · [benchmark](https://github.com/bnkc/emval/blob/e6e9ea76723390f80adaee345cce5912843b77a9/perf.svg) |

## Verdict

The '100-1000x faster than python-email-validator' claim rests on one August 2024 chart (8.11 s vs 0.01 s for 200 addresses) whose script calls email_validator.validate_email with its defaults. Those defaults query DNS for every address, while emval at that commit had no DNS resolver and checked syntax only, so the chart compares network lookups against string parsing. emval's own default has since (November 2024) become an MX lookup per address too, and the chart was never redone.

**Why tier D:** Numbers only in a chart image (perf.svg) from August 2024, with no hardware, versions or repeat runs; the script is public but is the source of the unequal comparison.

## Use it when

- You validate address syntax in bulk from Python and want a compiled implementation
- You pass deliverable_address=False and only need syntax checks

## Skip it when

- You choose it on the chart's numbers: no comparison with both libraries doing syntax only (or both doing DNS) has been published
- You rely on python-email-validator's deliverability checks or its exact normalization and error messages

## How it is fast

emval parses the address against RFC 5322/6531 rules in compiled Rust. In the version the chart measured it did no network I/O, while python-email-validator, called with defaults, resolves the domain's MX records for every address, so its time was dominated by DNS round trips. Current emval also does an MX lookup (trust-dns-resolver) unless deliverable_address=False, so with defaults on both sides the network dominates either way.

## What it costs

- Its deliverability check is a plain MX lookup with the default resolver configuration, without python-email-validator's caching-resolver and timeout options
- A younger, smaller project than python-email-validator

## Problems with the evidence

- python-email-validator's module default is CHECK_DELIVERABILITY = True, so the benchmark script's plain validate_email(email) call queries DNS for each of the 200 random domains
- Numbers exist only as labels in an SVG chart from August 2024; no hardware, library versions or repeat runs
- verify-email, the other baseline, also performs network checks
- The README still lists deliverability as 'coming soon', but since November 2024 emval's validate_email defaults to deliverable_address=True and resolves MX records, so the chart no longer describes its default behaviour either

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-08</summary>

> - 100-1000x faster than [python-email-validator](https://github.com/JoshData/python-email-validator).
>
> — [github.com/bnkc/emval/blob/e6e9ea76723390f80adaee345cce5912843b77a9…](https://github.com/bnkc/emval/blob/e6e9ea76723390f80adaee345cce5912843b77a9/README.md)

> - Checks domain deliverability (coming soon).
>
> — [github.com/bnkc/emval/blob/e6e9ea76723390f80adaee345cce5912843b77a9…](https://github.com/bnkc/emval/blob/e6e9ea76723390f80adaee345cce5912843b77a9/README.md)

> Benchmarking 200 Emails of Various Complexities
>
> — [github.com/bnkc/emval/blob/e6e9ea76723390f80adaee345cce5912843b77a9…](https://github.com/bnkc/emval/blob/e6e9ea76723390f80adaee345cce5912843b77a9/perf.svg)

> >8.11s<
>
> — [github.com/bnkc/emval/blob/e6e9ea76723390f80adaee345cce5912843b77a9…](https://github.com/bnkc/emval/blob/e6e9ea76723390f80adaee345cce5912843b77a9/perf.svg)

> >4.98s<
>
> — [github.com/bnkc/emval/blob/e6e9ea76723390f80adaee345cce5912843b77a9…](https://github.com/bnkc/emval/blob/e6e9ea76723390f80adaee345cce5912843b77a9/perf.svg)

> >0.01s<
>
> — [github.com/bnkc/emval/blob/e6e9ea76723390f80adaee345cce5912843b77a9…](https://github.com/bnkc/emval/blob/e6e9ea76723390f80adaee345cce5912843b77a9/perf.svg)

> from email_validator import validate_email as email_validator_validate
>
> — [github.com/bnkc/emval/blob/e6e9ea76723390f80adaee345cce5912843b77a9…](https://github.com/bnkc/emval/blob/e6e9ea76723390f80adaee345cce5912843b77a9/scripts/benchmark.py)

> "python-email-validator": email_validator_validate,
>
> — [github.com/bnkc/emval/blob/e6e9ea76723390f80adaee345cce5912843b77a9…](https://github.com/bnkc/emval/blob/e6e9ea76723390f80adaee345cce5912843b77a9/scripts/benchmark.py)

> validator(email)
>
> — [github.com/bnkc/emval/blob/e6e9ea76723390f80adaee345cce5912843b77a9…](https://github.com/bnkc/emval/blob/e6e9ea76723390f80adaee345cce5912843b77a9/scripts/benchmark.py)

> [dependencies] pyo3 = "0.22.0" # emval dependencies idna = "1.0.2" lazy_static = "1.5.0" regex = "1.10.5" unicode-properties = "0.1.1" rstest = "0.21.0" unicode_names2 = "1.2.2"
>
> — [github.com/bnkc/emval/blob/cff0300c0cd405739d57877652ab02a956ba64d3…](https://github.com/bnkc/emval/blob/cff0300c0cd405739d57877652ab02a956ba64d3/Cargo.toml)

> deliverable_address: bool = True,
>
> — [github.com/bnkc/emval/blob/e6e9ea76723390f80adaee345cce5912843b77a9…](https://github.com/bnkc/emval/blob/e6e9ea76723390f80adaee345cce5912843b77a9/emval/validator.py)

> if let Ok(mx_records) = resolver.mx_lookup(domain) {
>
> — [github.com/bnkc/emval/blob/e6e9ea76723390f80adaee345cce5912843b77a9…](https://github.com/bnkc/emval/blob/e6e9ea76723390f80adaee345cce5912843b77a9/src/validators/domain.rs)

> CHECK_DELIVERABILITY = True
>
> — [github.com/JoshData/python-email-validator/blob/47b3a303b73bd3086cd…](https://github.com/JoshData/python-email-validator/blob/47b3a303b73bd3086cd40e0de9ccba93bc5d7153/email_validator/__init__.py)

> `check_deliverability=True`: If true, DNS queries are made to check that the domain name in the email address (the part after the @-sign) can receive mail
>
> — [github.com/JoshData/python-email-validator/blob/47b3a303b73bd3086cd…](https://github.com/JoshData/python-email-validator/blob/47b3a303b73bd3086cd40e0de9ccba93bc5d7153/README.md)

</details>
