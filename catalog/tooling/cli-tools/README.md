# Command-line tools

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md)</sub>

**The default:** GNU coreutils, findutils, grep, sed and awk.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**codestats (lines-of-code counter)**](trypsynth-codestats.md) | A lines-of-code counter that counted linux in 169 ms against tokei's 995 ms and scc's 574 ms on equal work, using less memory than either. | A | ✅ Holds up |
| [**crabz (parallel gzip compressor)**](sstadick-crabz.md) | pigz-style parallel gzip, zlib, deflate, BGZF and Snappy compressor built on gzp; 1.6x to 2.6x faster than pigz 2.4 in its README, almost all of it from using zlib-ng instead of zlib. | A | ✅ Holds up |
| [**frawk (JIT-compiled AWK with CSV/TSV support)**](ezrosent-frawk.md) | AWK dialect JIT-compiled with LLVM or Cranelift, with real CSV/TSV parsing; in its author's benchmarks up to 5.9x faster than gawk and mawk on one core, but tied gawk on group-by. | A | ✅ Holds up |
| [**paketkoll (installed-package file integrity checker)**](vorpalblade-paketkoll.md) | Parallel replacement for paccheck and debsums that checks installed files against the package database; 3.3x to 17x faster wall time on 4 to 24 threads. | A | ✅ Holds up |
| [**ripgrep (rg, recursive grep)**](burntsushi-ripgrep.md) | Recursive regex search in Rust; in its own benchsuite about 1.5x to 18x faster than GNU grep 3.8 on single large files and about 10x faster on a source tree when both search the same files. | A | ✅ Holds up |
| [**Czkawka (duplicate and junk file finder, duplicate search)**](qarmin-czkawka.md) | Multi-tool cleaner (duplicates, empty files, similar images and more) with CLI and GUIs; one independent 2021 run found duplicates about 2.7x faster than fdupes, though 3.7x slower than fclones. | B | ✅ Holds up |
| [**huniq (hash-based uniq)**](koraa-huniq.md) | Removes or counts duplicate lines with a hash set instead of sorting; about 20x to 32x faster than sort -u in two separate measurements, because it skips the sort. | B | ✅ Holds up |
| [**choose (cut and awk field selection)**](theryangeary-choose.md) | Field selector with Python-style slices; about 1.6x GNU cut and 4.5x gawk on 10 million lines, level with cut on small inputs, and behind uutils' cut on large ones. | C | ✅ Holds up |
| [**cpx (parallel cp)**](11happy-cpx.md) | cp replacement with parallel workers, progress bars and resume; 2-4x faster than cp -r on trees of many small files. | C | ✅ Holds up |
| [**fclones (duplicate file finder)**](pkolaczk-fclones.md) | Parallel duplicate file finder that rules out files by size and by hashes of their first and last blocks before hashing them whole; 9x to 10x faster than fdupes and jdupes on an SSD in its README. | C | ✅ Holds up |
| [**fd (find replacement)**](sharkdp-fd.md) | Parallel, gitignore-aware find replacement; one README run found the same 546 files 13x faster than find -iname and 23x faster than find -iregex. | C | ✅ Holds up |
| [**fuc (cpz and rmz, parallel cp and rm)**](supercilex-fuc.md) | Parallel replacements for cp and rm that copy and delete large file trees 2x to 4.8x faster than coreutils on Linux. | C | ✅ Holds up |
| [**hck (cut(1) clone with regex delimiters)**](sstadick-hck.md) | cut replacement with regex delimiters and column reordering; 4.6x to 6.3x faster than GNU cut 8.30 on a 7-million-line CSV, level with tsv-select. | C | ✅ Holds up |
| [**runiq (duplicate line filter)**](whitfin-runiq.md) | Filters duplicate lines with a choice of hash-set, pre-hashed, Bloom-filter or sorted-input strategies; about 31x faster than sort -u and 2.4x faster than uniq in its README's run. | C | ✅ Holds up |
| [**s4, super_speedy_syslog_searcher (merging logs by datetime)**](jtmoon79-super-speedy-syslog-searcher.md) | CLI that merges log files from many formats in datetime order; 6x faster than grep \| sort on the project's text-log test, though the musl build is only 1.4x faster. | C | ✅ Holds up |
| [**ttfx (TerminalTextEffects ported to Rust)**](omacom-io-ttfx.md) | Single-binary Rust port of TerminalTextEffects whose README measures it rendering animations 174x-1,387x faster than the Python original with pacing off, and starting in 0.8 ms instead of 66 ms. | C | ✅ Holds up |
| [**xsv (CSV command-line toolkit)**](burntsushi-xsv.md) | BurntSushi's CSV slicing, statistics and join toolkit, now unmaintained; about 2x faster than awk on column statistics in an independent run, roughly even on plain selects. | B | 🟡 Holds up in part |
| [**cj (jc rewritten in Rust)**](zhongweili-cj.md) | Rust port of jc's 230+ command-output parsers; 3-8.5x faster than jc on large inputs and up to 22x on start-up. | C | 🟡 Holds up in part |
| [**diskus (parallel du -sh)**](sharkdp-diskus.md) | Parallel directory-size tool; 10x faster than du -sh on a cold cache and 2.2x on a warm one in its README's 2019 hyperfine runs. | C | 🟡 Holds up in part |
| [**fastwc**](callmealphabet-fastwc.md) | GNU-compatible wc in Rust that counts a 5 GiB random-byte file 72x faster than GNU wc in a UTF-8 locale. | C | 🟡 Holds up in part |
| [**gcs-rsync (Google Cloud Storage sync)**](cboudereau-gcs-rsync.md) | An async Rust rsync for Google Cloud Storage that beat gsutil rsync 4.5x on one tiny 2021 sync; its no-change result is overstated and gsutil itself is now legacy. | C | 🟡 Holds up in part |
| [**petname (random human-readable name generator, CLI and library)**](allenap-rust-petname.md) | Rust rewrite of the petname shell script; about 10x faster per name and far faster in batch mode, though the Go version is said to match it. | C | 🟡 Holds up in part |
| [**qsv (CSV data-wrangling toolkit, xsv fork)**](dathere-qsv.md) | Large xsv fork for querying, validating and transforming CSV; its only published comparison, with xsv in 2021, was mixed: 1.1x to 1.5x faster on most commands, slower on stats. | C | 🟡 Holds up in part |
| [**sd (sed-style find and replace)**](chmln-sd.md) | Find and replace with Rust regex syntax; much faster than sed on regex replacements, but in its new line-by-line default no faster than sed on a plain literal. | C | 🟡 Holds up in part |
| [**uutils coreutils (Rust Coreutils)**](uutils-coreutils.md) | Rust reimplementation of GNU coreutils; a handful of utilities (sort, join, base32/base64, cut on large inputs) measure 1.2x to 3.7x faster than GNU, others are level or slower. | C | 🟡 Holds up in part |
| [**rnc / newline-converter (line-ending converter)**](spitfire05-rnc.md) | dos2unix-like line-ending converter in Rust that its author reports as level with dos2unix on Linux and twice as fast on Windows, without published timings. | D | 🟡 Holds up in part |
| [**thefuck-rs**](dianyo-thefuck-rs.md) | Rust port of thefuck with 19 rules; starts 56x faster but corrects only about 2x faster. | D | 🟡 Holds up in part |
