# CLAUDE.md

Context for Claude working in this repository.

## What this is

**ComfyUI Tutorial – Zero to Hero**: a free, multilingual ComfyUI course published as a Hugo static site.

- Live site: https://farhaddr90.github.io/comfyui-tutorial/
- Repo: `git@github.com:farhaddr90/comfyui-tutorial.git` (branch `main`)
- Stack: Hugo extended (0.171.0) + PaperMod theme (git submodule in `themes/PaperMod`)
- Deploy: `.github/workflows/hugo.yml` builds and publishes to GitHub Pages on every push to `main` (Pages source = GitHub Actions). Takes ~1 minute.

## Setup on a new machine

```bash
git clone --recurse-submodules git@github.com:farhaddr90/comfyui-tutorial.git
cd comfyui-tutorial
hugo server -D          # preview at http://localhost:1313/comfyui-tutorial/
```

Install Hugo on Windows with `winget install Hugo.Hugo.Extended` (open a new terminal afterwards so PATH updates).
If the theme folder is empty: `git submodule update --init --recursive`.

## Content conventions

- One folder per post: `content/posts/<NN-slug>/index.md`, with images and workflow `.json` files in the same folder.
- Course parts use `series: ["Zero to Hero"]` and `weight: N` (weight sets list order: Part 1 first). Titles start with `Part N:`.
- Each part ends with Previous / Next links using relative paths (`../NN-slug/`).
- Front matter: `title`, `date`, `draft`, `weight`, `series`, `tags`, `summary`.
- Writing style: beginner-friendly, short sentences, tables for comparisons, a hands-on exercise per part, no invented facts about ComfyUI. Flag version-dependent UI (menu names change between releases).

## Languages

English is default at `/`; Persian `fa` (RTL), Spanish `es`, German `de`, Simplified Chinese `zh` under `/<code>/`.

- Translations sit next to the original: `index.fa.md`, `about.de.md`, etc. Hugo links them automatically.
- Per-language title, description, home intro and menus are under `[languages.*]` in `hugo.toml`. Menus use `pageRef` so they resolve per language.
- A post only appears in languages it has been translated into.
- Existing translations (About, Search, Welcome) were machine-written and not yet reviewed by native speakers.

## Course status

| Part | Folder | Topic |
| --- | --- | --- |
| 1 | `01-what-is-comfyui` | Cloud vs local, hardware, install, folders, first model |
| 2 | `02-your-first-image` | Canvas controls, sidebar, default workflow, saving/reloading |
| 3 | `03-core-nodes` | Latent space and the 7 default nodes |
| 4 | `04-samplers-steps-cfg` | Seed, steps, CFG, samplers, schedulers, recipes |
| 5 | `05-image-to-image` | Load Image + VAE Encode, denoise |
| 6 | `06-using-loras` | LoRA wiring, strengths, stacking |
| 7 | `07-mental-model` | Data types, 6-slot skeleton, 7 node families, image vs video |
| 8 | `08-organizing-workflows` | Reroute, Get/Set (KJNodes), groups, subgraphs, App Mode |
| 9 | `09-templates-sharing-api` | Templates/blueprints, sharing, API export, Python client |

All nine parts are English only.

## Open to-dos

- Translate Parts 1–9 into fa, es, de, zh.
- Add real screenshots and exported workflow `.json` files to each part (none yet; workflows are shown as text diagrams).
- Verify the Part 9 Python API script against a running ComfyUI, and the App Mode / subgraph menu steps against the current ComfyUI version.
- Planned next topics: ControlNet, inpainting and masks, upscaling, Flux, video generation (Wan / LTX-Video / HunyuanVideo), custom nodes and ComfyUI Manager.

## Workflow for changes

Edit → `hugo` (should build with no warnings) → commit → push to `main` → check the Actions run and the live page.
