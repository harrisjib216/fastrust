# Certificates, ASN.1 and OpenPGP

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md)</sub>

**The default:** OpenSSL for X.509 and ASN.1 parsing, GnuPG for OpenPGP.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**synta (X.509 and ASN.1 parser from the FreeIPA project)**](forge-fedoraproject-org-freeipa-synta.md) | Lazy X.509/ASN.1 parser that decodes certificates about 32x faster than OpenSSL's d2i_X509 and 4x faster than x509-parser, in its author's benchmarks. | A | ✅ Holds up |
| [**cryptography-x509 (pyca/cryptography's Rust X.509 layer)**](pyca-cryptography.md) | pyca/cryptography's Rust X.509 parser: about 10x faster than OpenSSL 3's, by the maintainers' account and in an independent Rust benchmark. | B | ✅ Holds up |
| [**x509-parser**](rusticata-x509-parser.md) | nom-based pure-Rust X.509 parser that decodes certificates about 7.7x faster than OpenSSL's d2i_X509 in an independent benchmark, though lazier Rust parsers are faster still. | B | ✅ Holds up |
| [**Sequoia Chameleon (gpg-sq, a gpg replacement built on Sequoia PGP)**](gitlab-com-sequoia-pgp-sequoia-chameleon-gnupg.md) | Drop-in gpg replacement on Sequoia that skips GnuPG's slow trust-database rebuilds, but lists large keyrings 5-8x slower than gpg 2.4 in an independent run. | B | 🟡 Holds up in part |
