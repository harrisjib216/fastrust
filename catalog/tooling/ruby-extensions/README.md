# Rust-powered Ruby gems

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md)</sub>

**The default:** Ruby's own core and standard-library methods (Pathname, File) or the common C-extension gem for the job.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**FasterPath (Rust Pathname methods for Ruby)**](danielpclark-faster-path.md) | A Ruby gem reimplementing hot Pathname and File path methods in Rust; single methods run about 1.4x to 22x faster than CRuby's, but app-level gains depend on how much you still use Pathname. | C | 🟡 Holds up in part |
