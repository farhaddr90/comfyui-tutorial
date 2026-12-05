---
title: "Part 7: The Mental Model – Data Types, Node Families, Image vs Video"
date: 2026-12-05
draft: false
weight: 7
series: ["Zero to Hero"]
tags: ["concepts", "developers", "video"]
summary: "A developer's view of ComfyUI: a typed dataflow graph. What you need to produce an image, the seven families of nodes, and exactly what changes for video."
---

If you're a developer, the fastest way to understand ComfyUI is this: **a workflow is a typed dataflow graph**. Each node is a function, each wire carries a value of one type, and running the workflow evaluates the graph from inputs to outputs. ComfyUI caches results, so when you re-run, only nodes whose inputs changed are executed again.

The graph is stored as JSON. That is what you save, share, version in Git, and send to the API (Part 9).

## The data types

Learn these types and you can read any workflow, because nodes are just conversions between them.

| Type | What it is | Typically produced by | Typically consumed by |
| --- | --- | --- | --- |
| `MODEL` | The diffusion network that removes noise | Load Checkpoint, Load Diffusion Model, Load LoRA | KSampler |
| `CLIP` | The text encoder | Load Checkpoint, Load CLIP | CLIP Text Encode |
| `VAE` | Converter between pixels and latents | Load Checkpoint, Load VAE | VAE Encode / Decode |
| `CONDITIONING` | Encoded guidance (prompt, plus optional control) | CLIP Text Encode, ControlNet Apply | KSampler |
| `LATENT` | The compressed image (or video) being worked on | Empty Latent, VAE Encode, KSampler | KSampler, VAE Decode |
| `IMAGE` | Real pixels (a batch of frames, actually) | Load Image, VAE Decode | Save/Preview Image, VAE Encode, upscalers |
| `MASK` | A greyscale map of which area to affect | Load Image (alpha), mask editor, mask nodes | Inpainting, compositing |
| `INT`, `FLOAT`, `STRING` | Plain values: seed, steps, prompt text | Widgets, primitive nodes | Any widget input |

Two facts make everything click:

- **`IMAGE` is always a batch.** A single picture is a batch of one; a video is a batch of N frames. That's why image tools (upscalers, colour fixes) often just work on video frames too.
- **Models come in parts.** A classic checkpoint bundles `MODEL` + `CLIP` + `VAE` in one file. Newer models (Flux, most video models) ship them as **separate files** that you load with separate nodes, and the parts must match: a CLIP or VAE from one model family won't work with another.

## What you need, minimum, to get an image

Every image generation, from the simplest to the most complex, has the same skeleton:

```text
1. Models      MODEL + CLIP + VAE             (load them)
2. Guidance    text → CONDITIONING (+ / −)    (encode the prompt)
3. Canvas      LATENT                         (empty, or an encoded image)
4. Sampling    KSampler(MODEL, CONDITIONING, LATENT) → LATENT
5. Decoding    VAE Decode(LATENT) → IMAGE
6. Output      Save / Preview IMAGE
```

Everything else you'll see in big workflows is a modification of one of these six slots:

| You want to… | Change slot | With |
| --- | --- | --- |
| Use a style or character | 1. Models | LoRA |
| Control pose, edges or depth | 2. Guidance | ControlNet |
| Start from a picture | 3. Canvas | VAE Encode (image-to-image) |
| Change only part of a picture | 3. Canvas | Mask + inpainting |
| Get more detail or size | 4–6 | Upscale, then sample again at low denoise |

## The seven node families

The node library has hundreds of nodes, but they fall into seven broad families. When you meet an unfamiliar node, first ask which family it belongs to.

1. **Generation core:** loaders, text encoders, samplers, VAE encode/decode. The skeleton above.
2. **Image input/output:** load, save, preview, resize, crop, upscale.
3. **Control:** ControlNet, IP-Adapter and similar nodes that steer the result with images rather than words.
4. **Masking:** create, combine, grow, blur masks; used for inpainting and compositing.
5. **Pipeline and graph organisation:** reroutes, primitives, switches, groups, subgraphs (Part 8).
6. **Training:** nodes for training your own LoRAs and models.
7. **Modality and output types:** nodes specific to image, video, audio or 3D, such as video latents and video savers.

## What changes for video

Conceptually, almost nothing: a video model is a diffusion model whose latent has an extra **time** dimension. The skeleton is the same, with four differences:

| Slot | Image | Video |
| --- | --- | --- |
| 1. Models | One checkpoint, or MODEL + CLIP + VAE files | Usually separate files: a video diffusion model, its own (large) text encoder, and a **video VAE** that understands time |
| 3. Canvas | Empty latent: width × height | Empty **video** latent: width × height × **frame count** (the node is model-specific) |
| 2. Guidance (image-to-video) | — | A start image (and sometimes an end image) is encoded and added to the conditioning |
| 6. Output | Save Image (PNG with embedded workflow) | Combine frames into a video file (MP4/WebM) or an animated image, with a frame rate |

```text
Load Diffusion Model (video) ─MODEL──────────────────┐
Load CLIP (text encoder) ────► Text Encode (+/−) ────► KSampler ─► VAE Decode (video VAE) ─► IMAGE (N frames) ─► Create / Save Video
Empty Video Latent (W × H × frames) ─────────────────┘
```

Practical consequences:

- **VRAM and time scale with frames.** 81 frames is like generating 81 linked images. Start short and small (for example, 2–3 seconds at 480p), then scale up.
- **Families aren't interchangeable.** Each video model family (for example Wan, LTX-Video, HunyuanVideo) has its own loaders, latent node and recommended settings. **Start from that model's official template** (Part 9) rather than wiring from scratch.
- **Video files don't reliably carry the workflow** the way PNGs do. When sharing a video workflow, save the `.json`, or keep one representative frame saved as PNG.

## How to keep learning from here

When you open any new workflow:

1. Find the **output** node and trace wires backwards.
2. Locate the **six skeleton slots**.
3. Everything left over is a modification: identify its **family** and which **slot** it changes.

**Previous:** [Part 6](../06-using-loras/) · **Next:** [Part 8: Organising Big Workflows](../08-organizing-workflows/)
