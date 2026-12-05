# ComfyUI Tutorial – Zero to Hero

**Read it online: https://farhaddr90.github.io/comfyui-tutorial/**

A comprehensive, continuously updated, multilingual guide to mastering ComfyUI, taking you from absolute beginner to advanced professional.

This repository covers everything you need to know about ComfyUI, from understanding the fundamentals of node-based AI workflows to building complex, production-ready pipelines for image and video generation.

## 🎯 What You'll Learn

- **Zero to Hero:** A structured learning path, starting with the absolute basics and progressing to advanced techniques.
- **Complete Coverage:** Detailed explanations of ComfyUI nodes, models, checkpoints, LoRAs, samplers, workflows, ControlNet, inpainting, video generation, and much more.
- **Hands-on Tutorials:** Practical, step-by-step examples and real-world projects.
- **Workflow Engineering:** Learn to design, optimize, organize, share, and automate complex workflows.
- **Backend Integration:** Explore ComfyUI APIs and how to integrate AI generation into your own applications and services.
- **Multilingual Content:** Tutorials available in multiple languages to make AI education accessible to everyone.
- **Always Up to Date:** Continuously maintained and updated with new features, models, tools, techniques, and community discoveries.

## 🚀 Our Mission

Make ComfyUI accessible to everyone, regardless of their technical background. Whether you're an artist, developer, content creator, or AI enthusiast, this repository aims to become your go-to resource for learning and mastering ComfyUI.

**Start from zero. Learn every detail. Build without limits.**

## 📁 Repository Layout

| Path | What's there |
| --- | --- |
| `content/posts/` | One folder per tutorial: `index.md` (plus `index.<lang>.md` translations), images, and workflow `.json` files |
| `content/about.md` | The About page (translations in `about.<lang>.md`) |
| `hugo.toml` | Site settings, languages and menus |
| `.github/workflows/hugo.yml` | Builds and publishes the site on every push to `main` |

## ✍️ Writing a Tutorial Locally

Requires [Hugo extended](https://gohugo.io/installation/) and Git.

```bash
git clone --recurse-submodules git@github.com:farhaddr90/comfyui-tutorial.git
cd comfyui-tutorial
hugo new content posts/my-tutorial/index.md
hugo server -D
```

Open http://localhost:1313/comfyui-tutorial/, write the post, set `draft: false`, then commit and push.

## 🌍 Languages

The site is available in English (default, at `/`), Persian (`/fa/`, right-to-left), Spanish (`/es/`), German (`/de/`) and Simplified Chinese (`/zh/`). A language switcher appears in the header.

To translate a tutorial, add a file with the language code next to the original in the same folder:

```
content/posts/my-tutorial/
├── index.md       # English
├── index.fa.md    # Persian
├── index.es.md    # Spanish
├── index.de.md    # German
├── index.zh.md    # Chinese
└── workflow.json  # shared by all languages
```

Hugo links the versions automatically. A post only appears in the languages it has been translated into. Site titles, menus and home-page text for each language live under `[languages.*]` in `hugo.toml`.

## ⭐ Contributing

Contributions, suggestions, and improvements are always welcome! Open an issue with an idea or correction, or send a pull request with a new or improved tutorial.
