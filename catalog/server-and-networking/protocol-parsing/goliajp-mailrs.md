# mailrs (Rust mail-server suite and its standalone RFC 5322, iCalendar, SMTP and IMAP parser crates)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [HTTP, DNS and wire-protocol parsing](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0 OR MIT` · 🟢 active

> Rust mail-protocol parsers: 4x libical on iCalendar and up to 12.5x smtp-codec, but '31x Go net/mail' compares a lazy scan with a full parse.

| | |
|---|---|
| **Beats** | Go's net/mail, C libical 4.0, and the Rust smtp-codec 0.2, imap-codec, mail-auth 0.9 and governor 0.10 crates |
| **Claimed result** | RFC 5322 scan + Subject + From: 46 ns vs Go net/mail 1440 ns (31×, unlike work); iCalendar 1.76 µs vs libical 7032 ns (4.0×); SMTP EHLO 10.3 ns vs smtp-codec 129 ns (12.5×), MAIL FROM 3.0×; DKIM-Signature 448 ns vs mail-auth 433 ns (mail-auth +3%); rate limit tied with governor |
| **Workload** | Per-operation loops over small fixture inputs: one 246-byte RFC 5322 message, one .ics file, single SMTP/IMAP command lines, DKIM-Signature headers and rate-limit checks. |
| **Metric** | time per operation |
| **Hardware** | Apple M-series Mac (arm64) |
| **OS** | macOS (Darwin 25.5.0) |
| **Measured** | 2026-05 |
| **Last commit** | 2026-12-06 |
| **Platforms** | Linux and macOS (server); parser crates are portable |
| **Install** | cargo add mailrs-rfc5322 (or mailrs-ical, mailrs-smtp-proto, ...) |
| **Links** | [repository](https://github.com/goliajp/mailrs) · [documentation](https://docs.rs/mailrs-rfc5322) · [benchmark](https://github.com/goliajp/mailrs/blob/aa49f56fed4b92b1241775beb0e7df3aecd0fba1/PERFORMANCE.md) |

## Verdict

The headline '31× faster' than Go's net/mail compares unlike work: Go's mail.ReadMessage parses every header of the 246-byte test message into a map with canonicalized keys, while mailrs's Message::new does no parsing at all ('No parsing is performed yet') and the runner then scans the raw bytes for Subject and From. Against libical 4.0, iCalendar parsing is 1.76 µs vs 7032 ns (4.0x). Against other Rust crates the margins are smaller and mixed: SMTP commands 3.0x-12.5x faster than nom-based smtp-codec, IMAP from a tie to 2.87x over imap-codec, DKIM-Signature parsing a tie with mail-auth (which wins one row by 3%), and rate limiting tied with governor. All runs are on an M-series Mac, and the README's own summary row (EHLO 18 ns vs 126 ns, 7×) differs from the ledger's (10.3 vs 129 ns, 12.5×).

**Why tier C:** First-party; harness code, corpora and dates are published, but the machine is only 'M-series Mac' and the Go comparison is not like for like.

## Use it when

- Hot paths that pull a few headers out of many messages, or parse SMTP/IMAP commands per connection
- Parsing iCalendar data where libical is the alternative

## Skip it when

- You need fully decoded, unfolded headers for every field: the 31x figure does not apply

## How it is fast

Zero-copy parsers that borrow from the input and do work only on demand: the RFC 5322 Message is a byte slice scanned when a header is requested, and SMTP/IMAP command parsing avoids per-verb allocations such as uppercasing.

## What it costs

- Header lookups rescan the raw bytes on every call and return raw values

## Problems with the evidence

- The Go comparison is lazy two-header lookup vs full header parsing
- Single small fixtures on one Mac; README and ledger tables disagree on the EHLO numbers

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> | RFC 5322 message scan + Subject + From | 46 ns | Go `net/mail`: 1440 ns | 31× |
>
> — [github.com/goliajp/mailrs/blob/aa49f56fed4b92b1241775beb0e7df3aecd0…](https://github.com/goliajp/mailrs/blob/aa49f56fed4b92b1241775beb0e7df3aecd0fba1/README.md)

> | SMTP `EHLO` parse | 18 ns | Rust `smtp-codec`: 126 ns | 7× |
>
> — [github.com/goliajp/mailrs/blob/aa49f56fed4b92b1241775beb0e7df3aecd0…](https://github.com/goliajp/mailrs/blob/aa49f56fed4b92b1241775beb0e7df3aecd0fba1/README.md)

> | Rate-limit hot-key check | 13–16 ns | Rust `governor` 0.10: 14–18 ns | tied |
>
> — [github.com/goliajp/mailrs/blob/aa49f56fed4b92b1241775beb0e7df3aecd0…](https://github.com/goliajp/mailrs/blob/aa49f56fed4b92b1241775beb0e7df3aecd0fba1/README.md)

> | iCalendar parse | **1.76 µs** | libical 4.0: 7032 ns (**mailrs 4.0× faster**) | n/a |
>
> — [github.com/goliajp/mailrs/blob/aa49f56fed4b92b1241775beb0e7df3aecd0…](https://github.com/goliajp/mailrs/blob/aa49f56fed4b92b1241775beb0e7df3aecd0fba1/PERFORMANCE.md)

> | `EHLO mail.example.com` | **10.3 ns** | 129 ns | **mailrs 12.5×** ✅ | | `MAIL FROM:<…> SIZE=…` | **68 ns** | 205 ns | **mailrs 3.0×** ✅ |
>
> — [github.com/goliajp/mailrs/blob/aa49f56fed4b92b1241775beb0e7df3aecd0…](https://github.com/goliajp/mailrs/blob/aa49f56fed4b92b1241775beb0e7df3aecd0fba1/PERFORMANCE.md)

> | `A002 FETCH 1:100 (FLAGS BODY[…])` | **104 ns** | 300 ns | **mailrs 2.87×** ✅ |
>
> — [github.com/goliajp/mailrs/blob/aa49f56fed4b92b1241775beb0e7df3aecd0…](https://github.com/goliajp/mailrs/blob/aa49f56fed4b92b1241775beb0e7df3aecd0fba1/PERFORMANCE.md)

> | realistic (folded, 11 tags, 7 signed headers) | **448 ns** | 433 ns | **mail-auth +3%** (TIE) |
>
> — [github.com/goliajp/mailrs/blob/aa49f56fed4b92b1241775beb0e7df3aecd0…](https://github.com/goliajp/mailrs/blob/aa49f56fed4b92b1241775beb0e7df3aecd0fba1/PERFORMANCE.md)

> 3-run medians (M-series Mac, release), measured 2026-06-03:
>
> — [github.com/goliajp/mailrs/blob/aa49f56fed4b92b1241775beb0e7df3aecd0…](https://github.com/goliajp/mailrs/blob/aa49f56fed4b92b1241775beb0e7df3aecd0fba1/PERFORMANCE.md)

> First end-to-end run (2026-05-23, Darwin 25.5.0 arm64):
>
> — [github.com/goliajp/mailrs/blob/aa49f56fed4b92b1241775beb0e7df3aecd0…](https://github.com/goliajp/mailrs/blob/aa49f56fed4b92b1241775beb0e7df3aecd0fba1/PERFORMANCE.md)

> _, _ = mail.ReadMessage(bytes.NewReader(data))
>
> — [github.com/goliajp/mailrs/blob/aa49f56fed4b92b1241775beb0e7df3aecd0…](https://github.com/goliajp/mailrs/blob/aa49f56fed4b92b1241775beb0e7df3aecd0fba1/bench-harness/go/rfc5322_netmail/main.go)

> /// Wrap a raw message byte slice. No parsing is performed yet.
>
> — [github.com/goliajp/mailrs/blob/aa49f56fed4b92b1241775beb0e7df3aecd0…](https://github.com/goliajp/mailrs/blob/aa49f56fed4b92b1241775beb0e7df3aecd0fba1/crates/rfc5322/src/message.rs)

</details>
