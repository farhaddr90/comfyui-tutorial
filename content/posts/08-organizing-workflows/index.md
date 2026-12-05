---
title: "Part 8: Organising Big Workflows – Reroutes, Groups, Subgraphs and App Mode"
date: 2026-12-05
draft: false
weight: 8
series: ["Zero to Hero"]
tags: ["workflow-engineering", "subgraphs", "organisation"]
summary: "Keep large graphs readable and shareable: reroute wires, group nodes, package them into subgraphs, and turn a workflow into a simple app."
---

Real workflows grow fast: thirty, fifty, a hundred nodes. Without some organisation they become a plate of spaghetti nobody (including future you) can debug. This part covers the tools ComfyUI gives you, from simplest to most powerful.

## The layout rule

Lay the graph out like reading a page: **left to right, top to bottom, in the order things happen.** Loaders on the left, sampling in the middle, outputs on the right. Anyone opening your workflow can then follow the data with their eyes.

## Reroute nodes: bend the wires

A **Reroute** node is a tiny pass-through dot. Put one in a wire to route it around other nodes, reduce crossings, or split one output to several places neatly.

- Add one: double-click the canvas and search *Reroute*, then wire it in.
- One reroute can feed many inputs, a tidy way to share a single `MODEL` or `VAE` across the graph.

## Get / Set nodes: wireless connections

For values used all over a big graph (the model, the VAE, the CLIP), long wires become unmanageable. **Set** and **Get** nodes act like named variables:

- A **Set** node takes an input and gives it a name, e.g. `vae`.
- Any **Get** node set to `vae` outputs that value anywhere on the canvas, with no wire.

These come from a popular custom node pack (KJNodes), not ComfyUI core, so install it through the ComfyUI Manager first. Use them for "global" values only. Too many invisible connections make a graph harder to follow, not easier.

## Groups (frames): label the sections

A **group** is a coloured, titled box around related nodes, such as "Models", "Prompt", "Upscale".

- Select nodes and press **Ctrl + G** to wrap them in a group, then double-click the title to rename it.
- Moving a group moves everything inside it.
- You can bypass or mute a whole group at once, handy for switching an optional stage (like upscaling) on and off.

## Subgraphs: package nodes into one node

A **subgraph** turns a selection of nodes into a single, reusable node, like extracting a function in code.

1. Select the nodes you want to package (for example the whole upscale stage).
2. Right-click and choose **Convert to Subgraph**.
3. Open the subgraph to edit its inside; outside, it looks like one clean node.

Then design its interface:

- **Choose which inputs to expose**, such as the prompt or image size, and keep the rest hidden inside.
- **Rename ports** so collaborators know what to plug in.
- **Arrange and hide widgets** so only the useful controls show.

A well-made subgraph lets someone use a complex technique without ever seeing its fifty internal nodes. Saved subgraphs can be reused in other workflows; these reusable bundles are often called **blueprints** (Part 9).

## App Mode: a workflow as a simple tool

Recent versions of ComfyUI can present a workflow as an **app**: a clean form with just the inputs and outputs you choose, and no graph.

1. Choose the inputs to expose (for example *Prompt*, *Seed*, *Image size*) and give them friendly names.
2. Choose the output node(s) whose results should be shown.
3. Preview the app, then share it.

This is ideal for teammates or clients who need the result of your workflow but not its internals. The exact menu location depends on your ComfyUI version and whether you use Cloud or Desktop.

## Exercise

Take the image-to-image workflow from Part 5 and:

1. Lay it out left to right.
2. Put the loaders in a group called **Models** and the prompts in **Prompt**.
3. Convert the `Load Image` → `Upscale Image` → `VAE Encode` chain into a subgraph called **Prepare Input**, exposing only the image and target size.

**Previous:** [Part 7](../07-mental-model/) · **Next:** [Part 9: Templates, Sharing and the API](../09-templates-sharing-api/)
