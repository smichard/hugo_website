---
title: "Tessera: Every Coding Agent as a Tile in the Browser"
date: 2027-01-23
draft: true
author: "Stephan Michard"
authorLink: "https://stephan.michard.io"
categories: ["Tools"]
tags: ["AI","agents","observability","opentelemetry"]
thumbnail: "/images/posts/post_54/overview.png"
toc:
  enable: false
---

{{< figure src="/images/posts/post_54/overview.png" title="Tessera with one tab per project and a tile for every session and subagent" >}}

# Introduction

In this post, I want to describe *tessera*, another project created by my friend [Bugra Turan](https://www.linkedin.com/in/bugra-turan/). Bugra works on machine learning in science and education, and he builds useful tools he can use during his work and lectures. I first introduced him in [an earlier post]({{< relref "post_53.md" >}}) as the creator of Sandburg, the workshop container for coding agents. Tessera makes it easier to see what coding agents are working on.

When Claude Code starts a few subagents or runs a workflow, the terminal shows the parent session and little else. What each subagent is doing, which command it is waiting on and what the whole thing costs stays hidden until the end. Tessera is a dashboard that runs on your own machine and shows all of this live in the browser. Every session, subagent and workflow agent gets its own tile, grouped by project. The name is Latin for a single stone in a mosaic.

# What the dashboard shows

Tessera opens one tab per git repository, with the current branch and a status dot. Green means the agent is working, yellow means it is waiting for you. An *All* view puts the sessions next to each other as columns. Each session header shows the model, the context usage and the cost so far.

Below the header sit the tiles. A tile shows the prompt, a live feed of tool calls with terminal output, file contents and diffs, followed by the response, the tokens, the cost and any errors. Between events, the tile still says what is going on, for example a command that has been running for 40 seconds or an agent that is thinking. Subagents hang off their parent through pipes, which animate while the subagent works and turn red when it fails. A finished subagent collapses to its final result. Tiles can be dragged, resized and removed, and snap to a grid.

Two smaller features I find useful. The dashboard shows the 5-hour and weekly usage limits of Claude Code and Codex as bars with a pace marker, so you can see whether the current rate will run out before the window resets. And it handles several accounts, each with its own config directory, with a switch between them in one click.

Claude Code is set up by default. *Codex*, *opencode*, *pi* and *Antigravity* can be added with a flag during setup.

# How it works

The design is deliberately small. Tessera is a single Node.js server with no dependencies and a single HTML file for the interface, without a build step. The server binds to `127.0.0.1` on port 4318 and keeps everything in memory.

The main data source is the OpenTelemetry export that is built into Claude Code. The server acts as an OTLP receiver for logs, traces and metrics, so Claude Code sends its telemetry straight to it. The usual setup for Claude Code telemetry puts an OpenTelemetry Collector, Prometheus, Loki and Grafana in between. Tessera skips all of that. On top of the telemetry, it reads the session transcripts, polls `claude agents --json` every six seconds and checks `claude auth status --json`. The usage limits come from a small status line forwarder that passes the `rate_limits` field to the dashboard and keeps any status line you already have.

The other agents use adapters. Codex sends OpenTelemetry logs and leaves session files, opencode sends spans, and pi and Antigravity are read from their local transcripts without any change to their configuration.

# Installing tessera

The installation needs Node.js 18 or newer:

```bash
git clone https://github.com/trn84/agent-tiles.git
cd agent-tiles
node setup.js install
```

Then open `http://localhost:4318`. The installer copies the app to `~/.tessera/app`, adds the telemetry variables and the status line forwarder to the `settings.json` of each Claude config, adds a `claude` shell function for switching accounts and registers an autostart service with launchd, systemd or the Windows Startup folder. It backs up every file before changing it.

A few options are worth knowing:

```bash
node setup.js install --all-agents    # also set up Codex, opencode, pi and Antigravity
node setup.js install --no-autostart  # no launchd or systemd service
node setup.js status                  # check what is installed
node setup.js uninstall               # restore the backups
```

Claude Code reads the telemetry variables only at startup, so sessions that were already running before the installation will not show up until you restart them.

When Bugra first showed me Tessera, I liked it right away and ended up contributing a few features myself. I find it useful to see at a glance which agents are still working and which ones are waiting for me. I also find it fascinating to follow what happens under the hood as an agent works through a prompt. You can watch it call tools and see which parts of the work it hands off to subagents.

{{< figure src="/images/posts/post_54/subagents.png" title="Subagents connected to their parent session through pipes" >}}

# Where it fits next to Herdr and MLflow

I already have two tools around my coding agents. *Herdr*, which I described in [an earlier post]({{< relref "post_39.md" >}}) and [revisited recently]({{< relref "post_52.md" >}}), is where the agents run. It gives every project a pane and shows the state of each agent in a sidebar. *MLflow*, which I set up for [tracing my agents]({{< relref "post_51.md" >}}), records every turn so I can look at tokens and tool calls afterwards.

Tessera fills the gap between the two. It does not start or steer agents, and it does not keep a history. It shows what is happening right now, at the level of single subagents, which neither Herdr nor MLflow does. Claude Code has its own agent view as a research preview, but subagents do not get their own rows there.

The MLflow integration for Claude Code uses hooks rather than OpenTelemetry, so the two should work side by side. I have not checked that in practice yet. 

# Conclusion

Tessera turns the telemetry that Claude Code already produces into a live view of every session and subagent, with costs and usage limits next to it. It runs as one small Node.js process and needs neither a collector nor a database. For my setup, it adds the live view that Herdr and MLflow do not cover. The idea and the code are Bugra's, and the project is open source under the MIT license, so it is easy to try and easy to remove again.

# References

- Tessera on GitHub - [link](https://github.com/trn84/agent-tiles)
- Bugra Turan on LinkedIn - [link](https://www.linkedin.com/in/bugra-turan/)
- Sandburg: A Workshop Container for Coding Agents, Running on RunPod - [link]({{< relref "post_53.md" >}})
- Tracing My Agents with MLflow - [link]({{< relref "post_51.md" >}})
- Herdr: Panes for My Folders, One Place for My Agents - [link]({{< relref "post_39.md" >}})
- Herdr Revisited: Remote Machines and a Skill for Claude - [link]({{< relref "post_52.md" >}})
- Claude Code: Monitoring with OpenTelemetry - [link](https://code.claude.com/docs/en/monitoring-usage)
- Claude Code: Agent view - [link](https://code.claude.com/docs/en/agent-view)
- OpenTelemetry Protocol (OTLP) - [link](https://opentelemetry.io/docs/specs/otlp/)
- Tailscale Serve - [link](https://tailscale.com/kb/1312/serve)
