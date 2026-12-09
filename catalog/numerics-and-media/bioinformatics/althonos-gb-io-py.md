# gb-io.py (GenBank parsing, Python package)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust core (PyO3, the gb-io crate) with a Python API` · `MIT` · 🟢 active

> Python bindings to the Rust gb-io GenBank parser; 8.55x faster than Bio.SeqIO.parse and 3.5x faster than Biopython's fastest scanner at extracting CDS features.

| | |
|---|---|
| **Beats** | Biopython's GenBank parsers: Bio.SeqIO.parse, Bio.GenBank.parse and GenBankScanner.parse_cds_features |
| **Claimed result** | Time (s): gb_io.iter 2.264, GenBankScanner 7.982, GenBank.parse 15.259, SeqIO.parse 19.351; speed 136.5 vs 37.1, 20.5 and 16.2 MiB/s; speedup x8.55, x2.42 and x1.27 relative to SeqIO.parse |
| **Workload** | Read a GenBank file record by record and write every CDS feature's protein_id and translation as FASTA (the README's example script), compared with equivalent Biopython code. |
| **Metric** | throughput |
| **Last commit** | 2026-02-23 |
| **Platforms** | Wheels for x86-64 Linux, Windows and macOS and Aarch64 Linux and macOS (Python 3.7+) |
| **Install** | pip install gb-io |
| **Links** | [repository](https://github.com/althonos/gb-io.py) · [documentation](https://gb-io.readthedocs.io/) · [benchmark](https://github.com/althonos/gb-io.py/blob/76bbdbcd07c686d16cfcfbad29e96e1c329601b7/README.md) |

## Verdict

Extracting CDS translations from a GenBank file took 2.264 s with gb_io.iter against 19.351 s with Bio.SeqIO.parse (8.55x, 136.5 vs 16.2 MiB/s), 15.259 s with Bio.GenBank.parse and 7.982 s with Biopython's fastest path, GenBankScanner.parse_cds_features (3.5x). The README's 'much higher speed than Biopython' holds against all three.

**Why tier C:** First-party table with times and throughput, but no hardware, Python, or Biopython version and no published harness or input file.

## Use it when

- You scan large GenBank files or many genomes from Python and read features rather than whole records

## Skip it when

- You need Biopython's SeqRecord objects and downstream tooling, or formats other than GenBank

## How it is fast

Parsing is done by the gb-io crate's Rust parser, and records expose their fields copy-on-access: a sequence or qualifier is copied to a Python object only when read, so a script that reads features never materializes the record sequence. Biopython tokenizes the flat file line by line in Python and builds SeqRecord and SeqFeature objects for everything.

## What it costs

- A separate record model from Biopython's
- A compiled dependency

## Problems with the evidence

- No hardware, Python or Biopython version, and the input file for the timing is not named
- The Speedup row is relative to SeqIO.parse; against GenBankScanner the gain is 3.5x (derived from page data)

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-08</summary>

> It can reach much higher speed than the [Biopython](http://biopython.org/) or the [scikit-bio](http://scikit-bio.org/) parsers.
>
> — [github.com/althonos/gb-io.py/blob/76bbdbcd07c686d16cfcfbad29e96e1c3…](https://github.com/althonos/gb-io.py/blob/76bbdbcd07c686d16cfcfbad29e96e1c329601b7/README.md)

> Compared to similar implementations using `Bio.SeqIO.parse`, `Bio.GenBank.parse` and `Bio.GenBank.Scanner.GenBankScanner.parse_cds_features`, the performance is the following:
>
> — [github.com/althonos/gb-io.py/blob/76bbdbcd07c686d16cfcfbad29e96e1c3…](https://github.com/althonos/gb-io.py/blob/76bbdbcd07c686d16cfcfbad29e96e1c329601b7/README.md)

> | Time (s)      | **2.264**     | 7.982            | 15.259          | 19.351        |
>
> — [github.com/althonos/gb-io.py/blob/76bbdbcd07c686d16cfcfbad29e96e1c3…](https://github.com/althonos/gb-io.py/blob/76bbdbcd07c686d16cfcfbad29e96e1c329601b7/README.md)

> | Speed (MiB/s) | **136.5**     | 37.1             | 20.5            | 16.2          |
>
> — [github.com/althonos/gb-io.py/blob/76bbdbcd07c686d16cfcfbad29e96e1c3…](https://github.com/althonos/gb-io.py/blob/76bbdbcd07c686d16cfcfbad29e96e1c329601b7/README.md)

> | Speedup       | **x8.55**     | x2.42            | x1.27           | -             |
>
> — [github.com/althonos/gb-io.py/blob/76bbdbcd07c686d16cfcfbad29e96e1c3…](https://github.com/althonos/gb-io.py/blob/76bbdbcd07c686d16cfcfbad29e96e1c329601b7/README.md)

> To improve performance, the library implements a *copy-on-access* pattern,
>
> — [github.com/althonos/gb-io.py/blob/76bbdbcd07c686d16cfcfbad29e96e1c3…](https://github.com/althonos/gb-io.py/blob/76bbdbcd07c686d16cfcfbad29e96e1c329601b7/README.md)

</details>
