---
title: "Part 6: Using LoRAs"
date: 2026-12-05
draft: false
weight: 6
series: ["Zero to Hero"]
tags: ["beginner", "lora"]
summary: "Add styles, characters and concepts to any model with small LoRA files: where to get them, how to wire them, and how to tune their strength."
---

A **LoRA** (Low-Rank Adaptation) is a small add-on file, usually 10–300 MB, that teaches a model something new: an art style, a character, a type of clothing, a lighting look. Instead of downloading a whole new 6 GB checkpoint, you plug a LoRA into the one you already have.

## Get a LoRA

1. Find one on [Civitai](https://civitai.com/) or [Hugging Face](https://huggingface.co/).
2. **Check the base model.** A LoRA only works with the model family it was trained on. An SDXL LoRA won't work on an SD 1.5 checkpoint, and vice versa. The model page always says which base it needs.
3. **Note the trigger words**, if any. Many LoRAs only activate when a specific word is in your prompt.
4. Put the `.safetensors` file in `models/loras/` and press **R** in ComfyUI to refresh.

## Wire it in

A LoRA modifies both the **MODEL** and the **CLIP**, so it sits between `Load Checkpoint` and everything that uses those two outputs.

1. Double-click the canvas and add **Load LoRA**.
2. Connect:
    - `Load Checkpoint` **MODEL** → `Load LoRA` **model**
    - `Load Checkpoint` **CLIP** → `Load LoRA` **clip**
    - `Load LoRA` **MODEL** → `KSampler` **model**
    - `Load LoRA` **CLIP** → **both** `CLIP Text Encode` nodes
3. Choose your LoRA in the `lora_name` field.
4. Add the trigger word to your positive prompt and run.

```text
Load Checkpoint ──MODEL──► Load LoRA ──MODEL──► KSampler
                └─CLIP───►           └─CLIP───► CLIP Text Encode (+ and −)
```

The VAE output still goes straight from `Load Checkpoint` to `VAE Decode`.

## Strength settings

`Load LoRA` has two strengths:

| Setting | Controls | Start at |
| --- | --- | --- |
| **strength_model** | How much the LoRA changes the image itself | 0.8–1.0 |
| **strength_clip** | How much it changes how the prompt is understood | same as strength_model |

- Too strong (above ~1.2) often gives distorted, over-baked images.
- Too weak (below ~0.4) and you may not see an effect.
- Negative values push *away* from the LoRA's concept, which some "slider" LoRAs are designed for.

## Using several LoRAs

Chain `Load LoRA` nodes: the MODEL and CLIP outputs of the first go into the second, and the second feeds the KSampler and text encoders. When stacking, lower each strength (for example 0.6–0.7 each), because their effects add up.

## Troubleshooting

| Problem | Likely cause |
| --- | --- |
| No visible effect | Missing trigger word, strength too low, or wrong base model |
| Garbled or noisy images | Strength too high, or LoRA made for a different base model |
| Error loading the LoRA | File is not for this model family, or the download was incomplete |

## You've finished the beginner course 🎉

You can now install ComfyUI, generate images from text and from pictures, understand every core node, tune the sampler, and extend models with LoRAs. That's the foundation for everything that comes next: ControlNet, inpainting, upscaling, video, and building your own workflows.

**Previous:** [Part 5](../05-image-to-image/) · **All parts:** [Zero to Hero series](../../series/zero-to-hero/)
