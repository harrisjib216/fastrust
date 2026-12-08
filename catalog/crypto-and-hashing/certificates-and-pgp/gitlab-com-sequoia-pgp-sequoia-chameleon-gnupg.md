# Sequoia Chameleon (gpg-sq, a gpg replacement built on Sequoia PGP)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Certificates, ASN.1 and OpenPGP](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust (Sequoia PGP), with Nettle as the default crypto backend (OpenSSL, Botan or CNG optional)` · `GPL-3.0-or-later` · 🟢 active

> Drop-in gpg replacement on Sequoia that skips GnuPG's slow trust-database rebuilds, but lists large keyrings 5-8x slower than gpg 2.4 in an independent run.

| | |
|---|---|
| **Beats** | GnuPG's gpg: 2.4.5 with keyboxd in the independent key-listing run (2024); the GnuPG of a Sequoia developer's workstation, version not stated, in the trust-database comparison (2023) |
| **Claimed result** | Independent (9010 keys, gpg-sq 0.9.0 vs GnuPG 2.4.5 with keyboxd): gpg -K 8.562 s vs gpg-sq -K 42.291 s, gpg -K ran 4.94 ± 1.51 times faster; gpg -k 8.451 s vs gpg-sq -k 68.318 s, 8.08 ± 2.31 times faster; gpg -k with a name pattern 286.4 ms vs 12.049 s, 42.08 ± 99.85 times faster. First-party (sequoia-wot announcement, 30M keyring of 834 certificates): sq-wot list 0m4.270s vs gpg --check-trustdb 1m29.038s; authenticating one binding 0m0.107s, about three times longer than gpg --list-keys. Ratio: about 21x for the trust-database pass (derived from page data) |
| **Workload** | Listing all secret keys (gpg -K), all public keys (gpg -k) and keys matching a name, on a keyring of 9,010 keys, timed with hyperfine. Trust: computing every authenticated binding of a 30 MB keyring (sq-wot list, the engine the Chameleon uses) against gpg --check-trustdb, and authenticating one user ID. |
| **Metric** | latency |
| **Hardware** | Not stated |
| **Toolchain** | Release builds as distributed (gpg-sq 0.9.0, GnuPG 2.4.5 with keyboxd); hyperfine for the key-listing run, shell time for the trust run |
| **Measured** | 2024-06-03 |
| **Last commit** | 2026-12-02 |
| **Platforms** | Linux and other Unix systems; packaged in Debian as gpg-sq |
| **Install** | cargo install sequoia-chameleon-gnupg (installs gpg-sq and gpgv-sq), or the distribution package |
| **Links** | [repository](https://gitlab.com/sequoia-pgp/sequoia-chameleon-gnupg) · [documentation](https://docs.rs/crate/sequoia-chameleon-gnupg) · [benchmark](https://gitlab.com/sequoia-pgp/sequoia-chameleon-gnupg/-/issues/83) |

## Verdict

The speed claims hold only for trust computation. The README says gpg --check-trustdb is a no-op because trust is computed on the fly, and the sequoia-wot 0.4 announcement measured listing every authenticated binding of a 30 MB keyring in 4.27 s against 1m29s for gpg --check-trustdb (about 21x). But the README's claim that threads let it parse keyrings faster does not show in the only published key-listing benchmark: with 9,010 keys, gpg 2.4.5 listed secret keys 4.94x and public keys 8.08x faster than gpg-sq 0.9.0, and a single-key lookup 42x faster. That report (June 2024) is still open, and no later release notes mention key-listing speed.

**Why tier B:** The decisive key-listing numbers are an independent user's hyperfine run (10 runs each, mean and σ reported, both versions stated) in the project's issue tracker, but with no hardware or OS. The trust-database numbers are first-party, from a 2023 mailing-list post with shell timings and no hardware.

## Use it when

- You hit long gpg --check-trustdb or trust-database update runs on large keyrings
- You want Sequoia's stricter policy (SHA-1 rejection, collision detection) behind the gpg command-line interface

## Skip it when

- Scripts list or search large keyrings with gpg -k/-K: gpg 2.4.5 was 4.94x to 42x faster on 9,010 keys
- Bulk encryption throughput matters: a 2021 Sequoia issue measured sq encrypting at 51.4MB/s armored against 138.7MB/s for gpg (128.0MB/s vs 170.7MB/s binary), still open
- You need every gpg option: the README says gpg-sq is not feature-complete

## How it is fast

Trust is computed on demand by sequoia-wot, which since 0.4 only fetches, parses and validates the certificates relevant to the question asked, so there is no trust database to rebuild. Keyring parsing can be spread over threads (sequoia-openpgp-mt). Key listing has no comparable shortcut: the reporter of the slow listings points out that gpg 2.4 with keyboxd answers pattern searches with an SQLite query.

## What it costs

- gpg-sq is not feature-complete against gpg (gpgv-sq is)
- Keeps its own certificate store alongside gpg's keyring

## Problems with the evidence

- The key-listing run is one user's report with no hardware stated and large variance (gpg -k with a pattern ranged from 52.4 ms to 2217.0 ms)
- Measured with gpg-sq 0.9.0 (2024); releases through 0.14 list no key-listing speedups, but nobody has published a newer run
- The 21x trust figure compares sq-wot list with gpg --check-trustdb, from 2023, on one developer's keyring; for one binding sq-wot took about three times as long as gpg's cached lookup
- The encryption-throughput issue measured sq, Sequoia's own CLI, not gpg-sq

## Evidence

<details>
<summary>30 quotes from the sources, checked 2026-12-08</summary>

> and we calculate the trust on the fly without relying on a cache like GnuPG.  That means that `gpg --check-trustdb` is a no-operation for the Chameleon, whereas GnuPG is known to take [a long time].
>
> — [gitlab.com/sequoia-pgp/sequoia-chameleon-gnupg/-/raw/d276dc52b9ce56…](https://gitlab.com/sequoia-pgp/sequoia-chameleon-gnupg/-/raw/d276dc52b9ce56a886f2757e6f92ea344441be43/README.md)

> The Chameleon uses this, for instance, to [parse keyrings faster].
>
> — [gitlab.com/sequoia-pgp/sequoia-chameleon-gnupg/-/raw/d276dc52b9ce56…](https://gitlab.com/sequoia-pgp/sequoia-chameleon-gnupg/-/raw/d276dc52b9ce56a886f2757e6f92ea344441be43/README.md)

> My test result with 9010 keys in the keyring
>
> — [gitlab.com/sequoia-pgp/sequoia-chameleon-gnupg/-/issues/83](https://gitlab.com/sequoia-pgp/sequoia-chameleon-gnupg/-/issues/83)

> Time (mean ± σ): 42.291 s ± 3.243 s
>
> — [gitlab.com/sequoia-pgp/sequoia-chameleon-gnupg/-/issues/83](https://gitlab.com/sequoia-pgp/sequoia-chameleon-gnupg/-/issues/83)

> Time (mean ± σ): 8.562 s ± 2.531 s
>
> — [gitlab.com/sequoia-pgp/sequoia-chameleon-gnupg/-/issues/83](https://gitlab.com/sequoia-pgp/sequoia-chameleon-gnupg/-/issues/83)

> gpg -K ran 4.94 ± 1.51 times faster than gpg-sq -K
>
> — [gitlab.com/sequoia-pgp/sequoia-chameleon-gnupg/-/issues/83](https://gitlab.com/sequoia-pgp/sequoia-chameleon-gnupg/-/issues/83)

> Time (mean ± σ): 68.318 s ± 15.895 s
>
> — [gitlab.com/sequoia-pgp/sequoia-chameleon-gnupg/-/issues/83](https://gitlab.com/sequoia-pgp/sequoia-chameleon-gnupg/-/issues/83)

> Time (mean ± σ): 8.451 s ± 1.407 s
>
> — [gitlab.com/sequoia-pgp/sequoia-chameleon-gnupg/-/issues/83](https://gitlab.com/sequoia-pgp/sequoia-chameleon-gnupg/-/issues/83)

> gpg -k ran 8.08 ± 2.31 times faster than gpg-sq -k
>
> — [gitlab.com/sequoia-pgp/sequoia-chameleon-gnupg/-/issues/83](https://gitlab.com/sequoia-pgp/sequoia-chameleon-gnupg/-/issues/83)

> Time (mean ± σ): 12.049 s ± 1.583 s
>
> — [gitlab.com/sequoia-pgp/sequoia-chameleon-gnupg/-/issues/83](https://gitlab.com/sequoia-pgp/sequoia-chameleon-gnupg/-/issues/83)

> Time (mean ± σ): 286.4 ms ± 678.5 ms
>
> — [gitlab.com/sequoia-pgp/sequoia-chameleon-gnupg/-/issues/83](https://gitlab.com/sequoia-pgp/sequoia-chameleon-gnupg/-/issues/83)

> Range (min … max): 52.4 ms … 2217.0 ms
>
> — [gitlab.com/sequoia-pgp/sequoia-chameleon-gnupg/-/issues/83](https://gitlab.com/sequoia-pgp/sequoia-chameleon-gnupg/-/issues/83)

> gpg -k Coelacanthus ran 42.08 ± 99.85 times faster than gpg-sq -k Coelacanthus
>
> — [gitlab.com/sequoia-pgp/sequoia-chameleon-gnupg/-/issues/83](https://gitlab.com/sequoia-pgp/sequoia-chameleon-gnupg/-/issues/83)

> sequoia-chameleon-gnupg version: 0.9.0
>
> — [gitlab.com/sequoia-pgp/sequoia-chameleon-gnupg/-/issues/83](https://gitlab.com/sequoia-pgp/sequoia-chameleon-gnupg/-/issues/83)

> GNUPG version: 2.4.5 with keyboxd enabled
>
> — [gitlab.com/sequoia-pgp/sequoia-chameleon-gnupg/-/issues/83](https://gitlab.com/sequoia-pgp/sequoia-chameleon-gnupg/-/issues/83)

> For the pattern, the command seems to be optimized with SQL query in sqlite.
>
> — [gitlab.com/sequoia-pgp/sequoia-chameleon-gnupg/-/issues/83](https://gitlab.com/sequoia-pgp/sequoia-chameleon-gnupg/-/issues/83)

> Scanning the keyring, parsing, and validating the relevant certificates, and authenticating a binding takes about 100 ms on my keyring
>
> — [lists.sequoia-pgp.org/hyperkitty/list/devel@lists.sequoia-pgp.org/m…](https://lists.sequoia-pgp.org/hyperkitty/list/devel@lists.sequoia-pgp.org/message/7MCL6GSMJZZPPHMXH2YFSXCFW47LQLCW/)

> -rw-r--r-- 1 us us 30M Jan 27 15:06 keyring.pgp
>
> — [lists.sequoia-pgp.org/hyperkitty/list/devel@lists.sequoia-pgp.org/m…](https://lists.sequoia-pgp.org/hyperkitty/list/devel@lists.sequoia-pgp.org/message/7MCL6GSMJZZPPHMXH2YFSXCFW47LQLCW/)

> sq keyring list keyring.pgp | wc -l   834
>
> — [lists.sequoia-pgp.org/hyperkitty/list/devel@lists.sequoia-pgp.org/m…](https://lists.sequoia-pgp.org/hyperkitty/list/devel@lists.sequoia-pgp.org/message/7MCL6GSMJZZPPHMXH2YFSXCFW47LQLCW/)

> real    0m0.107s
>
> — [lists.sequoia-pgp.org/hyperkitty/list/devel@lists.sequoia-pgp.org/m…](https://lists.sequoia-pgp.org/hyperkitty/list/devel@lists.sequoia-pgp.org/message/7MCL6GSMJZZPPHMXH2YFSXCFW47LQLCW/)

> This is about three times longer than `gpg --list-keys
>
> — [lists.sequoia-pgp.org/hyperkitty/list/devel@lists.sequoia-pgp.org/m…](https://lists.sequoia-pgp.org/hyperkitty/list/devel@lists.sequoia-pgp.org/message/7MCL6GSMJZZPPHMXH2YFSXCFW47LQLCW/)

> Unlike sq-wot, however, gpg uses a cache.
>
> — [lists.sequoia-pgp.org/hyperkitty/list/devel@lists.sequoia-pgp.org/m…](https://lists.sequoia-pgp.org/hyperkitty/list/devel@lists.sequoia-pgp.org/message/7MCL6GSMJZZPPHMXH2YFSXCFW47LQLCW/)

> real    1m29.038s
>
> — [lists.sequoia-pgp.org/hyperkitty/list/devel@lists.sequoia-pgp.org/m…](https://lists.sequoia-pgp.org/hyperkitty/list/devel@lists.sequoia-pgp.org/message/7MCL6GSMJZZPPHMXH2YFSXCFW47LQLCW/)

> real    0m4.270s
>
> — [lists.sequoia-pgp.org/hyperkitty/list/devel@lists.sequoia-pgp.org/m…](https://lists.sequoia-pgp.org/hyperkitty/list/devel@lists.sequoia-pgp.org/message/7MCL6GSMJZZPPHMXH2YFSXCFW47LQLCW/)

> Sequoia's encryption is slow compared to GnuPG's
>
> — [gitlab.com/sequoia-pgp/sequoia/-/issues/771](https://gitlab.com/sequoia-pgp/sequoia/-/issues/771)

> 1.4GB at 51.4MB/s
>
> — [gitlab.com/sequoia-pgp/sequoia/-/issues/771](https://gitlab.com/sequoia-pgp/sequoia/-/issues/771)

> 1.4GB at 138.7MB/s
>
> — [gitlab.com/sequoia-pgp/sequoia/-/issues/771](https://gitlab.com/sequoia-pgp/sequoia/-/issues/771)

> 1.0GB at 128.0MB/s
>
> — [gitlab.com/sequoia-pgp/sequoia/-/issues/771](https://gitlab.com/sequoia-pgp/sequoia/-/issues/771)

> 1.0GB at 170.7MB/s
>
> — [gitlab.com/sequoia-pgp/sequoia/-/issues/771](https://gitlab.com/sequoia-pgp/sequoia/-/issues/771)

> `gpg-sq` is not feature-complete.
>
> — [gitlab.com/sequoia-pgp/sequoia-chameleon-gnupg/-/raw/d276dc52b9ce56…](https://gitlab.com/sequoia-pgp/sequoia-chameleon-gnupg/-/raw/d276dc52b9ce56a886f2757e6f92ea344441be43/README.md)

</details>
