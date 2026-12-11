---
layout: post
title: "Seeing what my devices do: DNS logging with AdGuard Home"
date: 2026-12-11 10:07:00 +0100
categories: homelab
series: home-network
part: 7
tags: [home-network, series, dns, adguard]
---

*Part 7 of the [home network series]({% post_url 2026-12-11-home-network-series %}).*

Before splitting the network into VLANs I need to know what each device actually talks to. Does a camera need the
internet? Does the thermostat? What does the smart speaker look up all day? DNS is the cheapest place to watch.

## Log first, block later

I installed **AdGuard Home** in a tiny container on the home server: a few hundred MB of RAM and a couple of GB of
disk. Most people install it to block ads. I deliberately started in **log-only mode**, with filtering off and no
blocklists, for two reasons:

- I want to see normal behaviour before deciding what's abnormal.
- If something breaks, I know it isn't a blocklist doing it.

## Fitting it in without breaking anything

The router's own DNS already did useful things: local device names, the split-DNS service names from
[part 4]({% post_url 2026-12-11-home-network-04-https-at-home %}), and rebind protection from [part 6]({% post_url 2026-12-11-home-network-06-quick-wins %}). I didn't want to lose any of that, so AdGuard forwards
**everything to the router**, including reverse lookups. As a result:

- every existing name keeps working exactly as before;
- the query log shows **device names**, not just addresses;
- AdGuard never talks to an outside DNS server directly.

The router then hands out AdGuard as the DNS server, over DHCP for IPv4 and in router advertisements for IPv6.
Devices pick it up as their leases renew. Within the hour the log was filling up.

Two small gotchas:

- AdGuard's default rate limit is per network block. With a whole home behind one block, a busy evening could
  throttle everyone, so I switched it off.
- The service installer uses the current directory as its working directory. Run it from a temp folder in an
  unprivileged container and the service never starts. Run it from the install folder.

## The trade-off I accepted

DNS for the whole house now depends on one small container on one server. If the server reboots, names stop
resolving for a minute (connections that are already open keep working). That's in the risk register, with a
one-line fallback that points devices back at the router. A second resolver is on the list.

## What's next for it

A few days of logs first. Then: decide on blocklists, and use the per-device view to write the VLAN firewall rules
in the next post.

## The series

{% include home-network-series.html current=7 %}
