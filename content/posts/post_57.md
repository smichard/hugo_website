---
title: "GitOps for the Homelab with Doco-CD and Renovate"
date: 2027-02-02
draft: true
author: "Stephan Michard"
authorLink: "https://stephan.michard.io"
categories: ["Homelab"]
tags: ["homelab","container","self-hosting","gitops"]
thumbnail: "/images/posts/post_57/overview.png"
toc:
  enable: false
---

{{< figure src="/images/posts/post_57/overview.png" title="GitOps without Kubernetes: Renovate opens a merge request for each new image, and once it is merged, Doco-CD deploys it to the hosts - AI generated" >}}

## Introduction

For a long time I have been looking for a GitOps approach for my homelab. The compose files for all my services have lived in Git for years, but the repository was closer to a backup than to a source of truth. What actually ran on the hosts depended on what I had last typed into a terminal.

In this post I want to describe how I closed that gap with [*Doco-CD*](https://github.com/kimdre/doco-cd), a small GitOps tool for Docker Compose, and [*Renovate*](https://github.com/renovatebot/renovate), which watches for new container images. I will not walk through every configuration file. The focus is on why I picked this combination, what updating a container looks like now, and a few things worth knowing before switching.

## Motivation: Argo CD, but without Kubernetes

At work I use Kubernetes, particularly OpenShift almost every day, and I like both a lot. GitOps there is a solved problem. [*Argo CD*](https://github.com/argoproj/argo-cd) watches a Git repository, compares it with what runs in the cluster, and reconciles the difference. Every change is a commit, and the history of the platform is the history of the repository.

For the homelab I never wanted to go down that road. It runs on a few refurbished thin clients with Docker and Docker Compose, as described in my [homelab post]({{< relref "post_18.md" >}}). A Kubernetes cluster would give me Argo CD, but it would also give me a control plane, an ingress setup to replace Traefik, storage to think about, and cluster upgrades on top of the service updates. For about 35 Compose stacks on two hosts, that is overkill. In my homelab I want to keep things simple.

That left me with the manual way. Moving a container to a new version looked like this:

1. Change the image tag in the compose file, either directly on the host or on my laptop.
2. Sync the repository: commit and push, then pull on the host, or the other way round if I had edited on the host.
3. Run `docker compose up -d` in the stack's folder to restart the container.

This works, but every step can be skipped or forgotten, and over time the hosts and the repository drifted apart. Unused stacks were still lying around, a few containers ran from folders outside the repository, and several `.env` files were not tracked anywhere. 

## Discovering Doco-CD

I came across Doco-CD through [Techno Tim](https://www.youtube.com/watch?v=OlCokh76j4U), whose YouTube channel has been a reliable homelab source for me. My Traefik setup with wildcard certificates is based on [one of his videos](https://youtu.be/liV3c9m_OX8?si=4CK_VPAvU9W4bv9c). In December 2026 he published a video and a written guide on Doco-CD (Docker Compose Continuous Deployment). The project describes itself as a simple Argo CD alternative for Docker, which was close enough to what I had been looking for.

Doco-CD is written in Go and runs as a single container on each host. It either polls a Git repository on an interval or reacts to a webhook. When it sees a new commit, it checks out the repository and deploys every stack listed in a `.doco-cd.yaml` file at the root, using Docker Compose under the hood. There is no web UI and no database. In Argo CD terms, it is the reconciliation loop and little else. On top of that it can decrypt secrets, send notifications and expose Prometheus metrics.

A simplified version of the Doco-CD stack on one of my hosts:

```yaml
services:
  doco-cd:
    image: ghcr.io/kimdre/doco-cd:0.144.0
    restart: unless-stopped
    environment:
      TZ: Europe/Berlin
      GIT_ACCESS_TOKEN: ${GIT_ACCESS_TOKEN}   # read-only token
      GIT_AUTH_DOMAINS: "- domains: [gitlab.com]"
      POLL_CONFIG: |
        - url: https://gitlab.com/<user>/<homelab-repo>.git
          reference: main
          interval: 180
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - data:/data

volumes:
  data:
```

I use polling instead of webhooks, so nothing on the hosts has to be reachable from GitLab. The `.doco-cd.yaml` in the repository lists the stacks, one YAML document per stack:

```yaml
name: mafl
working_dir: mafl
---
name: pihole
working_dir: pihole
---
name: traefik
working_dir: traefik
```

Each `name` matches the Compose project name the stack already had. That way Doco-CD takes over the running containers instead of starting a second copy next to them. Doco-CD can also discover stacks on its own from the folder layout, but I list them explicitly. A stack that is not in the file is never started.

## The new update workflow

Renovate closes the loop. It runs as a scheduled container on one of the hosts, scans the compose files in my repositories and compares each image tag with its registry. When a new version is available, it opens a merge request that changes the tag, with the release notes attached. The per-repository configuration is short:

```json
{
  "extends": ["config:recommended", "docker:pinDigests"],
  "enabledManagers": ["docker-compose"],
  "ignorePaths": ["archive/**"],
  "assignees": ["<my-user>"]
}
```

`docker:pinDigests` pins every image to a version plus its digest, so even a re-pushed tag shows up as a merge request. Because the merge requests are assigned to me, GitLab sends an email for each new one. The same Renovate instance also covers the repositories on my local Gitea.

Updating a container now looks like this:

1. Renovate detects a new image version and opens a merge request.
2. I read the release notes and merge it.
3. Doco-CD notices the new commit on `main` within its polling interval, pulls the image and recreates the container on the host.

Of the three manual steps from before, the only part left for me is the decision to merge. I can confirm merge requests when I am on the go, and I do not need access to a terminal to update a service. Everything that runs on the hosts is a commit, and rolling back an update is a revert, at least for services that do not migrate their database on startup. 

## Things worth knowing before switching

The preparation around Doco-CD took more work than Doco-CD itself.

The `.env` files with API tokens used to sit untracked next to the compose files. They are now encrypted with [*SOPS*](https://github.com/getsops/sops) and [*age*](https://github.com/FiloSottile/age) and committed to the repository, and Doco-CD decrypts them on the host with that host's age key. A copy of every key lives in Vaultwarden, because losing all of them would make the encrypted files useless.

Removing a stack from Git does not stop its containers unless Doco-CD's destroy settings are configured. If you enable them, set `remove_volumes` explicitly, because it defaults to `true`.

Like any tool that deploys containers, Doco-CD needs write access to the Docker socket, which amounts to root on the host. The documentation recommends putting a socket proxy in front of it. The project also has a single maintainer, is still before version 1.0 and publishes several releases a week. I pin the Doco-CD image to a release, and Renovate proposes its updates like for any other image.

I started with Mafl, the dashboard, because it has no state and its configuration is a single YAML file in Git. After that I moved the other stacks over one at a time, with Home Assistant last.

## Conclusion

Kubernetes stays at work. The homelab keeps Docker Compose and gets the part of GitOps I had been missing: the repository describes what runs, and a reconciliation loop makes the hosts match it. Doco-CD is small enough that I can follow what it does, and Renovate turns image updates from something I had to remember into a merge request I can read and merge.

The cleanup it forced on me, with pinned tags, encrypted secrets and proper backups, was work the homelab needed anyway. Doco-CD just gave me a reason to finally do it.

## References

- My Homelab: A Traefik-centered Self-hosting Setup - [link]({{< relref "post_18.md" >}})
- Doco-CD - GitOps for Docker Compose and Swarm - [link](https://github.com/kimdre/doco-cd)
- Doco-CD documentation - [link](https://doco.cd/latest/)
- Techno Tim: GitOps for Docker Compose with Doco-CD (video) - [link](https://www.youtube.com/watch?v=OlCokh76j4U)
- Techno Tim: GitOps for Docker Compose with Doco-CD (written guide) - [link](https://technotim.com/posts/doco-cd-gitops/)
- Techno Tim: Put Wildcard Certificates and SSL on EVERYTHING, Traefik + Portainer Tutorial (video) - [link](https://www.youtube.com/watch?v=liV3c9m_OX8)
- Renovate - automated dependency updates - [link](https://github.com/renovatebot/renovate)
- Argo CD - GitOps for Kubernetes - [link](https://argo-cd.readthedocs.io/)
- Argo CD - GitHub - [link](https://github.com/argoproj/argo-cd)
- SOPS - encrypted secrets in Git - [link](https://github.com/getsops/sops)
- age - file encryption - [link](https://github.com/FiloSottile/age)
- restic - backup program - [link](https://restic.net/)
