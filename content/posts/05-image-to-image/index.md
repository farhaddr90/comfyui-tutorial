---
title: "Part 5: Image-to-Image"
date: 2026-12-05
draft: false
weight: 5
series: ["Zero to Hero"]
tags: ["beginner", "image-to-image"]
summary: "Use an existing picture as the starting point: turn sketches into art, restyle photos, and control how much changes with denoise."
---

So far every image started from pure noise. **Image-to-image** starts from a picture you give it instead: a sketch, a photo, or one of your earlier generations. The model keeps its overall layout and repaints the details to match your prompt.

You only need to change two nodes in the default workflow.

## Build the workflow

Start from the default text-to-image workflow (Part 2), then:

1. **Add a `Load Image` node.** Double-click the canvas, search for *Load Image*, and choose your picture (or drag a file onto it). Files you load are copied into the `input/` folder.
2. **Add a `VAE Encode` node.** This is the opposite of VAE Decode: it turns pixels into a latent.
3. **Wire it:**
    - `Load Image` → **IMAGE** → `VAE Encode` **pixels**
    - `Load Checkpoint` → **VAE** → `VAE Encode` **vae**
    - `VAE Encode` → **LATENT** → `KSampler` **latent_image**
4. **Delete `Empty Latent Image`.** It's no longer needed; your picture now sets the size.
5. **Lower `denoise` on the KSampler** to `0.6`.

```text
Load Image ──► VAE Encode ──► KSampler (denoise 0.6) ──► VAE Decode ──► Save Image
                   ▲               ▲  ▲
Load Checkpoint ───┴─VAE    prompts ┘  └ MODEL
```

## Denoise is the key setting

`denoise` decides how much of your image is replaced with noise before the model repaints it.

| denoise | Result |
| --- | --- |
| 0.2–0.35 | Subtle: fix details, sharpen, small colour changes |
| 0.4–0.6 | Restyle: same composition, new look |
| 0.65–0.8 | Reimagine: rough layout kept, most details new |
| 1.0 | Your image is ignored entirely (same as text-to-image) |

## Tips

- **Size matters.** A huge photo means a huge latent: slow and prone to odd results. Add an **Upscale Image** node (set to a smaller size, such as 1024 px on the long side) between `Load Image` and `VAE Encode` to resize first.
- **Describe the result, not the change.** Write the prompt as if describing the final image ("oil painting of a cabin in snow"), not an instruction ("make it a painting").
- **Iterate.** Run at denoise 0.5, drag the result into Load Image, and run again for gradual refinement.

## Exercise

Draw a rough sketch in any paint program (a few coloured shapes for sky, ground and a house is enough), load it, and run it at denoise 0.55, 0.7 and 0.85 with the same seed. Watch how much of your sketch survives each time.

**Previous:** [Part 4](../04-samplers-steps-cfg/) · **Next:** [Part 6: Using LoRAs](../06-using-loras/)
