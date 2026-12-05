---
title: "Part 9: Templates, Sharing and the API"
date: 2026-12-05
draft: false
weight: 9
series: ["Zero to Hero"]
tags: ["templates", "sharing", "api", "developers"]
summary: "Start from templates instead of a blank canvas, share workflows the right way, and run any workflow from your own code through ComfyUI's HTTP API."
---

The best ComfyUI users rarely build from scratch. They start from a working workflow, understand it (Part 7), and adapt it. This part covers where to find those workflows, how to share your own, and how to run any workflow from code.

## Three sizes of reusable work

| | What it is | Use it to |
| --- | --- | --- |
| **Template** | A complete, ready-to-run workflow for one task (text-to-image with Flux, image-to-video with a given model, …) | Get a result fast, and learn by inspecting a full working graph |
| **Blueprint** | A small bundle of nodes that does one job (an upscale stage, a face fix), usually packaged as a subgraph | Drop a proven technique into your own workflow |
| **Workflow** | Any graph you've built, saved as JSON | Keep, version and share your own work |

### Templates

Open the **Templates** panel (sidebar or workflow menu). Templates are grouped by task and model. When you open one:

- If models are missing, ComfyUI usually lists them with download links. Locally, check the target folder it names.
- **Watch for API nodes.** Some templates use *partner API nodes* that call paid external services and use Comfy credits. Templates that run models on your own GPU (or the Cloud's built-in models) don't have that cost. The node's label tells you which is which.

More community workflows are on [Comfy Hub](https://www.comfy.org/) and on model pages on [Civitai](https://civitai.com/) and [Hugging Face](https://huggingface.co/), which often include an example workflow.

## Sharing workflows

| Method | Includes | Notes |
| --- | --- | --- |
| **PNG output** | The full workflow, embedded | Just drag the image onto a canvas. Some sites strip metadata, so share the original file |
| **Workflow `.json`** (Export) | Nodes, settings **and** layout | The standard way to share or keep in Git |
| **Link** (Comfy Cloud) | The workflow, ready to open | Easiest for people also on Cloud |
| **Video output** | Not reliably | Also share the `.json`, or one frame saved as PNG |

Before sharing, list the models and custom nodes the workflow needs, and where to get them. That's the most common reason a shared workflow fails for someone else.

## Two kinds of JSON export

Open the workflow menu and you'll see two exports:

- **Export:** the UI format. Nodes plus positions, groups, colours and sizes. Use it to share with people.
- **Export (API):** the API format. Only the nodes and their inputs, keyed by node ID, with no layout. Use it for code. (If you don't see it, enable dev mode options in the settings.)

An API-format file looks like this:

```json
{
  "3": {
    "class_type": "KSampler",
    "inputs": {
      "seed": 42, "steps": 25, "cfg": 7, "sampler_name": "dpmpp_2m", "scheduler": "karras", "denoise": 1,
      "model": ["4", 0], "positive": ["6", 0], "negative": ["7", 0], "latent_image": ["5", 0]
    }
  },
  "6": {
    "class_type": "CLIPTextEncode",
    "inputs": { "text": "a cozy cabin in the snow", "clip": ["4", 1] }
  }
}
```

A wire is written as `["<source node id>", <output index>]`. So `"model": ["4", 0]` means "output 0 of node 4". That's the typed dataflow graph from Part 7, in plain JSON.

## Running a workflow from code

A running ComfyUI (local, default port 8188) exposes an HTTP API:

| Endpoint | Purpose |
| --- | --- |
| `POST /prompt` | Queue a workflow (API format). Returns a `prompt_id` |
| `GET /history/{prompt_id}` | When finished: the outputs, including file names |
| `GET /view?filename=…&subfolder=…&type=output` | Download an output file |
| `GET /queue` | See what's running and waiting |
| `WS /ws?clientId=…` | Live progress events while it runs |

A minimal Python client, using only the standard library:

```python
import json, time, uuid, urllib.parse, urllib.request

SERVER = "http://127.0.0.1:8188"

# 1. Load a workflow exported with "Export (API)"
with open("workflow_api.json", encoding="utf-8") as f:
    workflow = json.load(f)

# 2. Change inputs. Node IDs come from your own export.
workflow["6"]["inputs"]["text"] = "a red fox in a misty forest, photograph"
workflow["3"]["inputs"]["seed"] = 1234

# 3. Queue it
body = json.dumps({"prompt": workflow, "client_id": str(uuid.uuid4())}).encode()
req = urllib.request.Request(f"{SERVER}/prompt", data=body,
                             headers={"Content-Type": "application/json"})
prompt_id = json.load(urllib.request.urlopen(req))["prompt_id"]

# 4. Wait for it to finish (simple polling; use the WebSocket for live progress)
while True:
    history = json.load(urllib.request.urlopen(f"{SERVER}/history/{prompt_id}"))
    if prompt_id in history:
        break
    time.sleep(1)

# 5. Download every output image
for node_output in history[prompt_id]["outputs"].values():
    for img in node_output.get("images", []):
        query = urllib.parse.urlencode({"filename": img["filename"],
                                        "subfolder": img["subfolder"],
                                        "type": img["type"]})
        with urllib.request.urlopen(f"{SERVER}/view?{query}") as r, open(img["filename"], "wb") as out:
            out.write(r.read())
        print("saved", img["filename"])
```

This is how ComfyUI becomes a backend: design and test the workflow visually, export it in API format, and let your app fill in the prompt, seed or input image.

> **Security:** ComfyUI's API has no authentication by default. Keep it on `127.0.0.1`, or put it behind your own authenticated service. Never expose port 8188 directly to the internet.

## Exercises

- Open an interesting template and run it.
- Find two templates or blueprints that do a similar job and compare how their graphs differ.
- Export one of your workflows in both formats and compare the files.
- Run the Python script above against your own exported workflow.

**Previous:** [Part 8](../08-organizing-workflows/) · **All parts:** [Zero to Hero series](../../series/zero-to-hero/)
