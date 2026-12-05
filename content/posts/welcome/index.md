---
title: "Welcome"
date: 2026-12-05
draft: false
tags: ["meta"]
summary: "What this blog is and how posts are organised."
---

This blog collects step-by-step ComfyUI tutorials.

## How posts are organised

Each post lives in its own folder under `content/posts/`. The folder holds:

- `index.md`: the post text
- screenshots and result images
- the ComfyUI workflow `.json`, so you can download it and drop it into ComfyUI

## Adding a new post

```powershell
hugo new content posts/my-first-workflow/index.md
hugo server -D
```

Set `draft: false` when it's ready, then commit and push. The site rebuilds automatically.
