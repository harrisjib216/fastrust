# Rust-powered Dart and Flutter packages

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md)</sub>

**The default:** the Dart team's or de-facto pure-Dart package (package:image, package:crypto, package:http, build_runner).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**build_runner_accelerator (Rust frontend for Dart's build_runner)**](ikesyo-build-runner-accelerator.md) | Rust plans and tracks Dart code generation while a Dart worker runs the builders; no-op and one-file rebuilds 3-5x faster than stock build_runner, clean builds about 1.2x. | A | ✅ Holds up |
| [**gleon (Rust golden-file comparator for Flutter tests)**](gleon-rs-flutter.md) | A drop-in matchesGoldenFile with a Rust comparison engine; 12-22x faster per widget golden than Flutter's comparator, mostly by not encoding PNGs for passing tests. | A | ✅ Holds up |
| [**rapid_crypto (drop-in native hashing for Dart's package:crypto)**](vishaaalls-rapid-crypto.md) | A drop-in for Dart's package:crypto that hashes in Rust with the CPU's SHA instructions; 12-15x faster SHA-1/SHA-256/HMAC on an iPhone 16 Pro. | C | ✅ Holds up |
| [**rapid_image (drop-in native speedups for Dart's package:image)**](vishaaalls-rapid-image.md) | Swap one import and package:image's codecs, resizing, rotation, blur and colour adjustment run in Rust; 2.5-68x faster on a 12 MP photo. | C | ✅ Holds up |
| [**rhttp (Dart/Flutter HTTP client on reqwest)**](tienisto-rhttp.md) | A Flutter HTTP client on Rust's reqwest; about 2x faster than package:http for many small downloads and 5x for large ones in the author's 2024 run. | C | ✅ Holds up |
