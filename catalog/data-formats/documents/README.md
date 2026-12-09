# Documents, PDF and office formats

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md)</sub>

**The default:** LaTeX/TeX Live, pdfium/MuPDF/Poppler, XlsxWriter/openpyxl, Apache POI.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Weavon (Pandoc-compatible document converter)**](weavon-weavon.md) | Rust reimplementation of Pandoc's readers and writers whose own benchmarks convert documents 24x to 119x faster than Pandoc 3.14 with byte-identical output. | A | ✅ Holds up |
| [**pdf-inspector (Firecrawl PDF classification and Markdown extraction)**](firecrawl-pdf-inspector.md) | Rust PDF classifier and text-to-Markdown extractor that converts native-text PDFs about 18x faster than MarkItDown or PyMuPDF4LLM in an independent re-run, with better table scores. | B | ✅ Holds up |
| [**Typst (typesetting system and compiler)**](typst-typst.md) | Markup-based typesetting system with incremental compilation; independent users measured 27x faster than XeLaTeX on a small Pandoc document and 18 minutes cut to 1 on a 2000-page report. | B | ✅ Holds up |
| [**calamine (Excel and OpenDocument spreadsheet reader)**](tafia-calamine.md) | Pure-Rust reader for xlsx, xlsb, xls and ods files; read a 41-million-cell sheet 9.4x faster than openpyxl and 1.75x faster than Go's excelize. | C | ✅ Holds up |
| [**retex (TeX engine, against lualatex)**](gitlab-com-severin-lemaignan-retex.md) | Clean-room Rust reimplementation of lualatex with pixel-identical output on 640 of 647 test documents; full builds a median 2.5x faster, single passes 1.2-3.9x. | C | ✅ Holds up |
| [**rust_xlsxwriter (xlsx writer)**](jmcnamara-rust-xlsxwriter.md) | Rust port of Python's XlsxWriter that writes a 200,000-cell xlsx file in 135 ms, against 878 ms for XlsxWriter and 214 ms for the C port libxlsxwriter. | C | ✅ Holds up |
| [**rustpy-xlsxwriter (Excel and CSV writing, Python package)**](rahmadafandi-rustpy-xlsxwriter.md) | Python bindings over rust_xlsxwriter; writes large .xlsx files 7-9x faster than XlsxWriter and record CSV 4.8x faster than the csv module in its own benchmark. | C | ✅ Holds up |
| [**BulkParse (document to Markdown/JSON conversion)**](bulkgrid-bulkparse.md) | Rust document-to-Markdown converter; converted 200 PDFs in 0.44 s against PyMuPDF4LLM's 15.7 s and Docling's 64.5 s, on a corpus that shaped its own development. | A | 🟡 Holds up in part |
| [**Extractous (document text extraction)**](yobix-ai-extractous.md) | Text and metadata extraction through a Rust core and a GraalVM-compiled Apache Tika; about 18x faster than Python unstructured on ten PDFs, 1.7x to 4.3x faster than PyPDF2. | A | 🟡 Holds up in part |
| [**anydoc (office documents to Markdown)**](firecrawl-anydoc.md) | Rust converter from fourteen office formats to Markdown; a 4.4 ms median per document against 102-135 ms for pandoc and markitdown, measured over different document subsets. | C | 🟡 Holds up in part |
| [**Formualizer (spreadsheet formula engine)**](psu3d0-formualizer.md) | Rust xlsx formula engine that loads and calculates workbooks in about a fifth of LibreOffice Calc's time, mostly by grouping copied formulas and indexing lookups; slower on sheets of unique formulas. | C | 🟡 Holds up in part |
| [**Kindling (Kindle MOBI/AZW3 builder, kindlegen replacement)**](ciscoriordan-kindling.md) | Rust replacement for Amazon's deprecated kindlegen; its ~7,000x dictionary speedup comes from not building kindlegen's inflection index, while books and comics build about 30-40x faster. | C | 🟡 Holds up in part |
| [**office_oxide (Office document text extraction)**](yfedoseev-office-oxide.md) | Text extraction for DOCX, XLSX, PPTX, DOC, XLS and PPT; 5x to 10x faster than the Python libraries, but not the fastest: calamine reads XLSX quicker. | C | 🟡 Holds up in part |
| [**pdf_oxide (PDF text extraction, Rust core with Python bindings)**](yfedoseev-pdf-oxide.md) | Rust PDF text-extraction library with Python bindings; its author measures 0.8 ms per document against 4.6 ms for PyMuPDF on 3,830 test-suite PDFs. | C | 🟡 Holds up in part |
| [**pdfsink-rs (pdfplumber-style PDF extraction)**](clark-labs-inc-pdfsink-rs.md) | Pure-Rust take on pdfplumber's API; 9.6x faster than pdfplumber 0.11.8 across its 13-PDF corpus (8x to 42x per file), short of the advertised 10-50x. | C | 🟡 Holds up in part |
