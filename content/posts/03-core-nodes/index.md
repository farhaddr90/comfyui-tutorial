---
title: "Part 3: Understanding the Core Nodes"
date: 2026-12-05
draft: false
weight: 3
series: ["Zero to Hero"]
tags: ["beginner", "nodes", "fundamentals"]
summary: "What each of the seven default nodes actually does, and how an image travels from text prompt to PNG."
---

Every text-to-image workflow in ComfyUI, however complex, is built on the same seven nodes you used in Part 2. Understand these and every other workflow becomes readable.

## The big idea: latent space

Diffusion models don't paint pixels directly. They work in a compressed space called **latent space**, about 8 times smaller in each direction than the final image. A 1024 × 1024 image is a 128 × 128 latent.

Generation goes like this:

1. Start with a latent full of random noise.
2. The model removes a bit of noise at a time, steered by your prompt.
3. After enough steps, the latent describes a clean image.
4. A decoder turns the latent into real pixels.

Each node below handles one part of that journey.

## Load Checkpoint

A checkpoint file actually contains three models, and this node splits them out:

| Output | What it is | Used by |
| --- | --- | --- |
| **MODEL** | The diffusion model (UNet or transformer) that removes noise | KSampler |
| **CLIP** | The text encoder that understands your prompt | CLIP Text Encode |
| **VAE** | The encoder/decoder between pixels and latents | VAE Decode |

## CLIP Text Encode (Prompt)

Turns your text into **conditioning**: numbers the model can follow. You normally have two:

- **Positive:** what you want.
- **Negative:** what to steer away from.

Tip: you can weight words with brackets. `(snow:1.3)` gives "snow" 30% more influence; `(snow:0.7)` gives it less.

## Empty Latent Image

Creates the blank, noise-ready latent. Its settings:

- **width / height:** the final image size. Stay close to the model's training size: about 512 px for SD 1.5 and about 1024 px (1 megapixel total) for SDXL and Flux. Far bigger sizes often give duplicated subjects.
- **batch_size:** how many images to make at once.

## KSampler: where the image is made

This is the heart of the workflow. It takes the model, both prompts and the latent, and runs the denoising loop.

| Setting | What it does | Good starting value |
| --- | --- | --- |
| **seed** | The starting noise. Same seed + same settings = same image | any number |
| **control_after_generate** | What happens to the seed after each run | `randomize` to explore, `fixed` to compare |
| **steps** | How many denoising steps | 20–30 |
| **cfg** | How strictly to follow the prompt | 6–8 (SD 1.5/SDXL) |
| **sampler_name** | The denoising algorithm | `euler` or `dpmpp_2m` |
| **scheduler** | How noise is removed across steps | `normal` or `karras` |
| **denoise** | How much of the latent to replace with noise | `1.0` for text-to-image |

Part 4 goes deeper into these settings.

## VAE Decode

Converts the finished latent into a normal image. It uses the VAE from the checkpoint unless you connect a separate **Load VAE** node.

## Save Image

Writes the image to `output/` with the workflow embedded. Use **Preview Image** instead when you're experimenting and don't want to fill your disk.

## Exercise: rebuild it from scratch

The best way to lock this in:

1. Start a new, empty workflow.
2. Double-click and add the seven nodes one by one.
3. Wire them by following the data: MODEL → KSampler, CLIP → both text encoders, conditioning → KSampler, latent → KSampler → VAE Decode → Save Image, VAE → VAE Decode.
4. Run it.

If something is missing, ComfyUI highlights the node in red and tells you which input isn't connected.

**Previous:** [Part 2](../02-your-first-image/) · **Next:** [Part 4: Samplers, Steps and CFG](../04-samplers-steps-cfg/)
