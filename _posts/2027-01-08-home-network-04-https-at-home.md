---
layout: post
title: "Proper HTTPS names for services that never leave home"
date: 2027-01-08 09:00:00 +0100
categories: homelab
series: home-network
part: 4
tags: [home-network, series, proxmox, caddy, dns]
---

*Part 4 of the [home network series]({% post_url 2026-12-11-home-network-series %}).*

Before this, every service was a bare IP plus a port number, half of them with browser certificate warnings.
Now each one has a real name and a valid certificate: `ha.example.com`, `cloud.example.com`, `media.example.com`.
None of them is reachable from the internet.

## The server side

One small mini PC runs **Proxmox**. Each job gets its own guest:

| Guest | Type | Job |
|---|---|---|
| Home Assistant | VM | smart home |
| Media server | VM | Nextcloud (files, photos) and Jellyfin (video), in Docker |
| Reverse proxy | LXC container | Caddy, TLS for everything |
| DNS | LXC container | AdGuard Home (see part 7) |

Small containers for infrastructure, full VMs for the big apps. Destroying and rebuilding the proxy is one
command, so experimenting is cheap.

## One wildcard certificate, without opening a port

Let's Encrypt normally checks that you control a name by connecting to your server over HTTP, which means an open
port. The alternative is the **DNS-01 challenge**: Caddy proves control by creating a temporary TXT record through
my DNS provider's API. No inbound connection at all.

With DNS-01 I get one **wildcard certificate** (`*.example.com`) that covers every service. A nice side effect:
certificate transparency logs show only the wildcard, not the list of my service names.

The API token sits only on the proxy container, readable only by the service that needs it.

## Split DNS

The public DNS name points at my home IP, which is what the VPN needs. Inside the network, the router's DNS answers
differently **for each service name**: they all resolve to the reverse proxy's internal address. So:

- at home, `ha.example.com` goes straight to the proxy;
- over the VPN, same thing, because VPN clients use the home DNS;
- from the internet, there is nothing to connect to.

I override the names one by one instead of with a wildcard, so the VPN endpoint name keeps pointing at the public
IP.

## Teaching the apps about the proxy

Every app behind a reverse proxy needs to be told it's there, or it sees every visitor as the proxy. That breaks
brute-force protection, logs and redirects:

- **Home Assistant**: trust the proxy and read the forwarded client address. In recent versions this lives in the
  UI settings, not the YAML file I kept editing at first.
- **Nextcloud**: trusted proxy, trusted domain, and "you are on HTTPS" overrides.
- **Jellyfin**: the proxy as a known proxy.

While I was in there, I found the media app could **write** to the whole storage disk, including the other app's
database. It now mounts only the media folder, **read-only**. A bug in one app shouldn't hand over the other one's
data.

## The series

{% include home-network-series.html current=4 %}
