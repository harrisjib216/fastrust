# HTML templates

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md)</sub>

**The default:** Tera or Handlebars (templates parsed at runtime).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**twig-rs (Twig templates in Rust)**](nercury-twig-rs.md) | Rust implementation of PHP's Twig that renders byte-identical output; compiles templates about 11x faster than PHP Twig and renders most templates 1.2-4.7x faster, filters and empty loops excepted. | A | ✅ Holds up |
| [**hypertext (type-checked maud!/rsx! HTML macros)**](vidhanio-hypertext.md) | Compile-time type-checked HTML macros (maud! and rsx! syntax); 16x-37x faster than Tera in the askama suite, mid-pack among compiled engines. | B | ✅ Holds up |
| [**maud (html! macro templates)**](lambda-fairy-maud.md) | HTML templates written as a Rust macro DSL; renders 13.5x-31x faster than Tera in an independent suite, though mid-pack among compiled engines. | B | ✅ Holds up |
| [**sailfish (compiled EJS-style templates)**](rust-sailfish-sailfish.md) | Compiled EJS-style template engine; renders 36x (big table) to 51x (small page) faster than Tera in an independent 17-engine suite, fastest or second fastest of them all. | B | ✅ Holds up |
| [**Django Rusty Templates (Agentic) (Rust implementation of the Django template language)**](jefftriplett-django-rusty-templates-agentic.md) | A Rust implementation of Django's template language, swapped in as a TEMPLATES backend, that renders typical pages about 7x and filter-heavy tables about 13x faster than Django. | C | ✅ Holds up |
| [**djust (LiveView-style Django framework with a Rust template engine)**](djust-org-djust.md) | A Django framework whose Rust template backend renders variable- and filter-heavy Django templates 7-11x faster, usable for ordinary views too. | C | ✅ Holds up |
| [**upon (template engine)**](rossmacarthur-upon.md) | Small runtime template engine with configurable delimiters; renders about 3.5x faster than Tera and 9x faster than Handlebars in its criterion plots. | D | ✅ Holds up |
| [**Proa (compiled SSR components)**](proa-labs-proa.md) | A Rust web framework whose components compile to straight-line HTML writers; its maker's suite has it 13x to 58x ahead of MiniJinja and 47x to 91x ahead of React, but 1.1x to 4x ahead of Askama. | A | 🟡 Holds up in part |
| [**askama (compiled Jinja templates)**](askama-rs-askama.md) | Jinja-syntax templates compiled to Rust at build time; 16x-35x faster than Tera in its maintainers' suite and 5x in MiniJinja's, but not the fastest compiled engine. | B | 🟡 Holds up in part |
| [**markup.rs (define! macro templates)**](utkarshkukreti-markup-rs.md) | Haml-style templates compiled by a Rust macro, with no unsafe code; 16x-33x faster than Tera, but no longer the second-fastest engine its README claims. | B | 🟡 Holds up in part |
| [**MiniJinja (runtime Jinja2 engine)**](mitsuhiko-minijinja.md) | Runtime Jinja2 engine with few dependencies; renders small pages 1.45x-1.8x faster than Tera and parses templates 15x faster, but is level with Tera on large loops. | B | 🟡 Holds up in part |
| [**MRML (MJML email renderer in Rust)**](jdrouet-mrml.md) | A Rust reimplementation of the MJML email markup renderer; its README times the CLI at 3.48 ms against 606.59 ms for Node's mjml, a gap mostly due to Node startup. | B | 🟡 Holds up in part |
| [**mjmx (Rust port of MJML email rendering, against mjml 5.4.0 and 4.18.0 on Node and the mrml Rust port)**](mjmx-rs-mjmx.md) | A Rust MJML renderer reproducing mjml 5.4.0 byte for byte, ~32x faster than mjml in-process natively; the npm build today is WebAssembly and the project is pre-production. | C | 🟡 Holds up in part |
| [**StaticWeaver (templating engine, against Tera, MiniJinja and Askama)**](sebastienrousseau-staticweaver.md) | Templating engine billed as 'fast' and 'Tera-tier' that its own benchmarks show slower than Tera on 6 of 7 workloads. | C | ❌ Doesn't hold up |
