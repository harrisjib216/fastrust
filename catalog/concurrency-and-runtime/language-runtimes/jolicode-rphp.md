# rphp (PHP runtime in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Language interpreters and VMs](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🟢 active

> An AI-built PHP runtime in Rust; its authors report it 5-15x slower than PHP on pure code, faster only via a fork-per-request mode against PHP's classic mode.

| | |
|---|---|
| **Beats** | The official PHP engine (Zend, targeting PHP 8.5), and PHP served by FrankenPHP in classic mode |
| **Claimed result** | Pure PHP code: rphp between 5 and 15 times slower than PHP. Fork mode around 30 times faster than rphp's own classic execution mode; on the Symfony Demo, fork mode 'faster than PHP / FrankendPHP in classic mode' (no number given) |
| **Workload** | Unstated pure-PHP code without native function calls, and the Symfony Demo application (Doctrine ORM, Twig, API Platform, PostgreSQL) served per request. |
| **Metric** | execution time / request throughput |
| **Measured** | 2026-07-29 |
| **Last commit** | 2026-07-29 |
| **Platforms** | Linux and macOS (research project) |
| **Install** | Build from source (cargo build --release); not published as a crate |
| **Links** | [repository](https://github.com/jolicode/rphp) · [benchmark](https://jolicode.com/blog/writing-the-php-virtual-machine-in-rust-with-a-lot-of-help-from-ai) |

## Verdict

The project frames itself as rebuilding PHP on 'a faster, safer foundation', but its own announcement says the VM is 5 to 15 times slower than PHP on pure PHP code. The one faster result, a fork-per-request mode beating PHP/FrankenPHP classic mode on the Symfony Demo, is given without numbers and compares against a mode that rebuilds application state on every request, which PHP's own worker modes also avoid.

**Why tier C:** First-party blog post with ranges and no published benchmark code, hardware or PHP configuration.

## Skip it when

- Running PHP in production: the README says not to
- Looking for faster PHP execution: the Zend engine is 5-15x faster on pure code; for bootstrap savings use FrankenPHP worker mode or Octane

## How it is fast

It is not faster at executing PHP: its register VM trails the Zend engine. The fork mode boots the application once and forks a pre-initialized process per request, skipping framework bootstrap, which is the same state-reuse idea as PHP's worker modes (FrankenPHP worker mode, Octane).

## What it costs

- Research project, explicitly not for production

## Problems with the evidence

- No benchmark code, hardware or PHP configuration published; results are ranges in a blog post
- The fork-mode comparison is against PHP's classic mode, not against PHP worker modes that also skip per-request bootstrap
- Written largely by an AI agent; compatibility is still incomplete

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-08</summary>

> For pure PHP code without external or native function calls, it is currently between 5 and 15 times slower than PHP.
>
> — [jolicode.com/blog/writing-the-php-virtual-machine-in-rust-with-a-lo…](https://jolicode.com/blog/writing-the-php-virtual-machine-in-rust-with-a-lot-of-help-from-ai)

> However, fork mode is around 30 times faster than the VM
>
> — [jolicode.com/blog/writing-the-php-virtual-machine-in-rust-with-a-lo…](https://jolicode.com/blog/writing-the-php-virtual-machine-in-rust-with-a-lot-of-help-from-ai)

> On the Symfony Demo application, avoiding the repeated reconstruction of application state is enough to make the VM faster than PHP / FrankendPHP in classic mode despite its slower interpreter.
>
> — [jolicode.com/blog/writing-the-php-virtual-machine-in-rust-with-a-lo…](https://jolicode.com/blog/writing-the-php-virtual-machine-in-rust-with-a-lot-of-help-from-ai)

> rebuild its guts on a faster, safer foundation without breaking the ecosystem that depends on it.
>
> — [github.com/jolicode/rphp/blob/67ef61e68048a2a508cae3bb0834cfe69863f…](https://github.com/jolicode/rphp/blob/67ef61e68048a2a508cae3bb0834cfe69863fe46/README.md)

> Do not run it in production.
>
> — [github.com/jolicode/rphp/blob/67ef61e68048a2a508cae3bb0834cfe69863f…](https://github.com/jolicode/rphp/blob/67ef61e68048a2a508cae3bb0834cfe69863fe46/README.md)

</details>
