# Language detection, tokenization, spelling and hyphenation

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md)</sub>

**The default:** CLD2 for language detection, MeCab or KyTea for Japanese, Python jieba for Chinese, Hunspell for spelling, the hyphenation crate.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Vaporetto (pointwise Japanese tokenizer)**](daac-tools-vaporetto.md) | Rust reimplementation of KyTea's pointwise Japanese tokenizer: 5.7x faster than KyTea with the same model and 6.8x faster than MeCab with UniDic in its authors' paper. | A | ✅ Holds up |
| [**Whichlang (16-language detector)**](quickwit-oss-whichlang.md) | Quickwit's tiny logistic-regression language detector: about 5x CLD2 and 8x to 10x Whatlang in throughput, for 16 languages only. | B | ✅ Holds up |
| [**@node-rs/jieba (Chinese word segmentation for Node.js, against nodejieba)**](napi-rs-node-rs-jieba.md) | Node.js binding of jieba-rs that cut and tagged Chinese text about 2x faster than the C++ nodejieba binding in a September 2026 run. | C | ✅ Holds up |
| [**hypher (Typst's hyphenation)**](typst-hypher.md) | Typst's hyphenator with patterns compiled into finite automata: about 2x faster per word than the hyphenation crate on an M1, with no pattern-loading step. | C | ✅ Holds up |
| [**jieba-rs (Chinese word segmentation)**](messense-jieba-rs.md) | Rust port of the jieba Chinese segmenter: about 10x Python jieba through its Python binding in 2020, ahead of cppjieba in 2019, and 2.4x faster again since. | C | ✅ Holds up |
| [**rustrict (profanity filter)**](finnbear-rustrict.md) | Evasion-resistant profanity filter; on 100,000 texts it ran in 6s vs 13s for censor and 29s for stfu, with the best recall of the three. | C | ✅ Holds up |
| [**Spellbook (Hunspell-compatible spellchecker)**](helix-editor-spellbook.md) | Rust rewrite of Nuspell that reads Hunspell dictionaries; checks words 1.5x to 15.6x faster than Hunspell in its author's en_US benchmark. | C | ✅ Holds up |
| [**Vibrato (MeCab-compatible Japanese tokenizer)**](daac-tools-vibrato.md) | A Rust reimplementation of the MeCab Japanese tokenizer that runs about 2x faster than MeCab on the same IPADIC or UniDic dictionary in its authors' benchmark. | C | ✅ Holds up |
| [**ZSpell (affix-expanding Hunspell-format spellchecker)**](pluots-zspell.md) | Spellchecker that expands Hunspell affixes into hash sets at load: 4x to 27x faster checks than Hunspell on en_US, at 25x the memory and no compound support. | B | 🟡 Holds up in part |
| [**@napi-rs/pinyin (Chinese-to-pinyin for Node.js, against pinyin and pinyin-pro)**](brooooooklyn-pinyin.md) | Rust Chinese-to-pinyin converter for Node.js that wins by 2x on long text and 100x with segmentation, but lost to the pure-JavaScript pinyin package on a short phrase without segmentation. | C | 🟡 Holds up in part |
| [**chunk (formerly memchunk; delimiter-based text chunking)**](chonkie-inc-chunk.md) | Size-targeted text chunker that cuts at the last delimiter before each target; fast because it skips most bytes, so its "1 TB/s" is not real throughput. | C | 🟡 Holds up in part |
| [**fast2s (Traditional to Simplified Chinese conversion)**](tyrchen-fast2s.md) | Character-table Traditional-to-Simplified converter, 32x faster than OpenCC on its benchmark file but without OpenCC's phrase-level conversion. | C | 🟡 Holds up in part |
| [**instant-segment (English word segmentation)**](instantdomain-instant-segment.md) | A Rust port of Python's wordsegment that its authors measured at 95x (by their own figures, 125x) faster on one short string in 2021; the README's ~500x is unpublished. | C | 🟡 Holds up in part |
| [**Lingua (accuracy-focused language detection)**](pemistahl-lingua-rs.md) | Language detector built for accuracy on short text; its own benchmarks put it 21x to 131x slower than CLD2 single-threaded, and faster only than pure-Python detectors. | C | 🟡 Holds up in part |
| [**Rustfst (weighted finite-state transducers)**](garvys-org-rustfst.md) | A Rust port of OpenFst whose 2019 benchmarks beat OpenFst on every linear FST operation measured, by about 2x to 10x on the algorithm and 1.2x to 1.7x end to end. | C | 🟡 Holds up in part |
| [**Harper (English grammar checker)**](automattic-harper.md) | Offline English grammar checker in Rust; its own table claims 10 ms per suggestion against LanguageTool's 650 ms, with no stated method or workload. | D | 🟡 Holds up in part |
| [**pii-veil (PII and secrets redaction for LLM prompts)**](glastor-core-pii-veil.md) | Rust PII and secrets redactor for LLM prompts; 166 µs per 1 KB prompt measured, but its 212x lead over Presidio rests on an estimated 35 ms. | D | 🟡 Holds up in part |
| [**Whatlang (trigram language detection)**](greyblake-whatlang-rs.md) | Pure-Rust trigram language detector billed as performance-focused; the only published comparisons have it slower than CLD2 and far slower than Whichlang. | B | ❌ Doesn't hold up |
