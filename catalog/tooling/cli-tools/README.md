# Command-line tools

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md)</sub>

**The default:** GNU coreutils, findutils, grep, sed and awk.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**ripgrep (rg, recursive grep)**](burntsushi-ripgrep.md) | Recursive regex search in Rust; in its own benchsuite about 1.5x to 18x faster than GNU grep 3.8 on single large files and about 10x faster on a source tree when both search the same files. | A | ✅ Holds up |
| [**choose (cut and awk field selection)**](theryangeary-choose.md) | Field selector with Python-style slices; about 1.6x GNU cut and 4.5x gawk on 10 million lines, level with cut on small inputs, and behind uutils' cut on large ones. | C | ✅ Holds up |
| [**fd (find replacement)**](sharkdp-fd.md) | Parallel, gitignore-aware find replacement; one README run found the same 546 files 13x faster than find -iname and 23x faster than find -iregex. | C | ✅ Holds up |
| [**sd (sed-style find and replace)**](chmln-sd.md) | Find and replace with Rust regex syntax; much faster than sed on regex replacements, but in its new line-by-line default no faster than sed on a plain literal. | C | 🟡 Holds up in part |
| [**uutils coreutils (Rust Coreutils)**](uutils-coreutils.md) | Rust reimplementation of GNU coreutils; a handful of utilities (sort, join, base32/base64, cut on large inputs) measure 1.2x to 3.7x faster than GNU, others are level or slower. | C | 🟡 Holds up in part |
