# mrml (Ruby gem: MJML email rendering on the mrml crate)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Ruby gems](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Renders MJML email templates in-process from Ruby on the Rust mrml crate; its benchmark shows 23,075x over mjml-rails, almost all of it the Node.js process mjml-rails starts per render.

| | |
|---|---|
| **Beats** | mjml-rails's Mjml::Parser in its default mode, which writes the template to a temp file and runs the Node.js mjml binary once per render |
| **Claimed result** | benchmark-ips on test/fixtures/valid.mjml: mrml 40.927k i/s (24.43 μs/i) vs mjml 1.774 i/s (563.81 ms/i), mjml 23075.08x slower; memory: mjml 24183 vs mrml 3109 bytes allocated on the Ruby heap (7.78x more) |
| **Workload** | Parsing and rendering one MJML email template (the gem's test fixture) to HTML from Ruby |
| **Metric** | renders per second (benchmark-ips) and Ruby-heap bytes allocated (benchmark-memory) |
| **Toolchain** | Ruby with benchmark-ips, benchmark-memory, rails and mjml-rails; mrml crate 6.0.1 via magnus 0.8 and rb_sys |
| **Last commit** | 2026-08-29 |
| **Platforms** | CRuby on the platforms rb_sys builds for (source build needs a Rust toolchain) |
| **Install** | bundle add mrml |
| **Links** | [repository](https://github.com/hardpixel/mrml-ruby) · [documentation](https://rubygems.org/gems/mrml) · [benchmark](https://github.com/hardpixel/mrml-ruby/blob/840f48d05d02918d974ec9f5f1ae43bfd0e9689e/README.md) |

## Verdict

The benchmark-ips run has the gem rendering a template 23,075x faster than mjml-rails (40.9k vs 1.8 renders per second), but each mjml-rails render launches a Node.js process, so the ratio is mostly process startup. The rendering itself is about 174x faster, per mrml's own Node-vs-Rust measurement already in this catalog. The win is real for Rails apps on mjml-rails defaults, which is the common setup.

**Why tier C:** First-party; the benchmark script (bin/benchmark) and fixture are in the repository, but the README gives no machine, Ruby, Node or mjml versions, or date.

## Use it when

- A Rails or Ruby app renders MJML emails through mjml-rails's default Node.js binary
- You want to drop Node.js from the production image

## Skip it when

- You need exact parity with the JavaScript mjml for every component and attribute: mrml is a reimplementation
- You already set mjml-rails's use_mrml option, which uses this gem underneath

## How it is fast

Parsing and rendering run in the mrml crate inside the Ruby process and return one String. mjml-rails's default path writes a temp file, spawns the Node.js mjml CLI with Open3, waits for it to load mjml and its dependencies, and reads the output file back, on every render.

## What it costs

- A reimplementation of MJML; to_mjml does not round-trip the inline attribute, according to the README
- A native extension to build or install per platform

## Problems with the evidence

- The baseline spawns a Node.js process per call, so 23,075x measures process startup more than MJML rendering
- benchmark-memory counts only Ruby-heap allocations, not memory used inside the Rust extension or the Node.js child
- No machine, versions or date

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> mrml     40.927k (±14.2%) i/s ( 24.43 μs/i) - 199.615k in 5.058805s                 mjml      1.774  (± 0.0%) i/s (563.81 ms/i) -   9.000  in 5.085477s
>
> — [github.com/hardpixel/mrml-ruby/blob/840f48d05d02918d974ec9f5f1ae43b…](https://github.com/hardpixel/mrml-ruby/blob/840f48d05d02918d974ec9f5f1ae43bfd0e9689e/README.md)

> mjml:        1.8 i/s - 23075.08x  slower
>
> — [github.com/hardpixel/mrml-ruby/blob/840f48d05d02918d974ec9f5f1ae43b…](https://github.com/hardpixel/mrml-ruby/blob/840f48d05d02918d974ec9f5f1ae43bfd0e9689e/README.md)

> mrml:       3109 allocated                 mjml:      24183 allocated - 7.78x more
>
> — [github.com/hardpixel/mrml-ruby/blob/840f48d05d02918d974ec9f5f1ae43b…](https://github.com/hardpixel/mrml-ruby/blob/840f48d05d02918d974ec9f5f1ae43bfd0e9689e/README.md)

> x.report('mjml') do     parser = Mjml::Parser.new(nil, template)     parser.render   end
>
> — [github.com/hardpixel/mrml-ruby/blob/840f48d05d02918d974ec9f5f1ae43b…](https://github.com/hardpixel/mrml-ruby/blob/840f48d05d02918d974ec9f5f1ae43bfd0e9689e/bin/benchmark)

> File.join(__dir__, '..', 'test/fixtures/valid.mjml')
>
> — [github.com/hardpixel/mrml-ruby/blob/840f48d05d02918d974ec9f5f1ae43b…](https://github.com/hardpixel/mrml-ruby/blob/840f48d05d02918d974ec9f5f1ae43bfd0e9689e/bin/benchmark)

> self.use_mrml = false
>
> — [github.com/sighmon/mjml-rails/blob/91918690b4d8edae91bbcb022aee6e61…](https://github.com/sighmon/mjml-rails/blob/91918690b4d8edae91bbcb022aee6e6114bfa4d3/lib/mjml.rb)

> def self.run_mjml(args, mjml_bin: valid_mjml_binary)     Open3.capture3("#{mjml_bin} #{args}")
>
> — [github.com/sighmon/mjml-rails/blob/91918690b4d8edae91bbcb022aee6e61…](https://github.com/sighmon/mjml-rails/blob/91918690b4d8edae91bbcb022aee6e6114bfa4d3/lib/mjml.rb)

> mrml = { version = "6.0.1", features = ["css-inline"] }
>
> — [github.com/hardpixel/mrml-ruby/blob/840f48d05d02918d974ec9f5f1ae43b…](https://github.com/hardpixel/mrml-ruby/blob/840f48d05d02918d974ec9f5f1ae43bfd0e9689e/ext/mrml/Cargo.toml)

</details>
