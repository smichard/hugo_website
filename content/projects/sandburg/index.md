---
title: "Sandburg"
date: 2027-01-16
draft: true
summary: "A container that gives coding agents Blender, FreeCAD, KiCad, ComfyUI, vLLM and more, reachable through MCP and Tailscale."
github: "https://github.com/trn84/sandburg"
weight: 7
---

**Sandburg** is a project created by my friend [Bugra Turan](https://www.linkedin.com/in/bugra-turan/). The idea and the core of the project are his. When he showed it to me in action, I liked it immediately and had some ideas I wanted to contribute.

Sandburg, German for sandcastle, is a single Docker image that bundles applications for engineering and creative work: Blender, FreeCAD, KiCad, build123d, Inkscape, OpenModelica and ngspice, plus ComfyUI for image generation, a vLLM inference server, a voice service, OpenCode and a Chromium browser. Most of these come with their own MCP server, so a coding agent can open a FreeCAD document, lay out a PCB in KiCad, run a SPICE simulation or start a render in Blender. Blender, FreeCAD and the browser run on a virtual desktop, so you can watch the agent work and take over whenever you want.

The container runs in a homelab with docker compose or on a GPU cloud such as RunPod. On startup it joins your Tailscale tailnet as a device named `sandburg`, so no port has to be exposed to the internet. For Claude Code there is a plugin that sets up all MCP servers in one go and adds a small command-line tool for moving files to and from the pod.

The accompanying post walks through the deployment on RunPod, the landing page, connecting Claude Code, and a few examples of what an agent can build with it.  
Feedback and pull requests are welcome, especially from people who work with CAD, electronics or simulation.

## References
- Blog Post - [link]({{< ref "/posts/post_53.md" >}})
- GitHub Repository - [link](https://github.com/trn84/sandburg)
- Bugra Turan on LinkedIn - [link](https://www.linkedin.com/in/bugra-turan/)
