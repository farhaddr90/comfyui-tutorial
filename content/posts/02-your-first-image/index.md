---
title: "Part 2: Your First Image"
date: 2026-12-05
draft: false
weight: 2
series: ["Zero to Hero"]
tags: ["beginner", "text-to-image"]
summary: "Find your way around the ComfyUI canvas, run the default workflow, and save and reload your work."
---

In this part you will generate your first image using the **default workflow** that ComfyUI loads on first start, and learn the handful of moves you need to get around.

## Moving around the canvas

| Action | How |
| --- | --- |
| Pan | Drag with the middle mouse button or on empty space (or hold Space and move the mouse) |
| Zoom | Mouse wheel |
| Fit the whole graph on screen | Press **.** (period) |
| Add a node | Double-click empty space and type its name. The search suggests nodes that fit, plus your recent and favourite ones |
| Resize a node | Drag its bottom-right corner |
| Connect two nodes | Drag from an output dot to a matching input dot |
| Delete a node | Select it and press Delete |
| Run the workflow | Click **Run** / **Queue**, or press **Ctrl + Enter** |

Wires are colour-coded by data type, and you can only connect matching types: a purple MODEL output can't plug into a yellow CLIP input.

## The sidebar

The bar on the left edge is your library. Depending on your version it has tabs for:

- **Assets / Queue:** images and videos you've generated
- **Nodes:** every node, browsable by category
- **Models:** the models ComfyUI can see
- **Workflows:** your saved workflows
- **Templates:** ready-to-run example workflows (see Part 9)

## The default workflow

If your canvas is empty, open the workflow menu and choose **Load Default** (or start a new workflow from the built-in templates and pick the basic text-to-image one). You will see seven nodes:

```text
Load Checkpoint ──MODEL──────────────────────────┐
      │                                          ▼
      ├──CLIP──► CLIP Text Encode (positive) ──► KSampler ──► VAE Decode ──► Save Image
      ├──CLIP──► CLIP Text Encode (negative) ──►    ▲             ▲
      │                       Empty Latent Image ───┘             │
      └──VAE──────────────────────────────────────────────────────┘
```

You don't need to understand each node yet; Part 3 explains them. For now, just use it.

## Generate an image in five steps

1. **Pick a model.** In **Load Checkpoint**, click the model name and choose the file you downloaded in Part 1.
2. **Write a prompt.** In the top **CLIP Text Encode** box (the positive prompt), describe what you want:

    ```text
    a cozy wooden cabin in a snowy forest at dusk, warm light in the windows, highly detailed, photograph
    ```

3. **Write a negative prompt.** In the second box, list what you *don't* want:

    ```text
    blurry, low quality, watermark, text
    ```

4. **Set the size.** In **Empty Latent Image**, use `512 × 512` for SD 1.5 models or `1024 × 1024` for SDXL models.
5. **Run it.** Press **Ctrl + Enter**. Nodes light up in turn as they work, and the result appears in **Save Image**.

The image is also saved to the `output/` folder.

## Saving and reloading workflows

- **Save a workflow:** open the workflow menu and choose **Save** (or press **Ctrl + S**). Use **Export** to get a `.json` file to share.
- **Load a workflow:** drag a `.json` file onto the canvas.
- **The secret trick:** every PNG that ComfyUI saves contains the full workflow that made it. Drag one of your output images onto the canvas and the exact workflow, prompt and settings come back.

## Things to try

- Click **Run** again: you get a different image, because the seed changes each time (more on that in Part 3).
- Change one word in the prompt and compare.
- Try a wide image: `1216 × 832` on SDXL.
- Create a new blank workflow and add three nodes using double-click search.
- Drag one of your generated images onto the canvas and inspect the workflow that comes back.

**Previous:** [Part 1](../01-what-is-comfyui/) · **Next:** [Part 3: Understanding the Core Nodes](../03-core-nodes/)
