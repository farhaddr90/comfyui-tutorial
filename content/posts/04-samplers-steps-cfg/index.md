---
title: "Part 4: Samplers, Steps and CFG"
date: 2026-12-05
draft: false
weight: 4
series: ["Zero to Hero"]
tags: ["beginner", "ksampler", "settings"]
summary: "How seed, steps, CFG, sampler and scheduler change your image, with safe defaults and a method for testing them."
---

The KSampler has more settings than any other basic node, and they're where most beginners get lost. This part gives you safe defaults and a simple way to find out what each one does for *your* model.

## The golden rule: change one thing at a time

1. Set **control_after_generate** to `fixed` so the seed stays the same.
2. Generate an image.
3. Change exactly **one** setting and generate again.
4. Compare.

With a fixed seed, any difference you see comes from the setting you changed.

## Seed

The seed decides the starting noise, and so the overall composition. It's not "quality", just variation. Found an image you like? Fix the seed and refine the prompt and settings around it.

## Steps

Each step removes some noise.

- **Too few (under ~15):** blurry or unfinished images.
- **20–30:** the sweet spot for most samplers.
- **More than ~40:** slower, rarely better.

Some special "turbo", "lightning" or distilled models are designed for 1–8 steps. Always check the model's page for its recommended steps.

## CFG (classifier-free guidance)

CFG controls how hard the model pushes toward your prompt.

| CFG | Typical result |
| --- | --- |
| 1–3 | Loose, soft, may ignore parts of the prompt |
| 5–8 | Balanced: the usual range for SD 1.5 and SDXL |
| 10+ | Over-saturated colours, harsh contrast, "burnt" look |

Note: Flux and many distilled models are meant to run at **CFG 1.0** and are steered in other ways. Again, follow the model page.

## Sampler

The sampler is the algorithm that does the denoising. Dozens exist; you only need a few:

| Sampler | Character |
| --- | --- |
| `euler` | Simple, fast, reliable. A great default |
| `euler_ancestral` | Adds fresh noise each step: more variety, never fully settles |
| `dpmpp_2m` | Sharp, detailed, efficient. Very popular with `karras` |
| `dpmpp_2m_sde` | Slightly more texture and variation; a bit slower |
| `uni_pc` | Good results in few steps |

"Ancestral" and "SDE" samplers keep changing the image as you add steps. The others converge to one result.

## Scheduler

The scheduler decides how big each noise-removal step is.

- `normal`: even steps. Fine with `euler`.
- `karras`: smaller steps near the end, often cleaner detail. Pairs well with `dpmpp_2m`.
- `simple` / `sgm_uniform`: often recommended for newer models like Flux.

## Recommended starting recipes

| Model type | Steps | CFG | Sampler | Scheduler |
| --- | --- | --- | --- | --- |
| SD 1.5 | 25 | 7 | `dpmpp_2m` | `karras` |
| SDXL | 25–30 | 6–7 | `dpmpp_2m` | `karras` |
| Flux (dev) | 20–30 | 1.0 | `euler` | `simple` |
| Turbo / Lightning models | 4–8 | 1–2 | as on the model page | as on the model page |

## Exercise: build your own comparison

Fix the seed, then make five images at CFG 3, 5, 7, 9 and 12. Do the same for steps 10, 20, 30, 40. Within ten minutes you'll know your model's sweet spot better than any guide can tell you.

**Previous:** [Part 3](../03-core-nodes/) · **Next:** [Part 5: Image-to-Image](../05-image-to-image/)
