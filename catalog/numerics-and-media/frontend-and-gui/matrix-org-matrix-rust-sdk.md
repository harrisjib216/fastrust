# matrix-rust-sdk (Element X)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Web frontend frameworks and GUI toolkits](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust, with Swift and Kotlin bindings via UniFFI` · `Apache-2.0` · 🟢 active

> Rust Matrix client SDK behind Element X; the launch claim of 'up to 6000x faster' has no published measurements and the gain came from the sliding sync API.

| | |
|---|---|
| **Beats** | The existing Element apps (Element Web/Desktop on matrix-js-sdk, and the older Element iOS and Android apps) syncing with the Matrix v2 /sync API |
| **Claimed result** | 'up to 6000x faster than any other Matrix client'; room list displayed 'less than 100ms after logging in, even on a large account' |
| **Workload** | Not stated; implied to be login, launch and initial sync of a large Matrix account. |
| **Metric** | time from login to rendered room list (implied) |
| **Measured** | 2023-07-06 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Any platform Rust targets; used by Element X on iOS and Android |
| **Install** | cargo add matrix-sdk |
| **Links** | [repository](https://github.com/matrix-org/matrix-rust-sdk) · [documentation](https://docs.rs/matrix-sdk) · [benchmark](https://element.io/blog/element-x-experience-the-future-of-element/) |

## Verdict

Element's July 2023 launch post says Element X is 'up to 6000x faster than any other Matrix client' but gives no workload, account size, timings or method behind the figure; the only number is that the room list can appear 'less than 100ms after logging in'. By Element's own account the speed comes from Sliding Sync, a new server API that at launch needed a separate proxy, not from the Rust SDK itself. Matrix.org later said that proxy forced new logins through a full v2 initial sync, 'slowing them down to v2 performance'; it was decommissioned in November 2024 in favour of native simplified sliding sync (MSC4186), which matrix-js-sdk clients can also use.

**Why tier D:** A first-party marketing headline with no benchmark data, workload or methodology published.

## Skip it when

- You are choosing a Matrix SDK for speed alone: the instant-sync behaviour comes from the server API (MSC4186), which other SDKs can implement too

## How it is fast

The SDK drives Sliding Sync, so the client asks the homeserver only for the rooms currently on screen and pages in more as the user scrolls, making start-up cost roughly constant instead of growing with the number of rooms as a v2 initial sync does. Rust shares one implementation of sync, storage and end-to-end encryption across the iOS and Android apps.

## What it costs

- Requires a homeserver with native sliding sync (for example Synapse 1.114 or later)

## Problems with the evidence

- The 6000x figure is a marketing line in a post that also calls the app 'faster than light'; no numbers back it
- At launch the speed required a sliding-sync proxy in front of the homeserver; that proxy is gone and Element X now needs native sliding sync on the server
- New logins through the proxy did a full v2 initial sync, which the Matrix.org team said slowed them to v2 performance

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> Element X isn't just the fastest Matrix client ever - it's up to 6000x faster than any other Matrix client.
>
> — [element.io/blog/element-x-experience-the-future-of-element/](https://element.io/blog/element-x-experience-the-future-of-element/)

> Faster than light!
>
> — [element.io/blog/element-x-experience-the-future-of-element/](https://element.io/blog/element-x-experience-the-future-of-element/)

> July 06, 2023
>
> — [element.io/blog/element-x-experience-the-future-of-element/](https://element.io/blog/element-x-experience-the-future-of-element/)

> But the real secret sauce is something called Sliding Sync, a powerful and flexible new Matrix API.
>
> — [element.io/blog/element-x-experience-the-future-of-element/](https://element.io/blog/element-x-experience-the-future-of-element/)

> the room list can be displayed less than 100ms after logging in, even on a large account, because only the data for the rooms that are displayed is loaded.
>
> — [element.io/blog/element-x-experience-the-future-of-element/](https://element.io/blog/element-x-experience-the-future-of-element/)

> Other servers will need to run a Sliding-Sync proxy
>
> — [element.io/blog/element-x-experience-the-future-of-element/](https://element.io/blog/element-x-experience-the-future-of-element/)

> having to do a full v2 initial sync for new logins, slowing them down to v2 performance
>
> — [matrix.org/blog/2024/10/29/matrix-2.0-is-here/](https://matrix.org/blog/2024/10/29/matrix-2.0-is-here/)

> Simplified Sliding Sync is now implemented natively in Synapse as of 1.114
>
> — [matrix.org/blog/2024/10/29/matrix-2.0-is-here/](https://matrix.org/blog/2024/10/29/matrix-2.0-is-here/)

> we expect to see at least matrix-rust-sdk and matrix-js-sdk based clients using the new API
>
> — [matrix.org/blog/2024/10/29/matrix-2.0-is-here/](https://matrix.org/blog/2024/10/29/matrix-2.0-is-here/)

> We will be decommissioning the Sliding Sync proxy next week (21/11/2024) and Element are removing client support in mid-January (17/01/2025).
>
> — [matrix.org/blog/2024/11/14/moving-to-native-sliding-sync/](https://matrix.org/blog/2024/11/14/moving-to-native-sliding-sync/)

> Element uses the SDK in their next-generation mobile apps Element X
>
> — [github.com/matrix-org/matrix-rust-sdk/blob/b57870d3ba5195723639bfa9…](https://github.com/matrix-org/matrix-rust-sdk/blob/b57870d3ba5195723639bfa9b504b715d94af069/README.md)

> license = "Apache-2.0"
>
> — [github.com/matrix-org/matrix-rust-sdk/blob/b57870d3ba5195723639bfa9…](https://github.com/matrix-org/matrix-rust-sdk/blob/b57870d3ba5195723639bfa9b504b715d94af069/crates/matrix-sdk/Cargo.toml)

</details>
