---
title: "Herdr Revisited: Remote Machines and a Skill for Claude"
date: 2027-01-09
draft: true
author: "Stephan Michard"
authorLink: "https://stephan.michard.io"
categories: ["Tools"]
tags: ["cli", "terminal", "ai", "agents", "productivity", "workflow"]
thumbnail: "/images/posts/post_52/overview.png"
toc:
  enable: false
status: RTP
---

{{< figure src="/images/posts/post_52/overview.png" title="Herdr with local and remote machines in one sidebar" >}}

## Introduction

Last July I [introduced *Herdr*]({{< relref "post_39.md" >}}), a terminal multiplexer built around AI coding agents. Back then I had used it for a few days. Several months later it opens every time I open a new terminal window, and I rarely start a coding agent anywhere else.

In this post, I want to describe how my setup has changed since then and two features I picked up along the way. The first connects remote machines, so their workspaces and agents show up in the same Herdr window as my local ones. The second is a skill that lets Claude Code drive Herdr itself, creating tabs and panes and starting other coding agents.

## How I Use Herdr Today

The folder panes from the first post are still there. I keep one workspace per project I am actively working on, and each workspace consists of one to several tabs, each tab is split into panes for whatever that project needs: a shell, a coding agent, sometimes a log or a test run. Switching projects means switching workspaces, and everything is still where I left it.

Herdr has also become the place where I interact with coding agents. Most of the time that is *Claude Code* from Anthropic and *Codex* from OpenAI. I also run *OpenCode* with *OpenRouter* as the backend, which lets me try other models without installing yet another CLI, and I tested Google's models through the *Antigravity CLI* recently. Herdr recognizes all four, so each one reports in the sidebar whether it is working, waiting for me, or done.

## Remote Machines in the Same Window

Some of my agents do not run on my laptop. Longer tasks are better off on a machine that stays on when I close the lid. Before Herdr 0.9, which came out in September, that meant a second Herdr client in a separate terminal tab for every remote host. Since 0.9, one window shows *Local* plus any machine I have saved.

Each machine still runs its own Herdr server, with its own sessions and processes. My local Herdr only draws the interface. If the connection to one machine drops, the others are not affected, and the agents on the remote host keep running. The transport is plain OpenSSH, so the only real requirement is that `ssh` to the host already works.

Setting up a machine takes a few commands. I use `homelab` as the SSH host name here, replace it with an entry from your own `~/.ssh/config`.

1. Check that a normal SSH login works. Herdr does not handle passwords or keys itself. If your key has a passphrase, load it with `ssh-add` first.

   ```bash
   ssh homelab
   ```

2. Add the machine. Herdr looks for running sessions on the host and offers to install or update the Herdr server there if needed. It asks before doing so, and the default answer is no.

   ```bash
   herdr machine add homelab --label "Homelab"
   ```

3. Check the result. `machine status` runs a fresh check, `machine reconnect` repeats the SSH authentication if the connection has dropped.

   ```bash
   herdr machine list
   herdr machine status homelab
   herdr machine reconnect homelab
   ```

After that, the remote workspaces appear in the sidebar below the local ones, and `ctrl+b w` lets me jump between workspaces across machines. As long as I am on the same network, the connection stays open and switching to the remote host takes a keystroke. When I lose the connection, its panes stay visible but dimmed and read-only until Herdr reconnects.

The part I use most is the agent list. When I start a coding agent on a remote host, it shows up in the same list on the left as my local agents. I do not have to remember which machine an agent runs on. When one of them is blocked on a question, I see it in the list and switch to it, regardless of where it runs.

## Letting Claude Build the Layout

The second feature is a skill for coding agents. Herdr has a CLI that talks to the running instance over a local socket, and the skill teaches an agent how to use it. With the skill installed, Claude Code can create tabs, split panes, run commands in them, read their output, start other agents and wait for them to finish.

The skill installs with one command. The `-g` flag installs it globally for all supported agents. Without it, the skill is only installed for the current project.

```bash
npx skills add herdrdev/herdr --skill herdr -g
```

The skill only works when the agent runs inside a Herdr pane. Herdr sets `HERDR_ENV=1` in its panes, and the skill tells the agent to stop if that variable is missing. An agent outside Herdr should not be able to take over a session it does not belong to.

Once installed, I describe the layout I want in plain language. This is a prompt I use when I start a larger piece of work:

> Use the herdr skill to create a second tab named "coding agents", create four panes in a 2x2 grid, and start a coding agent in each pane: 2x Claude Code, 1x Codex, 1x OpenCode.

Claude creates the tab, splits the panes and starts the agents. Within a few seconds four agents are waiting for work, and all of them appear in the sidebar. Doing the same thing manually is possible and doesn’t take much effort, but it’s tedious. Typing or dictating a prompt is faster and watching the terminal windows spring into action is surprisingly fun. If you think I’m a nerd, trust your instincts.

{{< figure src="/images/posts/post_52/coding-agents-tab.png" title="A tab with four coding agents created by Claude through the Herdr skill" >}}

The skill can also hand over tasks. Claude can send a prompt to one of the other agents, wait until that agent is done, and read its output. Herdr's documentation adds a sensible warning here: an idle agent is not the same as an approved action, so the agent driving the others should not answer approval prompts on their behalf.

This is where Herdr connects to the workflow from my [series on spec-driven development]({{< relref "post_50.md" >}}). *OpenSpec* describes what to build, *Beads* splits the work into tasks, and *Worktrunk* gives each agent its own Git worktree so they do not overwrite each other's files. Herdr is the layer where those agents run side by side and where I see which one needs me. With the skill, Claude can also set up that layer, so I go from an agreed spec to four agents working in parallel on the same code base without arranging any panes myself.

## Conclusion

After several months, Herdr has replaced my plain terminal window. The two features in this post extend it in different directions. Remote machines bring hosts that keep running when my laptop is closed into the same window and the same agent list. The skill lets Claude Code set up the layout and the agents for me, which removes the last bit of manual setup from my parallel agent workflow.

Herdr is still before version 1.0, and some parts are marked as experimental. For the two features described here, I have not run into problems that made me go back.

## References

- Herdr: Panes for My Folders, One Place for My Agents - [link]({{< relref "post_39.md" >}})
- From Vibe Coding to Spec-Driven Development - [link]({{< relref "post_50.md" >}})
- Herdr - [herdr.dev](https://herdr.dev/)
- Herdr on GitHub - [github.com/herdrdev/herdr](https://github.com/herdrdev/herdr)
- Herdr documentation: Connecting machines - [link](https://herdr.dev/tui/docs/connecting-machines/)
- Herdr documentation: Agent skill - [link](https://herdr.dev/tui/docs/agent-skill/)
- Herdr documentation: Agent automation - [link](https://herdr.dev/tui/docs/agent-automation/)
- Herdr blog: Connecting the machines - [link](https://herdr.dev/blog/connecting-the-machines/)
- OpenCode - [opencode.ai](https://opencode.ai/)
- OpenRouter - [openrouter.ai](https://openrouter.ai/)
