---
title: "Sandburg: A Workshop Container for Coding Agents, Running on RunPod"
date: 2027-01-16
draft: true
author: "Stephan Michard"
authorLink: "https://stephan.michard.io"
categories: ["Tools"]
tags: ["AI","runpod","mcp","engineering"]
thumbnail: "/images/posts/post_53/overview.png"
toc:
  enable: false
status: RTP
---

{{< figure src="/images/posts/post_53/overview.png" title="The Sandburg landing page with links to all running services" >}}

# Introduction

In this post, I want to describe *Sandburg*, a project created by my friend [Bugra Turan](https://www.linkedin.com/in/bugra-turan/). The idea for Sandburg was his. When he showed it to me in action, I liked it so much that I ended up contributing a few features.

Sandburg is German for sandcastle, which fits. It is a development-ready container that bundles a set of applications for engineering and creative work, each wired up so that a coding agent can use it. It can run in a homelab with *docker compose*, or it can be deployed on a NeoCloud provider that rents out GPUs by the hour. In this post I describe the second option, using *RunPod*. I covered RunPod in more detail in [Extending the Local AI Stack with On-Demand GPU Inference on RunPod]({{< relref "post_24.md" >}}) back in March 2026. With a GPU attached, Blender renders, image generation and local model inference finish in seconds instead of minutes.

# What is inside the container

Sandburg is a single Docker image. On the engineering side it ships *Blender* for 3D modelling and rendering, *FreeCAD* for parametric CAD, *KiCad* for schematics and PCB layout, *build123d* for CAD written as Python, *Inkscape* for vector graphics, *OpenModelica* for system simulation and *ngspice* for circuit simulation. On the AI side there is *ComfyUI* with FLUX.2 [klein] from Black Forest Labs for image generation, a *vLLM* inference server, a voice service for speech output and transcription, and *OpenCode* as a browser-based coding agent. A *Chromium* browser rounds it off.

Most of these applications come with their own MCP server. This is where it gets useful: an agent connected to those MCP servers can open a FreeCAD document, place parts on a PCB in KiCad, run a SPICE simulation or start a Cycles render in Blender. Blender, FreeCAD and the browser run on a virtual desktop, so you can watch the agent work and take over with mouse and keyboard whenever you want.

# Reaching Sandburg through Tailscale

The detail I like most about Sandburg is that it joins your *Tailscale* tailnet on startup. The container shows up as a regular device named `sandburg`, so any client on the same tailnet can reach it by name. On RunPod this means you do not expose a single port to the internet. Typing `sandburg` into the browser opens the landing page, wherever the pod happens to run.

Tailscale runs in userspace mode inside the container, so it needs no extra privileges. That matters on RunPod, where you do not control the host.

# Deploying Sandburg on RunPod

The deployment takes three steps: a Tailscale auth key, two secrets on RunPod and a pod template.

1. **Create a Tailscale auth key.** In the Tailscale admin console under *Settings > Keys*, create a key that is reusable (so every new pod can join), ephemeral (so terminated pods drop off the tailnet on their own) and tagged with `tag:sandburg`.

2. **Store two secrets on RunPod.** Under *Secrets*, create `ts_authkey` with the Tailscale key and `sandburg_token` with a token of at least 16 characters. The token protects the MCP endpoints and the vLLM API.

3. **Create a pod template.** Use the image `ghcr.io/trn84/sandburg:latest`, a 50 GB container disk and a 100 GB volume mounted at `/workspace`. The volume holds PyTorch, the models and your project files, so they survive a pod restart. Leave the list of exposed ports empty. Then set the environment variables:

```bash
TS_AUTHKEY={{ RUNPOD_SECRET_ts_authkey }}
SANDBURG_TOKEN={{ RUNPOD_SECRET_sandburg_token }}
ENABLE_COMFYUI=1
ENABLE_VLLM=1
OPENROUTER_API_KEY={{ RUNPOD_SECRET_OPENROUTER_KEY }} # optional, for OpenCode
```

ComfyUI, vLLM and the voice service are off by default and switched on with their `ENABLE_*` variables. vLLM needs an NVIDIA GPU. On a 24 GB card, FLUX.2 [klein] fits next to the default language model, because vLLM only reserves half of the VRAM by default.

The first start is slow. PyTorch, the image model and the vLLM environment are installed onto the volume, which takes a while. Later starts reuse what is already there.

{{< figure src="/images/posts/post_53/runpod_template.png" title="RunPod template for Sandburg with secrets and no exposed ports" >}}

# The landing page

Once the pod has joined the tailnet, `http://sandburg/` opens the dashboard. From there you get to:

- a file browser for `/workspace`, which also speaks WebDAV
- the virtual desktop in the browser via noVNC, where Blender, FreeCAD and Chromium run
- ComfyUI
- OpenCode
- a web terminal
- a status page that shows which services are up, still starting, down or switched off

OpenCode can use models hosted on *OpenRouter*, or the model served by the local vLLM instance. The default local model is [Qwen3-8B FP8](https://huggingface.co/Qwen/Qwen3-8B-FP8), which supports tool calling. In the second setup, prompts never leave the pod.

{{< figure src="/images/posts/post_53/sandburg_landingpage.png" title="Sanburg landingpage accessible through the local browser" >}}

# Using Sandburg from Claude Code

OpenCode on the pod is one way to work with the tools. The other is to connect a coding agent on your laptop. For *Claude Code*, Bugra built a plugin that sets up all MCP servers in one go:

```bash
claude plugin marketplace add trn84/sandburg
claude plugin install sandburg@sandburg
```

Then configure the address and the token:

```bash
/plugin configure sandburg@sandburg
```

The address defaults to `sandburg`, the Tailscale name. If you let the pod generate a token instead of setting one, you can read it in the web terminal with `cat /workspace/.sandburg-token`. The plugin stores it in the system keychain.

Besides the MCP configuration, the plugin adds a skill that explains the folder layout of the pod to Claude, and a small `sandburg` command-line tool for moving files:

```bash
sandburg status                      # reachable? which services are up?
sandburg ls freecad                  # list a folder on the pod
sandburg get freecad/enclosure.stl   # download a result
sandburg put drawing.step freecad/   # upload a file
```

From here on the session on my laptop drives the applications, while every computation runs in the container on RunPod.

## From a picture to a printable part

A simple example: give Claude a link to a photo of an object, say a broken bracket or a cable holder, and ask it to build a model for a 3D printer. Claude writes the geometry with FreeCAD on the pod, exports an STL, and fetches the file to your laptop with `sandburg get`. If the proportions are off, you open the FreeCAD document on the desktop and fix it by hand or describe the change to the agent. You can then ask Blender for a rendered preview, or have ComfyUI generate a product shot.

## An enclosure and its circuit board

The example from Bugra's [announcement on LinkedIn](https://lnkd.in/p/di3WyAHA) goes further and chains several tools together. The agent designs an enclosure in FreeCAD, lays out the matching PCB in KiCad, checks the circuit with ngspice and renders the assembled result in Blender. Each step runs through a different MCP server, and the files stay in the same workspace on the pod, so the agent can pass the board outline from KiCad to FreeCAD without a detour through your laptop.

{{< figure src="/images/posts/post_52/blender_render.png" title="A Blender render created by the agent on the pod" >}}

# How I use Sandburg

I mostly use Sandburg for two things. The first is trying out new state of the art models from Hugging Face. The vLLM model is set with the `VLLM_MODEL` variable, so testing a new release means changing one line in the template and picking a GPU large enough for it. Since the OpenCode agent and the MCP tools are already there, I can see right away how a model handles tool calls, instead of only chatting with it.

The second is image generation with ComfyUI. On my laptop, image generation takes long enough that I lose interest. On a rented GPU, it does not.

# A word on security

Several of the bundled tools can execute arbitrary Python, so anyone with the token effectively has a shell in the container. The web interfaces have no password at all; the tailnet is the login. That is fine as long as the ACL limits the pod to your own devices, and it is the reason not to expose ports on RunPod. I also would not log into important accounts in the pod's browser, since an agent browsing third-party sites is open to prompt injection.

# Conclusion

Sandburg puts a set of engineering applications, a local model server and image generation into one container and makes all of them reachable for a coding agent. Running it on RunPod adds a GPU when I need one, and Tailscale keeps the whole thing off the public internet. The credit for the idea and the core of the project goes to Bugra. I am glad I got to add a few pieces.
# References

- Sandburg on GitHub - [link](https://github.com/trn84/sandburg)
- Sandburg release 0.1.0 - [link](https://github.com/trn84/sandburg/releases/tag/v0.1.0)
- Extending the Local AI Stack with On-Demand GPU Inference on RunPod - [link]({{< relref "post_24.md" >}})
- RunPod - [link](https://www.runpod.io/)
- Tailscale: Auth keys - [link](https://tailscale.com/kb/1085/auth-keys)
- Model Context Protocol - [link](https://modelcontextprotocol.io/)
- OpenCode - [link](https://opencode.ai/)
- vLLM - [link](https://docs.vllm.ai/)
- ComfyUI - [link](https://github.com/comfyanonymous/ComfyUI)
- FreeCAD MCP server - [link](https://github.com/neka-nat/freecad-mcp)
- build123d - [link](https://github.com/gumyr/build123d)
