# Kanidm (identity management server)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Identity and directory servers](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MPL-2.0` · 🟢 active

> Identity management server (read-only LDAP, OAuth2/OIDC, RADIUS, Unix logins) whose README claims 3x faster searches and 5x faster writes than FreeIPA, from an unpublished 2023 test.

| | |
|---|---|
| **Beats** | FreeIPA, driven over LDAP by Kanidm's own orca load-testing tool in January 2023; FreeIPA version, Kanidm version and settings not stated |
| **Claimed result** | With 3,000 users and 1,500 groups: approximately three times faster search operations and five times faster modifications and additions than FreeIPA (originally worded as 3 times and 5 times faster). No times or throughput figures were published |
| **Workload** | Kanidm's orca load tester at commit ec5e7abe (January 2023): a generated dataset of 3000 accounts and 1500 groups with random memberships, created on each server and then searched and modified. FreeIPA was driven through its LDAP interface. Orca could drive Kanidm over HTTP or LDAP, and the README does not say which was used. |
| **Metric** | relative speed of search, modify and add operations (no unit given) |
| **Measured** | 2023-01 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Server on Linux (container image and distribution packages); the kanidm client also on macOS (Homebrew) and Windows (unpackaged) |
| **Install** | Run the kanidm/server container image or a distribution package; see the book's server installation chapter |
| **Links** | [repository](https://github.com/kanidm/kanidm) · [documentation](https://kanidm.github.io/kanidm/stable/) · [benchmark](https://github.com/kanidm/kanidm/blob/ec5e7abe8db476a41a615c18505c26e82429ebfa/README.md) |

## Verdict

The README says that with 3,000 users and 1,500 groups Kanidm ran searches about three times faster and modifications and additions about five times faster than FreeIPA. The sentence was added in January 2023 in the same commit that first gave Kanidm's orca load tester a FreeIPA target. No results, run times, hardware, versions or test procedure were ever published. Orca dropped the FreeIPA target in a 2024 rewrite, so the README figure can no longer be rerun with the current tool. The README's 389-ds comparison gives no numbers at all. The speed difference may be real, but it is an untested one-line claim from the project, not a benchmark.

**Why tier D:** First-party and directional: one README sentence with rounded multipliers. The only public trace of the method is the orca source at that commit, which shows the dataset size and the LDAP client used for FreeIPA. No measurements, hardware or versions were published.

## Use it when

- You want an identity provider with OIDC, passkeys and POSIX accounts in one service, and lower resource use than FreeIPA matters to you
- You can measure it on your own directory size and operations before relying on any speed difference

## Skip it when

- You need published, reproducible numbers to justify a migration: none exist for the FreeIPA comparison
- You need full read-write LDAP, Kerberos or an integrated DNS and certificate authority as FreeIPA provides them

## How it is fast

Kanidm is one Rust process with its own embedded database and indexing, so a request does not pass through the separate LDAP, Kerberos, certificate and web components that make up FreeIPA. The README gives this as the reason for its lighter footprint. No profile or breakdown explains the 3x and 5x figures.

## What it costs

- Kanidm's LDAP interface is read-only; writes go through its own HTTP API and tools
- Not a drop-in FreeIPA replacement: there is no Kerberos KDC, DNS or certificate authority, and migration goes through its sync tools

## Problems with the evidence

- The figure dates from January 2023 and has not been re-measured since; Kanidm and FreeIPA have both changed a great deal
- No hardware, versions, run counts, latencies or throughputs were published; the README itself says results may vary
- Orca's FreeIPA target was removed when the tool was rewritten in March 2024, so the README figure cannot be rerun with the current tool
- FreeIPA was driven over LDAP; if Kanidm was driven over its HTTP API, the two sides used different protocols
- The README's claim that Kanidm matches or exceeds 389-ds comes with no numbers

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-08</summary>

> Kanidm aims to offer the feature richness of FreeIPA but with a lighter resource footprint and simpler management. In benchmarks with 3,000 users and 1,500 groups, Kanidm demonstrated approximately three times faster search operations and five times faster modifications and additions (results may vary, but Kanidm generally outperforms FreeIPA in speed).
>
> — [github.com/kanidm/kanidm/blob/9934d9a0980803e665fa923f9fa567cf5dc6f…](https://github.com/kanidm/kanidm/blob/9934d9a0980803e665fa923f9fa567cf5dc6f6f6/README.md)

> In testing with 3000 users + 1500 groups, Kanidm is 3 times faster for search operations and 5 times faster for modification and addition of entries (your results may differ however, but generally Kanidm is much faster than FreeIPA).
>
> — [github.com/kanidm/kanidm/blob/ec5e7abe8db476a41a615c18505c26e82429e…](https://github.com/kanidm/kanidm/blob/ec5e7abe8db476a41a615c18505c26e82429ebfa/README.md)

> const N_USERS: usize = 3000; const N_GROUPS: usize = 1500;
>
> — [github.com/kanidm/kanidm/blob/ec5e7abe8db476a41a615c18505c26e82429e…](https://github.com/kanidm/kanidm/blob/ec5e7abe8db476a41a615c18505c26e82429ebfa/orca/src/generate.rs)

> let ldap = LdapClient::new(uri, basedn, LdapSchema::Rfc2307bis)?;
>
> — [github.com/kanidm/kanidm/blob/ec5e7abe8db476a41a615c18505c26e82429e…](https://github.com/kanidm/kanidm/blob/ec5e7abe8db476a41a615c18505c26e82429ebfa/orca/src/ipa.rs)

> TargetServer::Kanidm(_) => "kanidm_http",             TargetServer::KanidmLdap(_) => "kanidm_ldap",
>
> — [github.com/kanidm/kanidm/blob/ec5e7abe8db476a41a615c18505c26e82429e…](https://github.com/kanidm/kanidm/blob/ec5e7abe8db476a41a615c18505c26e82429ebfa/orca/src/main.rs)

> Kanidm draws inspiration from both 389-ds and OpenLDAP and already matches or exceeds 389-ds in directory service performance and scalability, while offering a richer feature set.
>
> — [github.com/kanidm/kanidm/blob/9934d9a0980803e665fa923f9fa567cf5dc6f…](https://github.com/kanidm/kanidm/blob/9934d9a0980803e665fa923f9fa567cf5dc6f6f6/README.md)

> # Orca - A Kanidm Load Testing Tool
>
> — [github.com/kanidm/kanidm/blob/9934d9a0980803e665fa923f9fa567cf5dc6f…](https://github.com/kanidm/kanidm/blob/9934d9a0980803e665fa923f9fa567cf5dc6f6f6/tools/orca/README.md)

</details>
