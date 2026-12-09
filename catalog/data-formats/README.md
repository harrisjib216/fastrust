# Data formats

<sub>[fastrust](../../README.md) › [Catalog](../README.md)</sub>

## [Documents, PDF and office formats](documents/README.md)

**The default:** LaTeX/TeX Live, pdfium/MuPDF/Poppler, XlsxWriter/openpyxl, Apache POI.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**djvu-rs (pure-Rust DjVu decoder, renderer and encoder)**](documents/matyushkin-djvu-rs.md) | MIT-licensed pure-Rust DjVu library: renders 1.4-2.0x and encodes 3.1-4.4x faster than DjVuLibre in its own same-machine runs. | A | ✅ Holds up |
| [**excel-rs (calamine and rust_xlsxwriter in WebAssembly for Node, against SheetJS and exceljs)**](documents/10eputzen-excel-rs.md) | Rust (calamine, rust_xlsxwriter) spreadsheet import/export in WebAssembly for Node: xlsx read 6.2x and CSV 13.7x faster than SheetJS on 100k rows, xlsx write 2.6x. | A | ✅ Holds up |
| [**fast-docx-text (DOCX to plain text in Rust/WebAssembly, against mammoth's extractRawText)**](documents/2018kguo-fast-docx-text.md) | Byte-identical drop-in for mammoth's extractRawText in Rust/WebAssembly: 11-17x faster on text-heavy .docx files and a tenth of the memory. | A | ✅ Holds up |
| [**Hypaxel (streaming XLSX writer and reader for Node.js and browsers, in Rust)**](documents/vensas-hypaxel.md) | Constant-memory XLSX writer and reader in Rust for Node and browsers: about 6x faster writes and 8x faster reads than ExcelJS's streaming API. | A | ✅ Holds up |
| [**Jetxl (XLSX writer for Python, against XlsxWriter and openpyxl)**](documents/omarirfa-jetxl.md) | Rust XLSX writer for Python DataFrames: 31x faster than XlsxWriter and 54x faster than openpyxl on a 1M-row sheet, at about 1 GB of extra memory. | A | ✅ Holds up |
| [**Weavon (Pandoc-compatible document converter)**](documents/weavon-weavon.md) | Rust reimplementation of Pandoc's readers and writers whose own benchmarks convert documents 24x to 119x faster than Pandoc 3.14 with byte-identical output. | A | ✅ Holds up |
| [**pdf-inspector (Firecrawl PDF classification and Markdown extraction)**](documents/firecrawl-pdf-inspector.md) | Rust PDF classifier and text-to-Markdown extractor that converts native-text PDFs about 18x faster than MarkItDown or PyMuPDF4LLM in an independent re-run, with better table scores. | B | ✅ Holds up |
| [**Typst (typesetting system and compiler)**](documents/typst-typst.md) | Markup-based typesetting system with incremental compilation; independent users measured 27x faster than XeLaTeX on a small Pandoc document and 18 minutes cut to 1 on a 2000-page report. | B | ✅ Holds up |
| [**@kuramajs/excel (calamine-based Excel reader/writer in WebAssembly, against SheetJS and exceljs)**](documents/kuramajs-excel.md) | Rust (calamine) Excel reader and streaming xlsx writer in WebAssembly; read a 1M-row xlsx 3.6x faster than SheetJS with a tenth of the memory and wrote 1M rows 8x faster. | C | ✅ Holds up |
| [**BetterOffice (Rust-native DOCX, XLSX and PPTX engines)**](documents/openooxml-betteroffice.md) | Rust OOXML engines that render DOCX 2.3x and PPTX 7.3x faster than headless LibreOffice per file, startup included, on a 5,700-file corpus. | C | ✅ Holds up |
| [**calamine (Excel and OpenDocument spreadsheet reader)**](documents/tafia-calamine.md) | Pure-Rust reader for xlsx, xlsb, xls and ods files; read a 41-million-cell sheet 9.4x faster than openpyxl and 1.75x faster than Go's excelize. | C | ✅ Holds up |
| [**docxtplrs (docxtpl reimplemented in Rust)**](documents/yiyinzhang-docxtplrs.md) | Rust reimplementation of python-docx-template with the same Python API; 6-12x faster per render on small templates and about 60x on an 8.9 MB document in its own engine-vs-engine benchmark. | C | ✅ Holds up |
| [**polars_excel_writer (Polars dataframe to xlsx)**](documents/jmcnamara-polars-excel-writer.md) | Writes Rust Polars dataframes to Excel through rust_xlsxwriter, 1.22 s against 6.49 s for Python Polars write_excel on a million cells. | C | ✅ Holds up |
| [**retex (TeX engine, against lualatex)**](documents/gitlab-com-severin-lemaignan-retex.md) | Clean-room Rust reimplementation of lualatex with pixel-identical output on 640 of 647 test documents; full builds a median 2.5x faster, single passes 1.2-3.9x. | C | ✅ Holds up |
| [**rust_xlsxwriter (xlsx writer)**](documents/jmcnamara-rust-xlsxwriter.md) | Rust port of Python's XlsxWriter that writes a 200,000-cell xlsx file in 135 ms, against 878 ms for XlsxWriter and 214 ms for the C port libxlsxwriter. | C | ✅ Holds up |
| [**rustpy-xlsxwriter (Excel and CSV writing, Python package)**](documents/rahmadafandi-rustpy-xlsxwriter.md) | Python bindings over rust_xlsxwriter; writes large .xlsx files 7-9x faster than XlsxWriter and record CSV 4.8x faster than the csv module in its own benchmark. | C | ✅ Holds up |
| [**rustypyxl (Rust XLSX library with an openpyxl-compatible Python API)**](documents/freeeve-rustypyxl.md) | A Rust XLSX reader and writer with an openpyxl-style API that streams large sheets out about 27x faster than openpyxl and reads them at python-calamine speed. | C | ✅ Holds up |
| [**turboxlsx (data-only .xlsx reader/writer in Rust for Python)**](documents/greyraphael-turboxlsx.md) | Data-only .xlsx writer and reader in Rust for Python; 31-50x faster than xlsxwriter on writes and about 26x faster than openpyxl read_only on reads in its own benchmark. | C | ✅ Holds up |
| [**BulkParse (document to Markdown/JSON conversion)**](documents/bulkgrid-bulkparse.md) | Rust document-to-Markdown converter; converted 200 PDFs in 0.44 s against PyMuPDF4LLM's 15.7 s and Docling's 64.5 s, on a corpus that shaped its own development. | A | 🟡 Holds up in part |
| [**Extractous (document text extraction)**](documents/yobix-ai-extractous.md) | Text and metadata extraction through a Rust core and a GraalVM-compiled Apache Tika; about 18x faster than Python unstructured on ten PDFs, 1.7x to 4.3x faster than PyPDF2. | A | 🟡 Holds up in part |
| [**Olga (PDF/DOCX/XLSX/HTML to Markdown and JSON extraction)**](documents/hugues-dtankouo-olga.md) | One Rust engine that turns PDF, DOCX, XLSX and HTML into Markdown/JSON; its own reproducible audit shows it level with PyMuPDF and calamine, not the headline 15-40x. | A | 🟡 Holds up in part |
| [**pdf-raster (PDFium in a Rust napi-rs addon for PDF-to-image in Node.js and Bun, against pdfjs-dist)**](documents/joshxfi-pdf-raster.md) | Node/Bun addon that rasterises PDFs with PDFium through a Rust napi-rs layer, 12.7-25.5x faster per page than pdfjs-dist with a canvas backend, a gain that comes from PDFium rather than Rust. | A | 🟡 Holds up in part |
| [**anydoc (office documents to Markdown)**](documents/firecrawl-anydoc.md) | Rust converter from fourteen office formats to Markdown; a 4.4 ms median per document against 102-135 ms for pandoc and markitdown, measured over different document subsets. | C | 🟡 Holds up in part |
| [**ebook-rs (e-book conversion library and CLI)**](documents/sv-stark-ebook-rs.md) | Rust e-book converter with Python bindings; 5-18x faster than Calibre ebook-convert per file in its own runs, which time single small books where Calibre's process startup weighs heavily. | C | 🟡 Holds up in part |
| [**ferro-pdf (layout-aware PDF text extraction in Rust, pyferro-pdf)**](documents/anshgoyalevil-ferro-pdf.md) | Rust PDF text extractor with reading-order reconstruction for Python; 32x faster than pdfminer.six on real papers in its own run, using all cores against single-threaded pdfminer. | C | 🟡 Holds up in part |
| [**Formualizer (spreadsheet formula engine)**](documents/psu3d0-formualizer.md) | Rust xlsx formula engine that loads and calculates workbooks in about a fifth of LibreOffice Calc's time, mostly by grouping copied formulas and indexing lookups; slower on sheets of unique formulas. | C | 🟡 Holds up in part |
| [**Kindling (Kindle MOBI/AZW3 builder, kindlegen replacement)**](documents/ciscoriordan-kindling.md) | Rust replacement for Amazon's deprecated kindlegen; its ~7,000x dictionary speedup comes from not building kindlegen's inflection index, while books and comics build about 30-40x faster. | C | 🟡 Holds up in part |
| [**office_oxide (Office document text extraction)**](documents/yfedoseev-office-oxide.md) | Text extraction for DOCX, XLSX, PPTX, DOC, XLS and PPT; 5x to 10x faster than the Python libraries, but not the fastest: calamine reads XLSX quicker. | C | 🟡 Holds up in part |
| [**oxlsx (openpyxl-style .xlsx reader/writer in Rust)**](documents/alvaroroco-oxlsx.md) | Rust .xlsx library with an openpyxl-shaped Python API; 4-11x faster than openpyxl on writes in its own benchmarks, but those time the Rust crate rather than the Python package. | C | 🟡 Holds up in part |
| [**pdf_oxide (PDF text extraction, Rust core with Python bindings)**](documents/yfedoseev-pdf-oxide.md) | Rust PDF text-extraction library with Python bindings; its author measures 0.8 ms per document against 4.6 ms for PyMuPDF on 3,830 test-suite PDFs. | C | 🟡 Holds up in part |
| [**pdfboss (PDF text extraction and rendering in Rust, with Python bindings)**](documents/4thel00z-pdfboss.md) | Rust PDF engine for Python: 24x PyMuPDF's text-extraction rate, but using every core against single-threaded rivals; about 7x per core. | C | 🟡 Holds up in part |
| [**pdfsink-rs (pdfplumber-style PDF extraction)**](documents/clark-labs-inc-pdfsink-rs.md) | Pure-Rust take on pdfplumber's API; 9.6x faster than pdfplumber 0.11.8 across its 13-PDF corpus (8x to 42x per file), short of the advertised 10-50x. | C | 🟡 Holds up in part |
| [**presse (PDF compressor)**](documents/simonbure-presse.md) | PDF compressor that is about 7x faster than Ghostscript /ebook per document, but shrinks files far less (19.5% vs 60.5%). | C | 🟡 Holds up in part |
| [**RasgaPDF (spatial PDF text and table extraction)**](documents/martinsmessias-rasgapdf.md) | Rust PDF text/table extractor whose PyMuPDF speedup rests on an unexplained table and on timing PyMuPDF's table finder. | D | 🟡 Holds up in part |
| [**undocx (Rust DOCX-to-Markdown converter with Python bindings, against pandoc and markitdown)**](documents/kimseogyu-undocx.md) | Rust DOCX-to-Markdown converter whose 16.5x-over-pandoc claim times pandoc process start-up per tiny file against an in-process call. | C | ❌ Doesn't hold up |
| [**fop (XSL-FO to PDF processor, against Apache FOP)**](documents/cool-japan-fop.md) | Rust XSL-FO processor whose '10-1200x faster than Java FOP' table has no Java measurement behind it. | D | ❌ Doesn't hold up |

## [JSON](json/README.md)

**The default:** serde_json.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**blazingly-json (focused serde-compatible JSON engine)**](json/sergii-ziborov-blazingly-json.md) | serde-compatible JSON engine at 0.98-1.56x serde_json on generic paths, with 6-7x only through its borrowed tape and layout-specific recognizer. | A | ✅ Holds up |
| [**flexon (SIMD JSON parser)**](json/cyruspyre-flexon.md) | Young SIMD JSON parser with serde support; an independent benchmark has it deserializing 1.5x-1.9x faster than serde_json. | A | ✅ Holds up |
| [**metal-json (JSON parsing on the Apple GPU, against simdjson)**](json/brooooooklyn-metal-json.md) | Parses JSON on the Apple silicon GPU to a simdjson-style tape: 2.1-2.7x simdjson's single-core speed on 100-512 MiB documents, slower below about 4 MiB. | A | ✅ Holds up |
| [**serde_json_borrow (borrowed JSON Value)**](json/pseitz-serde-json-borrow.md) | A serde_json::Value replacement that borrows strings from the input and stores objects as vectors, parsing NDJSON 1.16x-2.48x faster than serde_json::Value. | A | ✅ Holds up |
| [**simd-json (SIMD JSON parser with a serde-style API)**](json/simd-lite-simd-json.md) | Rust port of simdjson with serde support; in an independent benchmark it deserializes 1.2x-1.5x and serializes about 1.6x faster than serde_json. | A | ✅ Holds up |
| [**bote (Rust-backed streaming JSON reader for Node.js)**](json/jankdc-bote.md) | A Node.js library with a Rust core that reads selected paths out of very large JSON files without loading them, about 1.9x faster than JSON.parse with a fifteenth of the memory on a 181 MB file. | C | ✅ Holds up |
| [**formatjson (JSON validator and formatter)**](json/tusharsadhwani-formatjson.md) | Small Rust JSON formatter/validator CLI: 400 ms vs 15.3 s for prettier on a 25MB file (~38x). | C | ✅ Holds up |
| [**genson-rs (JSON Schema inference CLI, Rust rewrite of Python GenSON)**](json/junyu-w-genson-rs.md) | Rust rewrite of Python's GenSON schema generator: 23x to 63x faster on 50 MB to 3 GB of JSON, mostly from multi-core parsing. | C | ✅ Holds up |
| [**json-escape-simd**](json/napi-rs-escape-simd-json-escape-simd.md) | sonic-rs's SIMD JSON string escaper as a standalone crate: 1.5-2.8x faster than serde_json::to_string on a &str on three of four tested machines. | C | ✅ Holds up |
| [**serde_fast_flatten (faster #[serde(flatten)] derive)**](json/maartendeprez-serde-fast-flatten.md) | Drop-in derive macros that make deserializing #[serde(flatten)] structs about 2.25x faster, as fast as an unflattened layout. | C | ✅ Holds up |
| [**simd-json5 (SIMD JSON5 parser and serializer)**](json/lxl66566-simd-json5.md) | SIMD JSON5 parser: 1.5x to 2.9x the json5 crate, about serde_json speed on strict JSON. | C | ✅ Holds up |
| [**typed-json (typed json! macro)**](json/conradludgate-typed-json.md) | A drop-in typed replacement for serde_json's json! macro that serializes a one-off document about 5x faster because it never builds a Value tree. | C | ✅ Holds up |
| [**actson (push-based, non-blocking JSON parser)**](json/michel-kraemer-actson-rs.md) | An event-based JSON parser for non-blocking I/O; it beats serde_json on multi-GB GeoJSON, but by 1.18x-1.25x against serde_json's own streaming mode, not the 1.8x-3.3x against Value. | A | 🟡 Holds up in part |
| [**deser**](json/mitsuhiko-deser.md) | Experimental serde alternative: much faster YAML and TOML reading and faster release builds, but not faster than serde_json for JSON. | A | 🟡 Holds up in part |
| [**serde_json (against RapidJSON)**](json/serde-rs-json.md) | Rust's default JSON library; its README's 'competitive with C/C++ or 30% faster' holds for typed-struct parsing against RapidJSON's DOM, not DOM to DOM. | A | 🟡 Holds up in part |
| [**sonic-rs (SIMD JSON parser and serializer)**](json/cloudwego-sonic-rs.md) | ByteDance's SIMD JSON library; its own runs parse 1.7x-2.3x (structs) and 3.4x-5.2x (untyped) faster than serde_json with target-cpu=native. | A | 🟡 Holds up in part |
| [**serde-json-core (heap-free JSON for no_std, against Parson in C firmware)**](json/rust-embedded-community-serde-json-core.md) | serde JSON for no_std without a heap; replaced Parson's 25.6 KB heap peak in an MCU firmware, but its serialization code was 1.9x larger. | B | 🟡 Holds up in part |
| [**ajson (path queries over raw JSON text)**](json/importcjj-rust-ajson.md) | A Rust port of gjson that reads values by path straight from JSON text; 11x faster than serde_json in a benchmark that re-parses per lookup, about 2x otherwise. | C | 🟡 Holds up in part |
| [**datavalue-rs (arena-allocated JSON DOM)**](json/goplasmatic-datavalue-rs.md) | Bump-arena JSON DOM that parses 2.5x to 3.5x faster than serde_json::Value and walks trees 3x to 6x faster, though sonic-rs still parses faster and serialization is mixed. | C | 🟡 Holds up in part |
| [**hifijson (high-fidelity JSON lexer and parser)**](json/01mf02-hifijson.md) | Dependency-free JSON parser that keeps numbers and strings exactly as written; vs serde_json (arbitrary_precision) it was 1.2x to 1.8x faster on three synthetic inputs, 1.1x to 1.4x slower on three. | C | 🟡 Holds up in part |
| [**jiter (Pydantic's JSON parser, JsonValue)**](json/pydantic-jiter.md) | Pydantic's JSON parser; its README has JsonValue parsing 1.2x-6.8x faster than serde_json::Value, but against a serde_json built with slow non-default features. | C | 🟡 Holds up in part |
| [**json-deserializer (borrowing JSON parser)**](json/jorgecarleitao-json-deserializer.md) | Safe JSON parser into a borrowing Value; 2.3x faster than serde_json's owned Value on string arrays, 1.2x to 1.6x on other shapes, in 2022. | C | 🟡 Holds up in part |
| [**json-threat-protection (JSON limit validator)**](json/add-sp-json-threat-protection-rs.md) | Checks a JSON payload against depth, length, size and duplicate-key limits without parsing it into a value; its README measures it 1.46x to 2.14x faster than serde_json::Value plus a tree walk. | C | 🟡 Holds up in part |
| [**json_in_type**](json/lovasoa-json-in-type.md) | A JSON encoder that puts an object's shape in its type; about 1.24x faster than serde_json for derived structs in 2019, far faster only against serde_json's json! macro. | C | 🟡 Holds up in part |
| [**jsonbb (binary JSON value representation)**](json/risingwavelabs-jsonbb.md) | RisingWave's flat binary JSON value: parses 2.3x faster than serde_json's Value and copies subtrees 23x faster, but serializes and compares no faster, in 2023 benchmarks. | C | 🟡 Holds up in part |
| [**justjson**](json/khonsulabs-justjson.md) | Borrowing JSON Value parser without serde; 1.1x-1.4x faster than serde_json::Value on one small document in 2023. | C | 🟡 Holds up in part |
| [**scan_json and RJiter (streaming JSON transformation)**](json/olpa-streaming-json.md) | Streaming JSON parser (RJiter) and callback transformer (scan_json); 2.5x less CPU than a serde_json converter and 14x less than boto3, but similar wall time on an I/O-bound run. | C | 🟡 Holds up in part |
| [**squirrel-json (Seq's sparse vectorized JSON scanner)**](json/datalust-squirrel-json.md) | Seq's SIMD scanner for minified JSON maps that turns a document into a tape of offsets; doubled one query's throughput over serde_json in Seq's own engine. | C | 🟡 Holds up in part |
| [**messy_json (schema-driven JSON parser for dynamic documents)**](json/basiliqio-messy-json.md) | JSON parser driven by a schema built at run time; a little faster than serde_json::Value on tiny documents and slower than derived serde structs. | D | 🟡 Holds up in part |
| [**json-rust (json crate, DOM parser)**](json/maciejhirsz-json-rust.md) | Untyped JSON DOM crate that beat serde_json's Value in a 2021 run but not serde_json struct parsing; unmaintained since 2020. | A | ❌ Doesn't hold up |
| [**json-five (JSON5 parser)**](json/spyoungtech-json-five-rs.md) | Round-tripping JSON5 parser that was 3x to 20x faster than json5 0.4.1, but the rewritten json5 1.x now parses about 2.1x faster than it. | C | ❌ Doesn't hold up |
| [**json_fast**](json/aidenaistar-json-fast.md) | Crate advertised as 35% faster than serde_json that is a lookup table of twelve literal strings with a serde_json fallback. | C | ❌ Doesn't hold up |
| [**polyglot-stream-heal (streaming JSON, Mermaid and HTML repair for LLM output)**](json/davidhcar-polyglot-stream-heal.md) | Incremental repair of half-streamed JSON, Mermaid and HTML from LLMs; its 61x and 264x speed claims over json-repair compare different units of work. | D | ❌ Doesn't hold up |

## [Binary serialization](binary-serialization/README.md)

**The default:** bincode through serde, or serde_json as the wire or disk format.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**abomonation (memcpy serialization with in-place pointer fix-up)**](binary-serialization/timelydataflow-abomonation.md) | Unsafe memcpy-style serializer that was 2.6x-22x faster to encode and 1.4x-24x faster to decode than bincode 1.3 in the 2024 run, at the price of undefined behavior and no releases since 2019. | A | ✅ Holds up |
| [**bitcode (compact binary Encode/Decode)**](binary-serialization/softbearstudios-bitcode.md) | Binary format with its own derive that serializes 4x-6x and deserializes 1.4x-2.9x faster than bincode 1.3 via serde, with smaller output. | A | ✅ Holds up |
| [**msgpacker (MessagePack-style encoding with its own derives)**](binary-serialization/codeberg-org-vlopes11-msgpacker.md) | MessagePack-style encoder with its own derives; 3.6x-20x faster serialize and up to 2.4x faster deserialize than rmp-serde, but derived structs are not standard MessagePack. | A | ✅ Holds up |
| [**nibblecode (rkyv-style zero-copy format)**](binary-serialization/bolshoytoster-nibblecode.md) | rkyv-inspired zero-copy format that serialized up to 1.95x faster and validated up to 3.9x faster than rkyv in the 2026-08 run, but is a nightly-only, one-week experiment. | A | ✅ Holds up |
| [**rkyv (zero-copy deserialization)**](binary-serialization/rkyv-rkyv.md) | Zero-copy archive format: reads data in place in nanoseconds instead of deserializing, and serializes plain-data arrays 35x faster than bincode 1.3. | A | ✅ Holds up |
| [**rmp-serde (MessagePack through serde)**](binary-serialization/3hren-msgpack-rust.md) | MessagePack for serde: serializes 1.9x-5.1x and deserializes 1.8x-8.2x faster than serde_json with 2.3x-5.4x smaller output, but trails bincode and newer MessagePack crates. | A | ✅ Holds up |
| [**savefile (versioned binary serialization with raw-memory fast paths)**](binary-serialization/avl-savefile.md) | Schema-versioned binary serializer with its own derives; 3x-5x faster serialize than bincode 1.3 and about 26x-34x on plain-data arrays. | A | ✅ Holds up |
| [**serde-brief (self-describing binary format for serde)**](binary-serialization/flixcoder-serde-brief.md) | Self-describing binary serde format that serialized 2.6x-5.6x and deserialized 1.3x-2.8x faster than serde_json, with smaller output, in the 2026-08 run. | A | ✅ Holds up |
| [**wincode (bincode-compatible serializer)**](binary-serialization/anza-xyz-wincode.md) | Drop-in for bincode 1's wire format that serializes 3x-33x and deserializes 1.1x-26x faster than bincode 1.3.3 through serde. | A | ✅ Holds up |
| [**zerompk (serde-free MessagePack)**](binary-serialization/nuskey8-zerompk.md) | MessagePack with its own derives instead of serde; 3.6x-17.5x faster serialize and 1.2x-3.6x faster deserialize than rmp-serde, same bytes. | A | ✅ Holds up |
| [**simdnbt (Minecraft NBT decoder)**](binary-serialization/azalea-rs-simdnbt.md) | A tape-based NBT decoder borrowed from simdjson's design that reads Minecraft NBT 5x (owned) to 27x (borrowed, lazily validated) faster than fastnbt. | C | ✅ Holds up |
| [**alkahest (schema-based serialization with zero-copy reads)**](binary-serialization/zakarumych-alkahest.md) | Schema-based binary format that serialized 2.6x-26x faster than bincode 1.3 in the 2024 run, with zero-copy reads that only sometimes beat flatbuffers; benchmarked only as the 2021 0.1.5 release. | A | 🟡 Holds up in part |
| [**bincode 2 (Encode/Decode rewrite with varint config)**](binary-serialization/bincode-org-bincode-bincode-2.md) | bincode's 2.x rewrite: serializes 1.6x-5.4x faster than bincode 1.3.3, but deserializes string-heavy data no faster, changes the wire format and is unmaintained. | A | 🟡 Holds up in part |
| [**capnp (Cap'n Proto for Rust)**](binary-serialization/capnproto-capnproto-rust.md) | Cap'n Proto runtime that reads messages in place: 13.7x faster than bincode's full deserialize for selected log fields, but no faster to build and 1.4x-2.3x larger. | A | 🟡 Holds up in part |
| [**cbor4ii (CBOR through serde)**](binary-serialization/quininer-cbor4ii.md) | CBOR serde format that serializes 2.8x-6x faster than serde_cbor and beats ciborium both ways, though it decodes no faster than serde_cbor. | A | 🟡 Holds up in part |
| [**flatbuffers (FlatBuffers Rust runtime)**](binary-serialization/google-flatbuffers-rust.md) | FlatBuffers runtime for Rust: unchecked reads beat bincode's full deserialize 38x-99x, but the safe, verified path was slower than bincode on three of four datasets. | A | 🟡 Holds up in part |
| [**nanoserde (dependency-free SerBin/DeBin binary format)**](binary-serialization/not-fl3-nanoserde.md) | Serde-free derive serializer with no dependencies; its binary format serializes 2.5x-3.6x faster than bincode 1.3 but deserializes strings no faster. | A | 🟡 Holds up in part |
| [**postcard (no_std serde binary format)**](binary-serialization/jamesmunns-postcard.md) | Compact no_std serde format with a stable wire spec; serializes 1.3x-12x faster than bincode 1.3 but deserializes about 1.14x slower on string-heavy data. | A | 🟡 Holds up in part |
| [**serde-zap (binary format for serde traits)**](binary-serialization/xangelix-serde-zap.md) | Binary format for plain serde derives that serializes 3x-12x faster than bincode 1.3 and about 2x faster than postcard, but deserializes owned data no faster. | A | 🟡 Holds up in part |
| [**serde_cbor (CBOR through serde, archived)**](binary-serialization/pyfisch-cbor.md) | Archived serde CBOR crate that still beat serde_json in 2026: 1.9x-2.4x faster serialize, 1.35x-2.9x faster deserialize, 1.3x-2x smaller output, but unmaintained since 2021. | A | 🟡 Holds up in part |
| [**speedy (binary serialization)**](binary-serialization/koute-speedy.md) | Fast custom-derive binary serializer, 3x-34x faster than bincode 1.3 to serialize, but unmaintained and dropped from the main benchmark. | A | 🟡 Holds up in part |
| [**data-rw (binary serializer)**](binary-serialization/luyikk-buffer.md) | bincode-like serde format and byte buffer that round-trips a six-character string about 1.35x faster than bincode 1.3 in its one published microbenchmark. | C | 🟡 Holds up in part |
| [**desse**](binary-serialization/devashishdxt-desse.md) | Derive-based binary encoding for fixed-size types that serialized a 6-byte struct in 1.6 ns against 20 ns for bincode. | C | 🟡 Holds up in part |
| [**Müsli (binary serialization)**](binary-serialization/udoprog-musli.md) | Serde-like binary serialization framework whose packed mode beats bincode 1 by 1.4x-21x; its default storage and wire formats are slower than bincode. | C | 🟡 Holds up in part |
| [**naumi (binary serialization format)**](binary-serialization/paradist-naumi.md) | Compact binary serializer: 4-17x faster than serde_cbor and simd-json on one integer struct, never compared with bincode. | C | 🟡 Holds up in part |
| [**NoProto (no_proto, mutable zero-copy serialization format)**](binary-serialization/only-cliches-noproto.md) | Schema-at-runtime binary format that edits fields in place: 2.3x bincode and about 24x serde_json on a one-field update, but 4.9x slower than bincode to encode or fully decode. | C | 🟡 Holds up in part |
| [**peek-poke (WebRender display-list serialization)**](binary-serialization/servo-webrender-peek-poke.md) | WebRender's fixed-layout "poke into a byte slice" serializer, benchmarked at about 11x faster than bincode serialization for one small struct. | C | 🟡 Holds up in part |
| [**scales / scale-serialization (dynamic SCALE codec, against scale-value)**](binary-serialization/virto-network-scales.md) | serde-based dynamic SCALE codec with a compact type registry: 1.7x faster than scale-value decoding to JSON; its 5x/27x headline compares unlike operations. | C | 🟡 Holds up in part |
| [**serde_avro_fast**](binary-serialization/ten0-serde-avro-fast.md) | Serde-native Avro (de)serializer that skips apache-avro's Value step; 11x to 20x faster decoding in its author's 2023 benchmark. | C | 🟡 Holds up in part |
| [**Tree-Buf (columnar self-describing serializer)**](binary-serialization/that3percent-tree-buf.md) | Self-describing columnar serializer that reports a 2x faster round trip than MessagePack and 10x faster than GeoJSON on its own data, with no published benchmark code. | C | 🟡 Holds up in part |
| [**borsh (Binary Object Representation Serializer for Hashing)**](binary-serialization/near-borsh-rs.md) | Canonical binary format from NEAR for hashing and consensus; benchmarks at the same speed as bincode 1.3, not faster. | A | ❌ Doesn't hold up |
| [**ciborium (CBOR through serde)**](binary-serialization/enarx-ciborium.md) | The most-used serde CBOR crate, but not faster than serde_json: it deserialized 1.12x-1.60x slower on all four benchmark datasets, with 1.3x-2x smaller output. | A | ❌ Doesn't hold up |
| [**DLHN (schemaless binary format, serde implementation)**](binary-serialization/otake84-dlhn.md) | Compact schemaless binary format claiming to be "blazing fast"; it was slower than bincode 1.3 on every dataset of the benchmark it cites, though 1.4x-1.6x smaller. | A | ❌ Doesn't hold up |
| [**flexbuffers (schema-less FlexBuffers through serde)**](binary-serialization/google-flatbuffers-flexbuffers.md) | Google's schema-less FlexBuffers format; through serde it wrote 1.1x-2.3x slower than serde_json and read about as fast, so it is no speed upgrade. | A | ❌ Doesn't hold up |
| [**nachricht (nachricht-serde self-describing binary format)**](binary-serialization/yasammez-nachricht.md) | Self-describing compact binary format whose stated goal of fast (de)serialization doesn't hold: it serialized slower than serde_json and up to 20x slower than bincode 1.3. | A | ❌ Doesn't hold up |
| [**cbor (rust-cbor)**](binary-serialization/burntsushi-rust-cbor.md) | BurntSushi's 2015 CBOR codec on rustc-serialize; its rough benchmark against JSON is mixed and the author marks the crate unmaintained. | C | ❌ Doesn't hold up |
| [**rawbson (zero-copy BSON documents)**](binary-serialization/jcdyer-rawbson.md) | Zero-copy BSON access, 18x to 39x faster than bson 1.1's Document for iteration and deep lookups; the bson crate has since absorbed the design as RawDocument. | C | ❌ Doesn't hold up |
| [**ZON (zon-lib zero-copy binary format, against JSON)**](binary-serialization/zaim-abbasi-zon.md) | Hand-laid-out zero-copy binary buffer whose '6.2x faster than JSON' compares reading fixed offsets with parsing JSON text; no comparison with rkyv, FlatBuffers or Cap'n Proto. | C | ❌ Doesn't hold up |
| [**membuffer (lazy flat memory buffer)**](binary-serialization/shadowitaly-membuffer.md) | Lazy length-prefixed buffer whose 7 ns vs 2.1 ms win over serde_json compares an unchecked pointer cast with a full JSON parse. | D | ❌ Doesn't hold up |

## [Base64, hex and encoding](base64-and-encoding/README.md)

**The default:** The base64 and hex crates.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**base32-simd**](base64-and-encoding/nugine-simd-base32-simd.md) | SIMD base32 codec measured 2-8.7x faster decoding and 1.8-5.1x faster encoding than data-encoding, but never published to crates.io. | A | ✅ Holds up |
| [**base64-codec (SIMD Base64 with MIME line wrapping)**](base64-and-encoding/pimalaya-base64-codec.md) | SIMD Base64 codec with MIME line handling: 12x to 34x the base64 crate on AVX-512 and about 8x on AVX2. | A | ✅ Holds up |
| [**const-hex**](base64-and-encoding/danipopes-const-hex.md) | Drop-in replacement for the hex crate with SIMD and const-eval, measured 6x-99x faster than hex and up to 158x faster than std formatting. | A | ✅ Holds up |
| [**faster-hex**](base64-and-encoding/nervosnetwork-faster-hex.md) | SIMD hex encoding and decoding, measured 6x-71x faster than the hex crate by a third party. | A | ✅ Holds up |
| [**muhex (SIMD hex encoding, against the hex crate)**](base64-and-encoding/cfcosta-muhex.md) | Nightly-only SIMD hex encoder/decoder: 100-200x faster than the hex crate on large buffers and 1.2-7.8x faster than faster-hex. | A | ✅ Holds up |
| [**quoted-printable-codec (SIMD quoted-printable for MIME)**](base64-and-encoding/pimalaya-quoted-printable-codec.md) | SIMD quoted-printable encoder and decoder: 10x to 63x the quoted_printable crate on AVX-512. | A | ✅ Holds up |
| [**yolow64 (SIMD Base64, against the base64 crate)**](base64-and-encoding/yolow92-yolow64.md) | SIMD Base64 codec that encoded and decoded 1 MiB about 10x faster than the base64 crate's default engine and 2x-2.5x faster than its SIMD engine on an AVX2 desktop, with strict RFC 4648 validation. | A | ✅ Holds up |
| [**base58-turbo**](base64-and-encoding/tee-git-com-hacer-bark-base58-turbo.md) | Safe-Rust base58 codec for any length and alphabet that takes ~80-95% less time per operation than bs58 (about 5x-20x) on 16-128 byte inputs in its own benchmark. | C | ✅ Holds up |
| [**base64 0.23 (Simd engine)**](base64-and-encoding/marshallpierce-rust-base64-simd-engine.md) | The base64 crate's own SIMD engine (0.23+): 3.7x faster encode and up to 7.1x faster decode than its scalar engine, if you opt in. | C | ✅ Holds up |
| [**base64-turbo (SIMD Base64 codec)**](base64-and-encoding/tee-git-com-hacer-bark-base64-turbo.md) | Base64 codec with runtime-dispatched AVX-512 VBMI, AVX2 and NEON kernels; 2-6x faster than the base64 crate's SIMD engine, level with C Turbo-Base64 on Zen 5. | C | ✅ Holds up |
| [**base85-simd**](base64-and-encoding/cipherstash-base85-simd.md) | SIMD RFC 1924 base85 codec, a drop-in for the base85 crate, that decodes about 9-10x and encodes 1.6-2.7x faster on buffers of 1 KiB and up. | C | ✅ Holds up |
| [**bs64 (SIMD Base64 encoding and decoding)**](base64-and-encoding/ozgb-bs64.md) | AVX2 Base64 codec about 5-6x faster than the base64 crate on one 2023 laptop benchmark. | C | ✅ Holds up |
| [**encodify (Base64, Base32 and quoted-printable)**](base64-and-encoding/stalwartlabs-encodify.md) | Mail-stack codec library (Base64, Base32, quoted-printable, RFC 2047, UTF-7, PEM) measured 9.6-11x faster than base64's default engine and 3.9-4.8x faster than data-encoding at Base32. | C | ✅ Holds up |
| [**five8 (base58 for 32- and 64-byte arrays)**](base64-and-encoding/kevinheavey-five8.md) | Firedancer's base58 algorithm for 32- and 64-byte arrays: 6.5-8.8x faster decoding and 9.6-27x faster encoding than bs58 in its own benchmark. | C | ✅ Holds up |
| [**hex-simd**](base64-and-encoding/nugine-simd-hex-simd.md) | SIMD hex encoder/decoder measured 18x-23x faster than the hex crate on 1-4 KiB inputs by its author. | C | ✅ Holds up |
| [**uuid 1.23.5+ (branchless hex parsing and formatting)**](base64-and-encoding/uuid-rs-uuid-hex-parsing.md) | uuid 1.23.5 replaced table-driven hex parsing with branchless auto-vectorized code: about half the instructions to parse a UUID string, no API change. | C | ✅ Holds up |
| [**vlen (length-prefixed varint, against LEB128)**](base64-and-encoding/harrychin-vlen.md) | Varint with the length in the first byte: bulk decode 2.5-14x faster than LEB128 on Apple silicon, byte-for-byte as compact below 2^28. | C | ✅ Holds up |
| [**varint-simd (SIMD LEB128 varints)**](base64-and-encoding/as-com-varint-simd.md) | SSSE3/AVX2 varint (LEB128) encoder and decoder measured 2x to 4x faster than prost's varint decoding, on x86_64 built with target-cpu only. | A | 🟡 Holds up in part |
| [**array-bytes (Hexify / Dehexify)**](base64-and-encoding/hack-ink-array-bytes.md) | Hex and byte-array helpers from the Substrate ecosystem; hex encoding 7.8x and decoding 4.8x faster than the hex crate, but well behind const-hex at encoding. | C | 🟡 Holds up in part |
| [**base100 (base💯 emoji encoding)**](base64-and-encoding/adamniederer-base100.md) | Encodes each byte as one emoji; it piped 247 MiB/s against GNU base64's 232 MiB/s, and 2.4x base64 with 2017 AVX2 code since replaced. | C | 🟡 Holds up in part |
| [**base64-simd**](base64-and-encoding/nugine-simd-base64-simd.md) | SIMD base64 encoder/decoder; 6x-8.5x faster than the base64 crate in 2023, a gap base64 0.23's own SIMD engine has mostly closed. | C | 🟡 Holds up in part |
| [**bs58 (Base58 codec)**](base64-and-encoding/nullus157-bs58-rs.md) | The most-used Rust Base58 codec: about 2.4x faster than the base58 crate at decoding and 10-40x faster than rust-base58, by its 2016 README; newer crates now beat it. | C | 🟡 Holds up in part |
| [**hyper64 (SIMD Base64 encoder/decoder)**](base64-and-encoding/glastor-core-hyper64.md) | SIMD Base64 crate with a base64::Engine-compatible API, measured 3-4x faster than the base64 crate's 0.22 scalar engine, but not against base64 0.23's own SIMD engine or other SIMD crates. | C | 🟡 Holds up in part |
| [**rbase64**](base64-and-encoding/uhmarcel-rbase64.md) | Base64 crate whose 4x to 5x wins over base64 0.20 on large buffers come from rayon multithreading; below 128 KiB, single-threaded, it is 1.2x to 4.5x faster. | C | 🟡 Holds up in part |
| [**simd-yenc (yEnc decoding and CRC-32, against rapidyenc)**](base64-and-encoding/infinidysk-simd-yenc.md) | Pure-Rust port of rapidyenc's SIMD yEnc decoder with the same output; its README reports 1.6x-2x rapidyenc's decode speed, from a harness that is not published. | C | 🟡 Holds up in part |
| [**vb64**](base64-and-encoding/mcy-vb64.md) | Portable-SIMD base64 codec; 2x to 2.5x faster decoding than base64 on Zen 2 with AVX2, even with SSSE3 only; nightly-only and unmaintained. | C | 🟡 Holds up in part |
| [**corncobs (COBS encoder and decoder)**](base64-and-encoding/cbiffle-corncobs.md) | Small no_std COBS codec that its author measured at about 60x faster decode and 3x faster encode than postcard-cobs in 2022. | D | 🟡 Holds up in part |
| [**fast32 (base32/base64 for integers, UUIDs and bytes)**](base64-and-encoding/rogusdev-fast32.md) | Integer-aware Crockford base32/base64 claiming 15-100% over crockford and data-encoding, without published numbers. | D | 🟡 Holds up in part |
| [**uuidtoa (hyphenated UUID printing to io::Write)**](base64-and-encoding/jwilm-uuidtoa.md) | 2018 crate that printed hyphenated UUIDs about 10x faster than uuid 0.6's Display; uuid 1.x now does the same itself, and uuidtoa only works with uuid <= 0.6. | C | ❌ Doesn't hold up |

## [QR code generation](qr-codes/README.md)

**The default:** The qrcode crate.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**fast_qr (QR code generator)**](qr-codes/erwanvivien-fast-qr.md) | QR code generator that built codes 6.51x to 7.85x faster than the qrcode crate in its own 2022 criterion run. | C | ✅ Holds up |

## [Bitfield structs](bitfields/README.md)

**The default:** Hand-written shift-and-mask accessors over a byte array (or the bitfield crate's macros).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**modular-bitfield (#[bitfield] macro)**](bitfields/modular-bitfield-modular-bitfield.md) | Attribute macro that generates bitfield structs and accessors; its benchmarks show the generated getters and setters running at the same speed as hand-written shift-and-mask code. | C | ✅ Holds up |

## [Scientific data formats (HDF5, NetCDF)](scientific-data/README.md)

**The default:** The HDF5 C library (libhdf5) through hdf5-rust, h5py or netCDF4.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**zarrs (Zarr V3 in Rust, and its zarr-python codec pipeline)**](scientific-data/zarrs-zarrs.md) | A Rust implementation of Zarr V3 whose tools read a 2 GB array 2x to 4.5x and round-trip it 5x to 9x faster than zarr-python, with a drop-in codec pipeline that brings part of that to zarr-python. | A | ✅ Holds up |
| [**hidefix (concurrent HDF5/NetCDF4 reader)**](scientific-data/gauteh-hidefix.md) | A thread-safe HDF5/NetCDF4 reader that indexes chunks once; about 1.7x native HDF5 sequentially and about 26x with 8 concurrent reader threads. | C | ✅ Holds up |
| [**WFDB-x Rust implementation (wfdbx, PhysioNet WFDB reader/writer)**](scientific-data/alphanumericslab-wfdb-x.md) | Rust WFDB library from WFDB-x reads ECG records 2.0-6.9x faster than PhysioNet's C library thanks to block reading, but is slower than C at writing records and reading annotations. | A | 🟡 Holds up in part |

## [Numbers to and from text](numbers-to-and-from-text/README.md)

**The default:** std's Display/format! and str::parse.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**ryu (Ryū float-to-string)**](numbers-to-and-from-text/dtolnay-ryu.md) | Ryū shortest float-to-string: 2.2x-2.4x faster than std's float Display, now overtaken by zmij. | A | ✅ Holds up |
| [**std float parsing (Eisel-Lemire, Rust 1.55)**](numbers-to-and-from-text/std-num-f64-from-str.md) | Since Rust 1.55, str::parse::<f64> uses Eisel-Lemire and runs within about 1.2x of fast-float, down from 7x-8x behind. | A | ✅ Holds up |
| [**zmij (Żmij float-to-string)**](numbers-to-and-from-text/dtolnay-zmij.md) | Rust port of Victor Zverovich's Żmij float printer: 8x-11x faster than std's float Display and about 4x faster than ryu. | A | ✅ Holds up |
| [**b10 (fixed-exponent decimal numbers, formatting and parsing against std)**](numbers-to-and-from-text/pascaldekloe-b10.md) | Decimal counts with compile-time exponents whose Display and FromStr run 1.2-3x faster than formatting u64 or parsing f64. | C | ✅ Holds up |
| [**std integer to_string without the Formatter (Rust 1.89)**](numbers-to-and-from-text/std-fmt-integer-to-string.md) | Since Rust 1.89, integer .to_string() formats into a stack buffer and allocates the String once, skipping the Formatter: about 2x faster for 16- to 128-bit types. | C | ✅ Holds up |
| [**writeable (ICU4X Display alternative with length hints)**](numbers-to-and-from-text/unicode-org-icu4x-writeable.md) | Display-like trait with an exact length hint, so to_string allocates once; 1.2x to 2.5x faster than Display::to_string for composite messages. | C | ✅ Holds up |
| [**atoi_simd (integer parsing)**](numbers-to-and-from-text/rodmitry-atoi-simd.md) | SIMD &[u8]-to-integer parser, 1.7x-4.3x faster than str::parse::<u64>() when built with SSE4.1/AVX2 target features. | A | 🟡 Holds up in part |
| [**dtoa (Grisu2 float-to-string)**](numbers-to-and-from-text/dtolnay-dtoa.md) | Rust port of Milo Yip's Grisu2 dtoa.h: 1.4x-1.7x faster than std's float Display, the slowest of the alternatives in dtoa-benchmark. | A | 🟡 Holds up in part |
| [**fast-float2 (maintained fork of fast-float)**](numbers-to-and-from-text/alexhuszagh-fast-float-rust.md) | Patched fork of fast-float: 1.02x-1.35x faster than std's float parsing on typical data and slower on big integer-valued floats; worth it for its byte-slice and partial-parse API, not for speed. | A | 🟡 Holds up in part |
| [**lexical-core (number parsing and formatting)**](numbers-to-and-from-text/alexhuszagh-rust-lexical.md) | Configurable number parsing and formatting; 2.8x faster than std at printing floats, but no longer the fastest and only 1.1x-1.5x ahead at parsing. | A | 🟡 Holds up in part |
| [**parseint (Rust port of the faster-integer-parsing tricks)**](numbers-to-and-from-text/pickfire-parseint.md) | Demo of fixed-width integer parsing tricks: 16 digits in 1-6 ns vs 17-23 ns for str::parse, by skipping validation and assuming exactly 16 digits. | A | 🟡 Holds up in part |
| [**teju (Tejú Jaguá float-to-string)**](numbers-to-and-from-text/andrepd-teju-jagua-rs.md) | Rust port of Cassio Neri's Tejú Jaguá float printer: 3.2x-3.4x faster than std's float Display and 1.4x faster than ryu, but behind zmij. | A | 🟡 Holds up in part |
| [**ufmt (μfmt, small core::fmt alternative)**](numbers-to-and-from-text/japaric-ufmt.md) | Panic-free, dyn-free replacement for core::fmt's write! and Debug; about 5.9x less flash for integer formatting, with speed gains mostly on constant arguments. | B | 🟡 Holds up in part |
| [**fast_fmt (statically dispatched formatting, against core::fmt)**](numbers-to-and-from-text/kixunil-fast-fmt.md) | A generic, statically dispatched alternative to core::fmt that wrote two strings into a String 4.7x faster than write! in its only benchmark. | C | 🟡 Holds up in part |
| [**float_fast_print (early Ryu port)**](numbers-to-and-from-text/peter-bertok-float-fast-print.md) | Safe-Rust port of Ryu shortest float printing, about 4x faster than std's f32 formatting on its one benchmark value; superseded by the ryu crate. | C | 🟡 Holds up in part |
| [**human-units (integer-only human-readable sizes and durations)**](numbers-to-and-from-text/igankevich-human-units.md) | Integer-only size/duration formatting, 3.6-6.7x faster than human_bytes and human-repr in a single-input benchmark from an old release. | C | 🟡 Holds up in part |
| [**hybrid-format (hformat!, against std format!)**](numbers-to-and-from-text/horacehoff-hybrid-format.md) | format! alternative that folds constant arguments at compile time; 3.25x-8.12x faster than format! in its own benchmarks, but its float output differs from std's. | C | 🟡 Holds up in part |
| [**ipv4-display (Display for Ipv4Addr)**](numbers-to-and-from-text/crates-io-crates-ipv4-display.md) | Wrapper type that formats an Ipv4Addr through a hand-written digit loop, measured 2.6x to 3.4x faster than std's Display on Rust 1.59. | C | 🟡 Holds up in part |
| [**atoi_radix10 (SWAR base-10 integer parsing)**](numbers-to-and-from-text/gilescope-atoi-radix10.md) | A 2021 SWAR integer parser that claims about a third faster than std for u16-u64 and many times faster for u128, with no published measurements. | D | 🟡 Holds up in part |
| [**itoa (integer-to-string)**](numbers-to-and-from-text/dtolnay-itoa.md) | Integer-to-decimal formatting without core::fmt::Formatter; std 1.98's NumBuffer::format_into now offers the same path built in. | D | 🟡 Holds up in part |
| [**itoap (SSE2 integer-to-string)**](numbers-to-and-from-text/kogia-sima-itoap.md) | SSE2 integer formatter that writes straight into a Vec, String or raw pointer; chart-only claims of beating itoa and std, from an unmaintained crate. | D | 🟡 Holds up in part |
| [**fast-float (Eisel-Lemire float parsing)**](numbers-to-and-from-text/aldanor-fast-float-rust.md) | Port of Lemire's fast_float that beat std's float parsing 2-8x on Rust 1.49; std absorbed the algorithm in 1.55 and the gap is now 1.0x-1.3x. | A | ❌ Doesn't hold up |

## [Parsers and CSV](parsers-and-csv/README.md)

**The default:** The csv crate, nom, and hand-written str::split parsing.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**astral-ini (Astral's INI parser for Python packaging, used by uv)**](parsers-and-csv/astral-sh-astral-ini.md) | Astral's INI parser for Python packaging files: about 8x faster than the configparser crate. | A | ✅ Holds up |
| [**astral-mail-headers (Astral's METADATA/PKG-INFO/WHEEL header parser, used by uv)**](parsers-and-csv/astral-sh-astral-mail-headers.md) | Astral's parser for Python package metadata headers: 3x to 20x faster than mailparse. | A | ✅ Holds up |
| [**fluent-uri (RFC 3986/3987 URI and IRI parser)**](parsers-and-csv/yescallop-fluent-uri-rs.md) | A zero-copy RFC 3986/3987 URI parser that parses and normalizes the top-100 URL list 1.75x faster than the url crate in its author's benchmark, though slower than ada-url. | A | ✅ Holds up |
| [**nodejs-semver (npm-compatible SemVer)**](parsers-and-csv/cijiugechu-nodejs-semver.md) | npm-style semver version and range parser for Rust package tooling; 2x to 25x faster than the node-semver crate it forked from, and 1.2x to 2.5x faster than vlt's semantic-versions. | A | ✅ Holds up |
| [**oxslt (XSLT 1.0 processor, against xsltproc)**](parsers-and-csv/pernilsson1980-oxslt.md) | Memory-safe drop-in for xsltproc (XSLT 1.0) with byte-identical output that was 1.1x-3.9x faster and used about half the memory on 15 workloads. | A | ✅ Holds up |
| [**pgtk-sql (pure-Rust PostgreSQL parser, against sqlparser-rs and pg_query.rs)**](parsers-and-csv/freshtonic-pgtk.md) | Pure-Rust PostgreSQL parser matching PostgreSQL's grammar on 43,474 regression statements; 1.8x faster than sqlparser-rs, 2.35x faster than pg_query.rs's Protobuf AST, half PostgreSQL's C speed. | A | ✅ Holds up |
| [**Uppsala**](parsers-and-csv/kushaldas-uppsala.md) | Zero-dependency pure-Rust XML parser with DOM, XPath 1.0 and XSD 1.1 validation that parses 8x to 16x faster than libxml2 in its own harness. | A | ✅ Holds up |
| [**ada-url (Rust bindings to the Ada C++ URL parser)**](parsers-and-csv/ada-url-rust.md) | Rust bindings to Ada, the WHATWG URL parser in Node.js; its own benchmarks parse URLs 3.7x to 5.9x faster than the url crate. | C | ✅ Holds up |
| [**bitter (bit reader)**](parsers-and-csv/nickbabcock-bitter.md) | Bit reader 2x to 19x faster than bitstream-io and bitreader on small reads; only bitbuffer keeps up, and it wins at 57 to 63 bits. | C | ✅ Holds up |
| [**buf-ref-reader**](parsers-and-csv/vthriller-rust-buf-ref-reader.md) | Growable buffered reader that returns borrowed &[u8] lines and read lines 1.9x faster than std's BufReader::read_until. | C | ✅ Holds up |
| [**ini_core (streaming INI parser)**](parsers-and-csv/casualx-ini-core.md) | Streaming, zero-allocation INI tokenizer; 19x to 33x faster than configparser and 3x to 18x faster than the streaming light_ini in the author's 2021 runs. | C | ✅ Holds up |
| [**lazycsv (lazy SIMD CSV parser, against the csv crate)**](parsers-and-csv/contentstech-com-crates-lazycsv.md) | Zero-copy, lazily-dequoting SIMD CSV parser: about 17% faster than the csv crate on unquoted data, 1.7-2.3x slower when cells are quoted. | C | ✅ Holds up |
| [**pg_raw_parse (PostgreSQL parser over libpg_query's C structs, against pg_query.rs)**](parsers-and-csv/pgdogdev-pg-raw-parse.md) | PgDog's PostgreSQL parser binding that skips libpg_query's Protobuf layer: 18x-59x faster parsing and 15x-18x faster deparsing than pg_query.rs, but normalization is only about 1.3x faster. | C | ✅ Holds up |
| [**rlibphonenumber (libphonenumber port)**](parsers-and-csv/vloldik-rlibphonenumber.md) | A Rust port of Google's libphonenumber that parses numbers about 4.5x faster than the C++ library with RE2 and 3x faster than the phonenumber crate, by its own benchmarks. | C | ✅ Holds up |
| [**roxmltree (read-only XML tree)**](parsers-and-csv/razrfalcon-roxmltree.md) | Read-only XML DOM that its author measured 8x-14x faster than xmltree and 2x-3.5x faster than libxml2 at building a tree. | C | ✅ Holds up |
| [**serde_bibtex (BibTeX deserializer)**](parsers-and-csv/autobib-serde-bibtex.md) | Serde BibTeX deserializer: 1.2x biblatex on raw parsing, ~4.5x biblatex/nom-bibtex for fully expanded entries. | C | ✅ Holds up |
| [**simd-csv (SIMD CSV reader)**](parsers-and-csv/medialab-simd-csv.md) | CSV reader that pairs a state machine with SIMD byte searching; its author measures up to 4x-6x over the csv crate on long-cell data. | C | ✅ Holds up |
| [**ua-parser (uap-rust user-agent parser)**](parsers-and-csv/ua-parser-uap-rust-ua-parser.md) | The ua-parser project's official Rust user-agent parser; on the same data it ran about 2.5x faster than uap-cpp in the README's single M1 Pro runs. | C | ✅ Holds up |
| [**blazing-smtlib (SMT-LIB 2 parser)**](parsers-and-csv/onderjan-blazing-smtlib.md) | Zero-dependency Rust SMT-LIB 2 parser; in its paper at least 2.5x faster than the best existing parser on every corpus file and over 6x on the geometric mean. | D | ✅ Holds up |
| [**csimdv (SIMD CSV tokenizer with carry-less-multiply quote masks, against csv and simd-csv)**](parsers-and-csv/juliusgeo-csimdv-rs.md) | Experimental SIMD CSV splitter using simdjson's carry-less-multiply quote trick: about 2x simd-csv's zero-copy reader; the 5-7x over csv uses its allocating records() path. | A | 🟡 Holds up in part |
| [**chumsky (parser combinators)**](parsers-and-csv/codeberg-org-zesterer-chumsky.md) | Parser combinator library built for error recovery; 1.4x faster than nom 8 in a third-party run, and 2.5x faster than nom 7 in its own table. | B | 🟡 Holds up in part |
| [**quick-xml (streaming XML reader)**](parsers-and-csv/tafia-quick-xml.md) | Pull-based XML reader and writer, 7.7x-19x faster than xml-rs in a 2023 third-party run; its own 50x figure is from 2019. | B | 🟡 Holds up in part |
| [**crabrl (XBRL parser, against Arelle)**](parsers-and-csv/stefanoamorelli-crabrl.md) | Fast XBRL fact parser whose 50-150x over Arelle includes Python start-up; the marginal parsing gap is about 45x for a parser that does far less than Arelle. | C | 🟡 Holds up in part |
| [**csv-line (deserialize one CSV line, against the csv and csv-core crates)**](parsers-and-csv/imbolc-csv-line.md) | Deserializes a single CSV line into a serde type without building a csv::Reader; 73x faster only against creating a reader per line. | C | 🟡 Holds up in part |
| [**csv-split (pranavmk98)**](parsers-and-csv/pranavmk98-csv-split.md) | Small multithreaded CSV splitter from a 2020 Show HN that split a 125 MB file in 0.43 s against 0.67 s for xsv. | C | 🟡 Holds up in part |
| [**dummy_xml (non-validating XML DOM parser)**](parsers-and-csv/vietanhto-dummy-xml.md) | Small pugixml-style XML DOM parser from 2018; 13x to 21x faster than xml-rs in its own run but no faster than quick-xml, and it decodes no entities. | C | 🟡 Holds up in part |
| [**MPL FastParse (mpl-macro static parser codegen)**](parsers-and-csv/kurotakazuki-mpl.md) | Single-rule-form parsing language whose FastParse derive generates recognizers up to 2.5x faster than peg and far faster than pest, but its token-producing parsers are only on par with pest. | C | 🟡 Holds up in part |
| [**Paguroidea (pag, Flap-style fused lexer-parser generator)**](parsers-and-csv/schrodingerzhu-paguroidea.md) | Parser generator that fuses lexing into parsing (Flap's DGNF); about 5-6x faster than pest on CSV and JSON, but behind the csv crate and serde_json on most inputs, nightly-only and abandoned. | C | 🟡 Holds up in part |
| [**pg_query.rs, PgDog fork (parse_raw / deparse_raw)**](parsers-and-csv/pgdogdev-pg-query-rs.md) | Fork of pg_query.rs that converts PostgreSQL parse trees between C and Rust structs directly instead of through Protobuf; reported 5x faster parsing and 10x faster deparsing in an unspecified build. | C | 🟡 Holds up in part |
| [**quick-m3u8 (HLS playlist reader/writer, against m3u8-rs and hls_m3u8)**](parsers-and-csv/therealrobg-m3u8.md) | Line-oriented, zero-copy HLS playlist reader/writer, 2.5-3.5x faster than m3u8-rs and hls_m3u8 on a delta-update task those crates cannot fully express. | C | 🟡 Holds up in part |
| [**quick-xml (serde deserializer)**](parsers-and-csv/tafia-quick-xml-serde.md) | serde support built on quick-xml's reader, about 10x faster than serde-xml-rs in its author's 2019 benchmark; no newer numbers. | C | 🟡 Holds up in part |
| [**sax-wasm (streaming XML/HTML/JSX parser in WebAssembly, against sax-js and saxes)**](parsers-and-csv/justinwilaby-sax-wasm.md) | Rust SAX parser compiled to WebAssembly for XML, HTML and JSX; 4x faster than sax-js on a 3 MB file in its own benchmark, measured with no events subscribed. | C | 🟡 Holds up in part |
| [**simdxml**](parsers-and-csv/simdxml-simdxml.md) | SIMD XML parser that builds a flat structural index with XPath 1.0; up to 4x faster than quick-xml on attribute-heavy files, near parity on text-heavy ones. | C | 🟡 Holds up in part |
| [**whitehole (parser combinators)**](parsers-and-csv/discretetom-whitehole.md) | Parser-combinator library that lexed JSON about 3.3x faster than nom in its author's benchmark, but parsed it slightly slower. | C | 🟡 Holds up in part |
| [**winnow (parser combinators)**](parsers-and-csv/winnow-rs-winnow.md) | Fork of nom that parsed canada.json 2.5x faster and built 3x faster than nom 8 in its author's comparison suite. | C | 🟡 Holds up in part |
| [**woothee (user-agent parser)**](parsers-and-csv/woothee-woothee-rust.md) | Rust port of Project Woothee's rule-based user-agent parser; its bench is about 185x faster than uaparser per parse, but woothee extracts far less. | C | 🟡 Holds up in part |
| [**xml-doc (read-modify-write XML tree, against xmltree, minidom and roxmltree)**](parsers-and-csv/bluegreenmagick-xml-doc.md) | quick-xml-based mutable XML tree with UTF-16 support; faster than minidom, but its 64x win over xmltree comes from parsing an unbuffered File. | C | 🟡 Holds up in part |
| [**xmloxide (pure-Rust libxml2 reimplementation)**](parsers-and-csv/jonwiggins-xmloxide.md) | Memory-safe Rust rewrite of libxml2; parses at roughly libxml2's speed (3-13% slower on most documents) and serializes 1.5x-2.4x faster. | C | 🟡 Holds up in part |
| [**edit-xml (editable XML DOM, against minidom, roxmltree and xmltree)**](parsers-and-csv/wyatt-herkamp-edit-xml.md) | Editable XML tree forked from xml-doc; its README speed table is xml-doc's 2021 numbers relabelled, where roxmltree was already as fast or faster. | D | 🟡 Holds up in part |
| [**rtf-parser (RTF lexer and parser)**](parsers-and-csv/d0rianb-rtf-parser.md) | Dependency-free RTF 1.9 lexer and parser; a 2024 quick test had it lex and parse a 500 kB file in 7 ms vs 13 ms for rtf-grimoire's lexer alone. | D | 🟡 Holds up in part |
| [**quick-csv**](parsers-and-csv/tafia-quick-csv.md) | 2015 CSV reader that beat csv 0.14 by about 1.7x; never compared with the csv 1.x rewrite and unmaintained since 2016. | C | ❌ Doesn't hold up |
| [**rpsl-rs (Routing Policy Specification Language parser)**](parsers-and-csv/marvinvogt-rpsl-rs.md) | Zero-copy RPSL parser whose 130-250x claim times other parsers' interpreter and JVM start-up. | C | ❌ Doesn't hold up |
| [**semver_rs**](parsers-and-csv/gngeorgiev-semver-rs.md) | Regex-based port of node-semver that parses npm ranges 3.9x faster than node-semver but 30x slower than the semver crate. | C | ❌ Doesn't hold up |
| [**url-wasm (WHATWG URL parser in Rust for Node.js via WebAssembly)**](parsers-and-csv/anonrig-url.md) | Rust/WebAssembly WHATWG URL parser prototype for Node.js that measured 27-95% slower than Node's built-in URL classes and was abandoned. | C | ❌ Doesn't hold up |

## [Dates and times](dates-and-times/README.md)

**The default:** chrono (marked unmaintained by RustSec in September 2026, which recommends jiff or time).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**datealgo (low-level Gregorian date and Unix time conversion algorithms)**](dates-and-times/nakedible-datealgo-rs.md) | Neri-Schneider date algorithms as plain functions: 2-5x faster than chrono's and time's internal conversions in nanosecond micro-benchmarks. | C | ✅ Holds up |
| [**jiff (datetime parsing and printing)**](dates-and-times/burntsushi-jiff.md) | Time-zone-aware datetime library whose own benchmarks parse about 3x and print 2.4x to 13x faster than chrono; chrono still wins some date arithmetic. | C | ✅ Holds up |
| [**ms-converter**](dates-and-times/mnwa-ms.md) | Hand-written parser for human durations like "1d" or "1.5h" that benchmarks 11,191x faster than the regex-per-call ms crate. | A | 🟡 Holds up in part |
| [**fastemporal (Luxon-style datetimes with Temporal types, against Luxon)**](dates-and-times/baselashraf81-fastemporal.md) | Luxon-like datetime API with TC39 Temporal types for Rust; its 7-216x is measured against Luxon on Node, not against chrono or jiff. | C | 🟡 Holds up in part |
| [**heca**](dates-and-times/heca-project-heca.md) | Hebrew calendar CLI that listed 17,000 years of holidays 1.2-1.6x faster than hebcal on one core. | C | 🟡 Holds up in part |
| [**humantime (RFC 3339 timestamps and human-readable durations)**](dates-and-times/chronotope-humantime.md) | RFC 3339 timestamps and "15days 2min" durations; its 8x-10x lead over chrono was measured against chrono 0.4.0 in 2018, and the crate is now unmaintained. | C | 🟡 Holds up in part |
| [**simple-datetime-rs (lightweight date and time library)**](dates-and-times/crates-io-crates-simple-datetime-rs.md) | Small date/time crate whose 17x-faster-than-chrono parsing figure skips validation chrono performs; on full RFC 3339 datetimes it reports 1.3x. | C | 🟡 Holds up in part |
| [**speedate (RFC 3339 / ISO 8601 parser)**](dates-and-times/pydantic-speedate.md) | Lax RFC 3339 parser from pydantic: 9 ns vs 182 ns for chrono in 2022, measured before chrono rewrote its RFC 3339 parser twice. | C | 🟡 Holds up in part |
| [**tzfile**](dates-and-times/kennytm-tzfile.md) | chrono TimeZone backed by the system tz database that converted local time to UTC 2.1x faster than chrono-tz in 2019. | C | 🟡 Holds up in part |

## [YAML and TOML](yaml-and-toml/README.md)

**The default:** serde_yaml (deprecated) and the toml crate.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**ayaml (pure-Rust YAML 1.2.2 parser and Serde layer, against yaml-serde)**](yaml-and-toml/git-zeropier-com-zeropier-ayaml.md) | Safe, pure-Rust YAML 1.2.2 library with Serde support that parses to a Value tree 4.2x faster than yaml-serde and streams events 2.9x faster than C libyaml. | A | ✅ Holds up |
| [**noyalib (YAML 1.2 with serde)**](yaml-and-toml/sebastienrousseau-noyalib.md) | Pure-Rust YAML 1.2 library with serde and a lossless CST; parses 1.5x-2.8x faster than serde_yaml_ng and 2.5x-3.3x faster than serde-saphyr in its own runs. | A | ✅ Holds up |
| [**toml 0.9: new toml_parser-based parser**](yaml-and-toml/toml-rs-toml.md) | toml 0.9 rewrote the default TOML crate's parser; its maintainer measured a large Cargo.toml parsing 1.7x faster than the toml_edit path toml 0.8 used. | C | ✅ Holds up |
| [**serde-saphyr (serde YAML deserializer)**](yaml-and-toml/bourumir-wyngs-serde-saphyr.md) | Pure-Rust serde YAML deserializer, 1.4x-1.5x faster than the deprecated serde_yaml on one generated document in its author's benchmark. | A | 🟡 Holds up in part |

## [HTML and Markdown](html-and-markdown/README.md)

**The default:** html5ever/scraper for HTML, pulldown-cmark for Markdown.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**astral-html (Astral's HTML tokenizer and document parser, used by uv)**](html-and-markdown/astral-sh-astral-html.md) | Astral's HTML parser for uv: about 10x faster than scraper and 1.5x to 2.6x faster than tl at extracting links. | A | ✅ Holds up |
| [**ferromark (Markdown to HTML)**](html-and-markdown/sebastian-software-ferromark.md) | Arena-based CommonMark and GFM renderer that its authors measured at 2.35x-2.72x pulldown-cmark's throughput and 5x-7x comrak's. | A | ✅ Holds up |
| [**pulldown-cmark (CommonMark pull parser)**](html-and-markdown/pulldown-cmark-pulldown-cmark.md) | Rust's default CommonMark parser: renders Markdown to HTML 1.05x-1.8x faster than md4c (C) and about 3.8x faster than comrak, though ferromark is now 2.3x-2.7x faster still. | A | ✅ Holds up |
| [**pyromark (Markdown to HTML, Python package)**](html-and-markdown/monosans-pyromark.md) | pulldown-cmark for Python; renders Markdown to HTML 86-367x faster than the pure-Python parsers (mistune, markdown-it-py, Markdown) and 2.6x faster than cmarkgfm. | A | ✅ Holds up |
| [**rsdom (jsdom fork with an html5ever core as a native addon or WebAssembly, against jsdom and happy-dom)**](html-and-markdown/sagiereder-rsdom.md) | Drop-in jsdom fork with an html5ever core (native or WebAssembly) and cached selectors and styles: 4.3x faster than jsdom and 3.7x than happy-dom over 47 scenarios. | A | ✅ Holds up |
| [**Rusteerio (Cheerio API on a Rust core)**](html-and-markdown/context-dot-dev-rusteerio.md) | Drop-in Cheerio replacement whose parsing, selectors and serialization run in Rust; about 4x Cheerio's single-core extraction rate, 2.2x on a fuller pipeline. | A | ✅ Holds up |
| [**html-scrub (HTML sanitizing and HTML-to-Markdown for JavaScript runtimes)**](html-and-markdown/imnitish-dev-html-scrub.md) | Rust (ammonia and htmd) HTML sanitizer and HTML-to-Markdown converter for JavaScript that measured 1.5x-2x faster than sanitize-html and 4x-8x faster than turndown on real pages. | C | ✅ Holds up |
| [**MarkupEver (HTML and XML parsing, Python package)**](html-and-markdown/awolverp-markupever.md) | An html5ever-based HTML/XML parser for Python; 7.3x faster parsing and about 10x faster CSS selection than BeautifulSoup, but slower than lxml/Parsel by its own numbers. | C | ✅ Holds up |
| [**sparkdown (CommonMark renderer in Rust, WebAssembly build against markdown-it and marked)**](html-and-markdown/momiji-rs-sparkdown.md) | Zero-dependency CommonMark renderer in Rust whose SIMD WebAssembly build rendered the 198 KB CommonMark spec 5.0x faster than markdown-it and 5.7x faster than marked in Node. | C | ✅ Holds up |
| [**html5ever (Servo's HTML5 parser)**](html-and-markdown/servo-html5ever.md) | Servo's spec-compliant HTML5 parser: the README's C-like speed held against Gumbo (1.36x faster) but not MyHTML (6.2x slower) in the only C comparison, from 2016. | B | 🟡 Holds up in part |
| [**lol_html (streaming HTML rewriter)**](html-and-markdown/cloudflare-lol-html.md) | Cloudflare's spec-following streaming HTML rewriter; a 2022 third-party run had it 4x-7.9x faster than html5ever's tokenizer with nothing to rewrite. | B | 🟡 Holds up in part |
| [**DOMOxide (HTML sanitizer in Rust/WebAssembly, against DOMPurify on jsdom)**](html-and-markdown/ppmpreetham-domoxide.md) | Rust/html5ever HTML sanitizer in WebAssembly with a DOMPurify-compatible API; ~21-150x faster than DOMPurify, but only against DOMPurify running on jsdom in Node. | C | 🟡 Holds up in part |
| [**html-to-markdown-rs (Kreuzberg/Xberg HTML to Markdown converter)**](html-and-markdown/xberg-io-html-to-markdown.md) | Rust rewrite of a markdownify-derived Python converter; much faster than its Python v1 and than Turndown, but several times slower than mdream in mdream's benchmark. | C | 🟡 Holds up in part |
| [**markdown-it-pyrs (Markdown parsing, Python package)**](html-and-markdown/chrisjsewell-markdown-it-pyrs.md) | A Python interface to markdown-it.rs; about 20x faster than markdown-it-py on the CommonMark spec, but beta, with wheels only up to CPython 3.12. | C | 🟡 Holds up in part |
| [**mdream (HTML to Markdown, Rust engine)**](html-and-markdown/harlan-zw-mdream.md) | HTML-to-Markdown converter with a single-pass Rust engine; 6x to 10x faster than htmd and html2md in its own tables, but the "fastest" claim skips fast_html2md. | C | 🟡 Holds up in part |
| [**meon-md (meon flat parsing engine)**](html-and-markdown/vgnapuga-meon.md) | A declarative flat-parsing engine whose Markdown-subset parser reads input 3x-12x faster than pulldown-cmark, but is not CommonMark and builds no tree. | C | 🟡 Holds up in part |
| [**readabilityrs (Rust port of Mozilla Readability)**](html-and-markdown/theiskaa-readabilityrs.md) | Rust port of Firefox Reader View's article extractor; 1.3x to 3.6x faster than Readability.js on pages over about 140 KB, but up to 3.7x slower on small pages. | C | 🟡 Holds up in part |
| [**scrape-rs (scrape-core)**](html-and-markdown/bug-ops-scrape-rs.md) | HTML parsing and CSS-selector library for Rust, Python and Node; claims 2-3x faster parsing than Rust parsers, but only its Python comparisons come with code. | C | 🟡 Holds up in part |
| [**tl (non-spec-compliant HTML DOM parser)**](html-and-markdown/y21-tl.md) | Zero-copy HTML DOM parser that built a tree about 10x faster than html5ever tokenized the same page in its author's 2022 run, by not following the HTML spec. | C | 🟡 Holds up in part |
| [**rushdown (CommonMark/GFM parser and renderer)**](html-and-markdown/yuin-rushdown.md) | goldmark's author's extensible Markdown parser; its README shows it beating pulldown-cmark, but the pulldown-cmark timing also includes a comrak render. | C | ❌ Doesn't hold up |
| [**MetaOxide (Rust HTML metadata extractor with Python bindings, against BeautifulSoup)**](html-and-markdown/yfedoseev-meta-oxide.md) | Rust metadata extractor claiming 233x over BeautifulSoup with no benchmark code, an implausible 8.5 GB/s parse rate and contradictory million-page figures. | D | ❌ Doesn't hold up |

## [Schema validation](schema-validation/README.md)

**The default:** The jsonschema crate (valico before it).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**jsonschema (JSON Schema validator, compiled Validator)**](schema-validation/stranger6667-jsonschema.md) | The most used Rust JSON Schema validator; its own suite validates 4.3x-114x faster than boon and 112x-1,843x faster than valico, with outliers above 450x from targeted optimizations. | C | ✅ Holds up |

## [JSON querying (jq filters and JSONPath)](json-querying/README.md)

**The default:** jq (the C command-line tool, 1.7+).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**jmespath-rs (JMESPath queries, Python package)**](json-querying/brixtonpham-jmespath-rs.md) | A Rust drop-in for Python's jmespath; 6.9-14.3x faster queries on AWS and Kubernetes payloads, and 2.9-7.4x faster on raw JSON bytes, in its own benchmark. | C | ✅ Holds up |
| [**jql (JSON query tool)**](json-querying/yamafaktory-jql.md) | A JSON query tool in Rust with a smaller selector language than jq's; its CI benchmark picks fields out of a 61 MB file 8.7x faster than jq, with no difference on tiny inputs. | C | ✅ Holds up |
| [**jsonata-core (JSONata engine)**](json-querying/txjmb-jsonata-core.md) | Rust JSONata engine passing all 2013 reference tests; 3.5x-35x faster than jsonata-js on compiled expressions in its own benchmarks. | C | ✅ Holds up |
| [**jaq (jq clone in Rust)**](json-querying/01mf02-jaq.md) | A jq clone in Rust; its own benchmarks beat jq 1.8.1 on 23 of 30 interpreter-heavy filters, up to about 15x, but lose on 7 and match it on startup. | A | 🟡 Holds up in part |
| [**jsongrep (jg, DFA-based JSON path search)**](json-querying/micahkepe-jsongrep.md) | grep-like JSON path search compiled to a DFA; about 1.8x faster than the jaq library on simple paths over a 190 MB file and 21x on recursive search, but it is a search tool, not a jq replacement. | A | 🟡 Holds up in part |
| [**Jetro (JSON query and transform engine)**](json-querying/mitghi-jetro.md) | Rust JSON query language with a planner that ran 24 cold queries about 7-14x faster than jaq and within 1.6x of hand-written serde_json code, in a single-run benchmark. | C | 🟡 Holds up in part |
| [**jist (JSON path lookup, against jq)**](json-querying/adelamodwala-jist.md) | CLI that pulls one value out of a huge JSON file by path with simdjson; about 17x faster than jq on a 3.3 GB lookup, but it is not a jq-language engine. | C | 🟡 Holds up in part |
| [**jfmt (streaming JSON pretty-printer/compactor CLI)**](json-querying/crates-io-crates-jfmt.md) | Streaming JSON formatter whose author's rough single runs have it 3.5x faster than jq '.' on 25 MB, because it formats tokens without building a document. | D | 🟡 Holds up in part |
| [**rjq (CLI JSON filter with a field/operator/value query language)**](json-querying/mainak55512-rjq.md) | Hobby JSON filter with its own condition syntax; its 'nearly 2x faster than jq' rests on a chart image, and it does not run jq programs. | D | 🟡 Holds up in part |
| [**rsonpath (rq, SIMD streaming JSONPath engine)**](json-querying/rsonquery-rsonpath.md) | Streaming JSONPath engine that uses SIMD to skip irrelevant parts of a document; claims up to 40x over jq, but that figure has no published setup. | D | 🟡 Holds up in part |
| [**rjx (jq-like JSON processor, against jq)**](json-querying/abhinavcdev-rjx.md) | Small jq-like JSON query tool whose '4-7x faster than jq' rests on unpublished runs over a 21 KB file. | D | ❌ Doesn't hold up |

## [Arrow and Parquet](columnar-data/README.md)

**The default:** The arrow and parquet crates from arrow-rs.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**parquet 57: custom Thrift footer metadata decoder**](columnar-data/apache-arrow-rs-parquet-thrift-metadata.md) | parquet 57 replaced the generated Thrift parser for Parquet footers with a hand-written one; the Arrow maintainers measured 2.5x-3.9x faster metadata decoding. | A | ✅ Holds up |
| [**arrow-rs StringViewArray ("German-style" strings) for Parquet reads in DataFusion**](columnar-data/apache-arrow-rs-string-view.md) | Arrow's view-based string array in arrow-rs; its authors report Parquet string loading almost 2x faster than StringArray and string-heavy ClickBench queries 20-200% faster. | C | ✅ Holds up |
| [**Vortex (columnar file format)**](columnar-data/vortex-data-vortex.md) | Columnar file format with cascading lightweight encodings; its own benchmarks show 19-35x faster random access and 7x faster decoding than Parquet, below its 100x and 10-20x headlines. | A | 🟡 Holds up in part |
| [**Lance (columnar format for random access)**](columnar-data/lance-format-lance.md) | Columnar format built for point lookups; beats default Parquet by 100x-2000x, but tuned Parquet closes most of the gap and its files and SQL scans can be larger and slower. | B | 🟡 Holds up in part |
| [**Amadeus (Parquet reader)**](columnar-data/constellation-rs-amadeus.md) | Distributed data-processing library whose forked Parquet reader claimed 1.5-17x faster reads than the 2020 parquet crate. | C | 🟡 Holds up in part |
| [**Minarrow (lightweight Arrow-compatible columnar arrays, against arrow-rs)**](columnar-data/pbower-minarrow.md) | Arrow-compatible columnar arrays with enum dispatch; its edge over arrow-rs in summing 1,000 ints compares a slice loop with arrow's indexed value(i). | C | ❌ Doesn't hold up |
| [**arrow2 and parquet2 (Parquet reading and writing)**](columnar-data/jorgecarleitao-arrow2.md) | Unmaintained Arrow/Parquet rewrite that claimed 5-20x faster Parquet reads than arrow-rs in 2021; arrow-rs has since rewritten its reader and the data is gone. | D | ❌ Doesn't hold up |
| [**KORE (columnar file format and query engine)**](columnar-data/arunkatherashala-kore.md) | A Rust columnar format and query engine advertised as 59x faster than DuckDB and 84x faster than Spark, on benchmarks that time different things for KORE and for its baselines. | D | ❌ Doesn't hold up |
