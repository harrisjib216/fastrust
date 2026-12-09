# rv (Ruby version and gem manager)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Rust Ruby manager that installs a prebuilt Ruby in 2.5 s against 90-160 s for ruby-build compiling from source; the gap is precompilation, not Rust, and nothing compares it with Bundler.

| | |
|---|---|
| **Beats** | ruby-build compiling Ruby from source, run through rbenv install (the same compiler chruby, asdf and mise used by default), for installing a Ruby version; Bundler for gems |
| **Claimed result** | Ruby 3.4.7 install on a base M5 MacBook Pro: rv 2.479 s (1.0x), rbenv plus ruby-build 89.611 s in High Power Mode (36.14x slower) and 159.752 s in Low Power Mode (64.44x slower). README: Install Ruby in under 2 seconds; rv installs ruby 3.4.7 in 1.8 seconds. rv's CPU time: user 0m0.362s, sys 0m0.551s |
| **Workload** | Installing CRuby 3.4.7 into a version manager's directory: rv ruby install 3.4.7 downloading a prebuilt arm64 macOS tarball from the rv-ruby releases, against rbenv install 3.4.7 downloading the source tarball and running configure, make -j 10 and make install against Homebrew's OpenSSL, libyaml and GMP |
| **Metric** | wall time (time real, single run) |
| **Hardware** | Base Apple M5 MacBook Pro (High Power and Low Power modes for ruby-build) |
| **OS** | macOS (Sonoma-targeted rv-ruby build) |
| **Toolchain** | Ruby 3.4.7; rv version not stated (the repository was at 0.2.0 when the benchmark was added); rbenv with ruby-build; current rv 0.7.2 |
| **Measured** | 2025-11-26 |
| **Last commit** | 2026-11-28 |
| **Platforms** | macOS 14+, Linux with glibc 2.35+ and Windows 10+, on x86-64 and ARM64; Ruby 3.2 to 4.0 |
| **Install** | brew install rv, or the shell installer from the releases page |
| **Links** | [repository](https://github.com/spinel-coop/rv) · [documentation](https://spinel.coop/rv) · [benchmark](https://github.com/spinel-coop/rv/blob/7b4fda5f352d8f543632c50a30b37ad436835648/docs/INSTALL_BENCHMARK.md) |

## Verdict

rv's benchmark installs Ruby 3.4.7 in 2.479 s against 89.611 s for rbenv install on an M5 MacBook Pro in High Power Mode (36.14x) and 159.752 s in Low Power Mode (64.44x). The timings are believable, but they compare downloading and unpacking a prebuilt Ruby with configuring and compiling one from source, so the gap comes from precompilation, not from Rust: rv itself used 0.36 s of CPU and the rest was the download. Other managers now fetch prebuilt Rubies too (mise does by default), and none was compared. Each side was timed once, with time, and the figure depends on the network. rv also aims to replace Bundler, but no gem-install numbers against Bundler have been published.

**Why tier C:** First-party single runs with the machine, commands, Ruby version and location stated, but no rv version, repetitions or comparison against another prebuilt-binary installer.

## Use it when

- You install Ruby versions often (CI images, new machines, many projects) on a platform rv-ruby builds for
- You want one tool for Ruby versions, gems (rv clean-install) and one-off gem commands

## Skip it when

- You already install prebuilt Rubies (mise's default, or setup-ruby in CI): the measured gap is against compiling, not against another prebuilt download
- You need a Ruby build rv-ruby does not publish (older than 3.2, custom configure flags, musl)

## How it is fast

rv downloads a relocatable, precompiled CRuby for the platform from Spinel's rv-ruby releases and unpacks it, so installing a version is a download plus extraction. ruby-build downloads the source and compiles the interpreter and its extensions, which takes minutes of CPU. Shell integration is a native binary, so switching versions avoids rbenv-style shell shims.

## What it costs

- Relies on Spinel's prebuilt Ruby tarballs; platforms and versions they do not cover still need compiling
- Young tool (0.x) with commands still changing

## Problems with the evidence

- Compares a prebuilt binary download with a source compile; almost none of the 36x-64x is attributable to the tool's implementation language
- Each side timed once with time; rv's figure depends on the network (run from Copenhagen on a fast connection, as the page says)
- The README's 1.8 seconds comes from a terminal recording, not the benchmark table
- No comparison with other prebuilt-Ruby installers; mise downloads precompiled CRuby by default
- No published numbers for rv clean-install against bundle install

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-08</summary>

> Here's the install time difference running on a base M5 MacBook Pro in Low Power Mode and High Power Mode:
>
> — [github.com/spinel-coop/rv/blob/7b4fda5f352d8f543632c50a30b37ad43683…](https://github.com/spinel-coop/rv/blob/7b4fda5f352d8f543632c50a30b37ad436835648/docs/INSTALL_BENCHMARK.md)

> | rv | 2.479 | 1.0x | | ruby-build (High Power) | 89.611 | 36.14x | | ruby-build (Low Power) | 159.752 | 64.44x |
>
> — [github.com/spinel-coop/rv/blob/7b4fda5f352d8f543632c50a30b37ad43683…](https://github.com/spinel-coop/rv/blob/7b4fda5f352d8f543632c50a30b37ad436835648/docs/INSTALL_BENCHMARK.md)

> `rv` install time is constrained by network speed so your mileage will vary. This was run from Copenhagen, Denmark on a reasonably fast connection.
>
> — [github.com/spinel-coop/rv/blob/7b4fda5f352d8f543632c50a30b37ad43683…](https://github.com/spinel-coop/rv/blob/7b4fda5f352d8f543632c50a30b37ad436835648/docs/INSTALL_BENCHMARK.md)

> Downloaded https://github.com/spinel-coop/rv-ruby/releases/latest/download/ruby-3.4.7.arm64_sonoma.tar.gz
>
> — [github.com/spinel-coop/rv/blob/7b4fda5f352d8f543632c50a30b37ad43683…](https://github.com/spinel-coop/rv/blob/7b4fda5f352d8f543632c50a30b37ad436835648/docs/INSTALL_BENCHMARK.md)

> real 0m2.479s user 0m0.362s sys  0m0.551s
>
> — [github.com/spinel-coop/rv/blob/7b4fda5f352d8f543632c50a30b37ad43683…](https://github.com/spinel-coop/rv/blob/7b4fda5f352d8f543632c50a30b37ad436835648/docs/INSTALL_BENCHMARK.md)

> -> make -j 10
>
> — [github.com/spinel-coop/rv/blob/7b4fda5f352d8f543632c50a30b37ad43683…](https://github.com/spinel-coop/rv/blob/7b4fda5f352d8f543632c50a30b37ad436835648/docs/INSTALL_BENCHMARK.md)

> ## Install Ruby in under 2 seconds  !rv installs ruby 3.4.7 in 1.8 seconds
>
> — [github.com/spinel-coop/rv/blob/7b4fda5f352d8f543632c50a30b37ad43683…](https://github.com/spinel-coop/rv/blob/7b4fda5f352d8f543632c50a30b37ad436835648/README.md)

> Here's the install time difference running on a base M5 MacBook Pro in Low Power Mode and High Power Mode:
>
> — [github.com/spinel-coop/rv/blob/2c9d2fe1b2cf6ad35aae17ffd2c3cd8a2b6d…](https://github.com/spinel-coop/rv/blob/2c9d2fe1b2cf6ad35aae17ffd2c3cd8a2b6df120/README.md)

> By default mise downloads a precompiled CRuby from [jdx/ruby](https://github.com/jdx/ruby)
>
> — [github.com/jdx/mise/blob/49a47ba353fc335059b7666cb1012944df2c7431/d…](https://github.com/jdx/mise/blob/49a47ba353fc335059b7666cb1012944df2c7431/docs/lang/ruby.md)

</details>
