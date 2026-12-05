---
title: "Part 1: What Is ComfyUI and How to Install It"
date: 2026-12-05
draft: false
weight: 1
series: ["Zero to Hero"]
tags: ["beginner", "installation"]
summary: "What ComfyUI is, what hardware you need, three ways to install it, and where to put your first model."
---

ComfyUI is a free, open-source app for generating images and video with AI models such as Stable Diffusion, SDXL and Flux. Instead of a form with sliders, you build a **workflow**: boxes (nodes) connected by wires, where each node does one job. It looks technical at first, but it shows you exactly what happens at every step, and that is why it is the most flexible tool of its kind.

By the end of this part you will have ComfyUI running in your browser and a model ready to use.

## Why ComfyUI?

- **Free and local.** Everything runs on your own computer. No subscription, no upload limits, no one sees your prompts.
- **Transparent.** Each step of generation is a visible node you can inspect and change.
- **Shareable.** A whole workflow can be saved as a small `.json` file, or even hidden inside the PNG images it creates.
- **Extensible.** Thousands of community "custom nodes" add new models, tools and tricks.

## What hardware do you need?

| Hardware | Experience |
| --- | --- |
| NVIDIA GPU, 8 GB+ VRAM | Smooth for SD 1.5 and SDXL images |
| NVIDIA GPU, 12–24 GB VRAM | Comfortable for Flux and video models |
| NVIDIA GPU, 4–6 GB VRAM | Works with smaller models and lower resolutions |
| Apple Silicon Mac (M1 or newer) | Works; slower than a similar NVIDIA card |
| AMD GPU | Works, best on Linux |
| CPU only | Possible, but expect minutes per image |

You also want at least 16 GB of system RAM and plenty of disk space: a single model file is usually 2–7 GB, some much more.

## Cloud or local?

Before installing anything, decide where ComfyUI will run.

| | Comfy Cloud | Local (Desktop, portable or manual) |
| --- | --- | --- |
| Setup | None: runs in your browser | Install it and download models yourself |
| Hardware | Not needed | Your own GPU |
| Models and custom nodes | Curated, stable selection | Anything from the community, including experimental |
| Sharing | Share workflows by link | Share `.json` files or images |
| Cost | Paid usage | Free (you pay for your hardware and electricity) |
| Best for | Trying ComfyUI without a GPU | Production work, privacy, full control |

Comfy Cloud is the quickest way to start if you don't have a suitable GPU: sign up on [comfy.org](https://www.comfy.org/) and skip the rest of this page. The rest of this course works the same in both; where something only applies to a local install (like folders), it's marked.

## Three ways to install locally

Pick **one**.

### Option A: ComfyUI Desktop (easiest, Windows and macOS)

1. Download the installer from the official site, [comfy.org](https://www.comfy.org/download).
2. Run it and follow the setup wizard. It installs Python and everything else for you.
3. When it finishes, ComfyUI opens in its own window.

### Option B: Windows portable build

1. Go to the [ComfyUI releases page on GitHub](https://github.com/comfyanonymous/ComfyUI/releases) and download the portable `.7z` package for NVIDIA.
2. Extract it with [7-Zip](https://www.7-zip.org/) to a folder with a short path, such as `C:\ComfyUI`.
3. Double-click `run_nvidia_gpu.bat`.
4. Your browser opens at **http://127.0.0.1:8188**.

### Option C: Manual install (Linux, macOS, advanced users)

```bash
git clone https://github.com/comfyanonymous/ComfyUI.git
cd ComfyUI
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
# Install PyTorch for your GPU first: see https://pytorch.org/get-started/locally/
pip install -r requirements.txt
python main.py
```

Then open **http://127.0.0.1:8188** in your browser.

## The folders that matter

Inside your ComfyUI folder:

| Folder | What goes there |
| --- | --- |
| `models/checkpoints/` | Main models (Stable Diffusion, SDXL, …) |
| `models/loras/` | LoRA files (small style or character add-ons, see Part 6) |
| `models/vae/` | Optional VAE files |
| `models/controlnet/` | ControlNet models |
| `models/upscale_models/` | Upscaler models |
| `input/` | Images you load into workflows |
| `output/` | Every image you generate |
| `custom_nodes/` | Community extensions |

## Get your first model

ComfyUI ships without a model, so you need one before you can generate anything.

1. Go to [Hugging Face](https://huggingface.co/) or [Civitai](https://civitai.com/) and download a **checkpoint**. A good first choice is an **SDXL** model if you have 8 GB+ VRAM, or an **SD 1.5** model if you have less.
2. Prefer files ending in **`.safetensors`**. Avoid `.ckpt` files from unknown sources: they can contain executable code.
3. Put the file in `models/checkpoints/`.
4. In ComfyUI, press **R** (or refresh the page) so it sees the new file.

## Checklist

- [ ] ComfyUI opens in your browser or the Desktop app
- [ ] A `.safetensors` checkpoint is in `models/checkpoints/`

**Next:** [Part 2: Your First Image](../02-your-first-image/)
