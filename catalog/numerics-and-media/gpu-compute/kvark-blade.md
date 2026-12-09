# Blade (blade-graphics GPU abstraction)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [GPU compute and graphics APIs](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> A lean Vulkan/Metal/GLES abstraction from a former wgpu lead; about as fast as wgpu in its own draw-call-heavy bunnymark, and well behind wgpu-hal.

| | |
|---|---|
| **Beats** | wgpu (and wgpu-hal, its unsafe low-level layer) running the same bunnymark example on Metal and Vulkan |
| **Claimed result** | Bunnymark, bunny count where frame rate starts to drop (Blade / wgpu-hal / wgpu): Intel Iris Graphics 550, Metal 23K / 60K / 15K; Ryzen 3500U, Windows/Vulkan 18K / 60K / 20K; Ryzen 6850U, Windows/Vulkan 50K / 50K / 15K. Blade vs wgpu 1.5x, 0.9x and 3.3x; wgpu-hal vs wgpu 4x, 3x and 3.3x (derived from page data) |
| **Workload** | The bunnymark example ported from wgpu: many sprites, each drawn with its own dynamic draw call, increased until the frame rate starts to fall; the doc calls it Blade's worst case because every draw call is dynamic in Blade. |
| **Metric** | sprites (draw calls) before the frame rate drops, higher is better |
| **Hardware** | MacBook Pro 2016 (Intel Iris Graphics 550); ThinkPad T495s (Ryzen 3500U); ThinkPad Z13 gen 1 (Ryzen 6850U) |
| **OS** | macOS (Metal) and Windows (Vulkan) |
| **Measured** | 2023-01 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Vulkan on Linux, Windows and Android; Metal on macOS and iOS; basic GLES (WebGL2 on wasm32, Angle on native) |
| **Install** | cargo add blade-graphics |
| **Links** | [repository](https://github.com/kvark/blade) · [documentation](https://docs.rs/blade-graphics) · [benchmark](https://github.com/kvark/blade/blob/3a7be75e412b731d630f0a6ec0409472ccc06345/blade-graphics/etc/performance.md) |

## Verdict

In Blade's own bunnymark, the bunny count where frame rate starts to drop is higher than wgpu's on two of three machines (23K vs 15K on an Iris 550 with Metal, 50K vs 15K on a Ryzen 6850U with Vulkan) and lower on the third (18K vs 20K on a Ryzen 3500U), and wgpu-hal beats both at 60K where it isn't GPU-limited. The author's own conclusion is 'on par with wgpu', the thresholds are eyeballed, and the numbers date from late 2022 to January 2023.

**Why tier D:** First-party; the bunnymark example is in the repository and the GPUs are named, but results are eyeballed 'starts to slow down at' thresholds with no frame times, wgpu versions, drivers or toolchain.

## Use it when

- You want a small, ergonomic Vulkan/Metal abstraction for native apps (the bunnymark is 335 lines against 370-750 for wgpu) and can give up WebGPU and wgpu's safety checks.
- You need draw-call throughput near wgpu-hal's: wgpu-hal measured 3x to 4x more bunnies than wgpu where it wasn't GPU-limited, which says more about wgpu's overhead than about Blade.

## Skip it when

- You need the web (WebGPU), DirectX 12 or validated, safe resource handling: wgpu covers them and was on par in this test.
- You want a library-level speedup over wgpu: Blade's own doc doesn't claim one and measured slower on one of three machines.

## How it is fast

Blade is a deliberately unsafe, thin layer over Vulkan and Metal: it tracks no resource states (a single catch-all barrier replaces them), tracks no object lifetimes, and leaves validation to the native API's tooling. Shader bindings are plain structs pushed straight onto the command encoder, with no descriptor sets or bind-group objects. Its FAQ notes the flip side: re-binding on every pipeline change makes state switching costlier at 10K or more draw calls, which is why bunnymark is its worst case. wgpu's extra cost over wgpu-hal in the same test comes from the safety, validation and tracking layer that Blade also skips.

## What it costs

- Unsafe-by-design API with no validation layer of its own; errors surface as driver errors or validation-layer messages.
- Smaller backend coverage and community than wgpu; no WebGPU backend.

## Problems with the evidence

- The numbers were last updated in January 2023 (per the repository history), so they compare against a wgpu release from about four years ago; wgpu's overhead has changed since.
- Thresholds are where the frame rate visibly starts to drop, read by eye, with no frame times or repeat runs.
- On the Ryzen 6850U both Blade and wgpu-hal are noted as GPU-limited at 50K, so the 3.3x over wgpu is a lower bound for both.

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-08</summary>

> Blade-graphics is a lean and mean [GPU abstraction](https://youtu.be/63dnzjw4azI?t=623) aimed at ergonomics and fun.
>
> — [github.com/kvark/blade/blob/3a7be75e412b731d630f0a6ec0409472ccc0634…](https://github.com/kvark/blade/blob/3a7be75e412b731d630f0a6ec0409472ccc06345/blade-graphics/README.md)

> Blade doesn't expect to be faster than wgpu-hal, but it's important to understand how much the difference is. Testing is done on "bunnymark" example, which is ported from wgpu. Since every draw call is dynamic in Blade, this benchmark is the worst case of the usage.
>
> — [github.com/kvark/blade/blob/3a7be75e412b731d630f0a6ec0409472ccc0634…](https://github.com/kvark/blade/blob/3a7be75e412b731d630f0a6ec0409472ccc06345/blade-graphics/etc/performance.md)

> GPU: Intel Iris Graphics 550  Metal:   - Blade starts to slow down after about 23K bunnies   - wgpu-hal starts at 60K bunnies   - wgpu starts at 15K bunnies
>
> — [github.com/kvark/blade/blob/3a7be75e412b731d630f0a6ec0409472ccc0634…](https://github.com/kvark/blade/blob/3a7be75e412b731d630f0a6ec0409472ccc06345/blade-graphics/etc/performance.md)

> GPU: Ryzen 3500U  Windows/Vulkan:   - Blade starts at around 18K bunnies   - wgpu-hal starts at 60K bunnies   - wgpu starts at 20K bunnies
>
> — [github.com/kvark/blade/blob/3a7be75e412b731d630f0a6ec0409472ccc0634…](https://github.com/kvark/blade/blob/3a7be75e412b731d630f0a6ec0409472ccc06345/blade-graphics/etc/performance.md)

> GPU: Ryzen 6850U  Windows/Vulkan:   - Blade starts at around 50K bunnies   - wgpu-hal starts at 50K bunnies (also GPU-limited)   - wgpu starts at around 15K bunnies
>
> — [github.com/kvark/blade/blob/3a7be75e412b731d630f0a6ec0409472ccc0634…](https://github.com/kvark/blade/blob/3a7be75e412b731d630f0a6ec0409472ccc06345/blade-graphics/etc/performance.md)

> Amazingly, Blade performance in the worst case scenario is on par with wgpu (but still far from wgpu-hal).
>
> — [github.com/kvark/blade/blob/3a7be75e412b731d630f0a6ec0409472ccc0634…](https://github.com/kvark/blade/blob/3a7be75e412b731d630f0a6ec0409472ccc06345/blade-graphics/etc/performance.md)

> *Resource states* do not exist.
>
> — [github.com/kvark/blade/blob/3a7be75e412b731d630f0a6ec0409472ccc0634…](https://github.com/kvark/blade/blob/3a7be75e412b731d630f0a6ec0409472ccc06345/blade-graphics/etc/motivation.md)

> When you render with 10K or *more draw calls*. State switching has overhead with Blade
>
> — [github.com/kvark/blade/blob/3a7be75e412b731d630f0a6ec0409472ccc0634…](https://github.com/kvark/blade/blob/3a7be75e412b731d630f0a6ec0409472ccc06345/blade-graphics/etc/FAQ.md)

> Ergonomically, our example is 335 LOC versus 830 LOC of wgpu-hal and 370-750 LOC in wgpu
>
> — [github.com/kvark/blade/blob/3a7be75e412b731d630f0a6ec0409472ccc0634…](https://github.com/kvark/blade/blob/3a7be75e412b731d630f0a6ec0409472ccc06345/blade-graphics/etc/performance.md)

</details>
