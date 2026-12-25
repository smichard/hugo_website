---
title: "Scale to Zero in the Homelab with Sablier"
date: 2027-01-30
draft: true
author: "Stephan Michard"
authorLink: "https://stephan.michard.io"
categories: ["Homelab"]
tags: ["homelab","container","self-hosting","traefik","sablier"]
thumbnail: "/images/posts/post_56/overview.png"
toc:
  enable: false
status: RTP
---

{{< figure src="/images/posts/post_56/overview.png" title="Scale to zero without Kubernetes: the Traefik middleware asks Sablier to start a stopped container on the first request, and Sablier stops it again after a timeframe without traffic - AI generated" >}}

## Introduction

My homelab has a habit of growing. Every few weeks a new service lands on one of the thin clients, usually because I want to try something out, and then it simply stays. Some of these services I use every day, like Pi-hole, Vaultwarden or Open WebUI. Others I open once a week, or once a month, and the rest of the time they sit there and hold on to memory.

CPU was never the problem. The thin clients idle most of the day. Memory was a different story. With 16 to 32 GB per node and a growing number of containers, I started to hit the limit from time to time, and a few of the heavier services, Docling being the most obvious one, were responsible for a large share of it while doing nothing.

In this post I want to describe how I solved this with [*Sablier*](https://github.com/sablierapp/sablier), a small open-source tool that starts containers on demand and stops them again after a period of inactivity. I will explain why I went looking for it, how it fits into my existing Traefik setup, and what my experience has been after running it for a while.

## Motivation: KEDA, but for Docker

At work I deal with OpenShift every day, and there the answer to this problem is well known. *KEDA* (Kubernetes Event-driven Autoscaling) can scale a deployment down to zero replicas when there is no load and bring it back when events arrive. On OpenShift it ships as the Custom Metrics Autoscaler. I wanted the same behaviour for my homelab, which runs on Docker and Docker Compose and has no intention of becoming a Kubernetes cluster.

A quick search for scale to zero with Docker brought up Sablier fairly quickly. I read through the documentation and watched a talk by Alexis Couvreur, the author of the project, which explains the idea and the architecture in about the time it takes to drink a coffee. The talk is in French, so depending on your language skills you may want subtitles.

The concept is simple. Sablier runs as a small service next to your containers. A plugin in the reverse proxy intercepts requests to services that are managed by Sablier. If the target container is stopped, the plugin asks Sablier to start it and either shows a waiting page or holds the request until the container is ready. Every request resets a session timer. Once the timer expires without any traffic, Sablier stops the container again.

That last part is the difference to KEDA. KEDA scales on metrics such as queue length or Prometheus queries and can scale from zero to many replicas. Sablier only knows one signal, an incoming HTTP request, and only moves between zero and running. For my homelab where every service runs as a single container, that is exactly the level of complexity I wanted.

## How Sablier fits into a Traefik setup

I described my [homelab]({{< relref "post_18.md" >}}) in an earlier post. Traefik is the single entry point for all HTTP and HTTPS traffic, services are discovered via Docker labels, and everything that should be reachable joins the `external` Docker network. Sablier supports Traefik, Caddy, Nginx and several other reverse proxies, and on the container side it works with Docker, Docker Swarm, Podman, Kubernetes and a few more. For my use case the combination of Traefik and the Docker provider was the obvious choice.

There is one prerequisite. Traefik normally ignores stopped containers, which means the route to a sleeping service would disappear and the Sablier middleware would never be triggered. Traefik v3.6 added support for routing to non-running containers, and the Sablier plugin relies on it. If you are on an older Traefik version, upgrading comes first.

### Running Sablier

Sablier itself is a single container. It needs access to the Docker socket so it can start and stop other containers, and it has to be reachable by Traefik:

```yaml
services:
  sablier:
    image: sablierapp/sablier:1.22.2
    container_name: sablier
    restart: unless-stopped
    command:
      - start
      - --provider.name=docker
      - --sessions.default-duration=1h
    networks:
      - external
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock

networks:
  external:
    external: true
```

The `--sessions.default-duration` flag sets the global inactivity timeout. The default is five minutes, which turned out to be far too short for how I use these services. More on that below.

### Loading the Traefik plugin

The Sablier integration for Traefik is a plugin, so it has to be declared in the static configuration. In my case that is the `traefik.yml` mounted into the Traefik container:

```yaml
experimental:
  plugins:
    sablier:
      moduleName: "github.com/sablierapp/sablier-traefik-plugin"
      version: "v1.4.0"
```

After a restart, Traefik downloads the plugin and the middleware becomes available to all routers.

### Enabling a service

The changes to an existing service are limited to a handful of labels. Here is the Docling service from my [local AI stack]({{< relref "post_19.md" >}}) post, now managed by Sablier:

```yaml
services:
  docling:
    image: quay.io/docling-project/docling-serve:latest
    container_name: docling
    restart: unless-stopped
    networks:
      - internal
      - external
    labels:
      # Sablier: manage this container and group it
      - "sablier.enable=true"
      - "sablier.group=docling"

      # Traefik: keep the route even when the container is stopped
      - "traefik.enable=true"
      - "traefik.docker.allownonrunning=true"
      - "traefik.docker.network=external"

      # Sablier middleware
      - "traefik.http.middlewares.docling-sablier.plugin.sablier.sablierUrl=http://sablier:10000"
      - "traefik.http.middlewares.docling-sablier.plugin.sablier.group=docling"
      - "traefik.http.middlewares.docling-sablier.plugin.sablier.sessionDuration=1h"
      - "traefik.http.middlewares.docling-sablier.plugin.sablier.dynamic.displayName=Docling"

      # Router
      - "traefik.http.routers.docling.rule=Host(`docling.home.example.com`)"
      - "traefik.http.routers.docling.entrypoints=https"
      - "traefik.http.routers.docling.tls.certresolver=cloudflare"
      - "traefik.http.routers.docling.middlewares=docling-sablier"
      - "traefik.http.services.docling.loadbalancer.server.port=5001"
```

The `sablier.group` label ties the container to a group name. A group can contain more than one container, which is handy for services that come with their own database. The middleware references the same group, and the router uses the middleware. Everything else stays as it was.

The `dynamic` options configure the waiting page that is shown while the container starts. The alternative is a `blocking` strategy, where Traefik holds the request until the service is ready and then forwards it. The waiting page is the better fit for anything I open in a browser. For services that are called by other tools, blocking is the safer choice, since an API client does not know what to do with an HTML page that refreshes itself.

## Experience after a few weeks

I enabled Sablier for a handful of services that I use occasionally and left everything that runs scheduled jobs or receives webhooks alone. n8n, Uptime Kuma and ntfy need to be running all the time, otherwise they cannot do their job. PiHole and Vaultwarden are too important to accept even a short delay.

The startup time turned out to be a non-issue. Most containers are ready within a few seconds, and the waiting page is visible for roughly as long as it takes to notice it is there. Docling is the slowest of the group because it loads its models on startup, but even there the wait is short compared to the time I then spend on the document itself.

The one setting I changed after the first days was the session duration. With the default of five minutes, a service would shut down while I was still reading the result or had switched to another tab, and the next click brought the waiting page again. I extended the timeout to one hour. Now a container is only stopped after an hour without any request, which matches how I actually use these tools: in blocks of focused work, followed by days of not touching them at all.

Sablier only sees traffic that goes through Traefik. If one container calls another directly over an internal Docker network, the request never reaches the middleware, and a stopped target simply fails. In practice this means a service managed by Sablier has to be addressed via its Traefik hostname, or it should not be managed by Sablier at all.

Memory usage is where the effect shows. Beszel now shows noticeably lower baseline memory on the nodes, with occasional spikes when one of the sleeping services is in use. I have not run into the memory limit since.

## Conclusion

Sablier brings the scale to zero idea that KEDA offers on Kubernetes to a plain Docker homelab, with far less machinery. It is one additional container, one plugin entry in Traefik, and a few labels per service. For services that are used occasionally and accessed through a browser, it works well, and with a one hour session duration the cold starts are rare enough not to matter.

It is not a fit for everything. Services that need to react to schedules or webhooks have to stay up, and container to container traffic that bypasses Traefik is invisible to Sablier. The project is also maintained by a single developer in their free time, which is fine for a homelab and something I would think about twice anywhere else. Within those boundaries, it solved my memory problem without adding a new piece of infrastructure I have to babysit.

## References

- Sablier - project website and documentation - [link](https://sablierapp.dev/)
- Sablier - GitHub - [link](https://github.com/sablierapp/sablier)
- Sablier Traefik plugin - GitHub - [link](https://github.com/sablierapp/sablier-traefik-plugin)
- Alexis Couvreur: Sablier, Scale to zero (YouTube) - [link](https://www.youtube.com/watch?v=0cPt_w7NIs0)
- KEDA - Kubernetes Event-driven Autoscaling - [link](https://keda.sh/)
- Red Hat OpenShift documentation: Automatically scaling pods with the Custom Metrics Autoscaler Operator - [link](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/html/nodes/automatically-scaling-pods-with-the-custom-metrics-autoscaler-operator)
- My Homelab: A Traefik-centered Self-hosting Setup - [link]({{< relref "post_18.md" >}})
- Traefik - reverse proxy - [link](https://github.com/traefik/traefik)
- Traefik documentation: Docker routing labels, including allownonrunning - [link](https://doc.traefik.io/traefik/v3.6/reference/routing-configuration/other-providers/docker/)
- My Local AI Stack: Open WebUI, LiteLLM, SearXNG, and Docling - [link]({{< relref "post_19.md" >}})
- Docling Serve - GitHub - [link](https://github.com/docling-project/docling-serve)
- Beszel - resource monitoring for multiple clients - [link](https://github.com/henrygd/beszel)
