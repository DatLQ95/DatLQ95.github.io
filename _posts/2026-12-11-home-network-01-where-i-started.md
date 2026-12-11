---
layout: post
title: "Where I started: a flat network and a long device list"
date: 2026-12-11 10:01:00 +0100
categories: homelab
series: home-network
part: 1
tags: [home-network, series]
---

*Part 1 of the [home network series]({% post_url 2026-12-11-home-network-series %}).*

Before changing a single setting, I wanted an honest answer to two questions: **what is on my network**, and **what
can reach it from outside**. That turned out to be most of the first day.

## The layout

My internet comes in through the provider's modem/router. Behind it sits my own router, which does the real work
(firewall, DHCP, DNS, Wi-Fi), plus a second unit as a mesh extender, connected over Wi-Fi rather than a cable.
The provider's box forwards everything to my router, so in practice my router *is* the edge.

```
Internet
   │
Provider modem/router  (forwards everything to my router)
   │
My router  ── firewall, DHCP, DNS, Wi-Fi ── mesh extender (wireless backhaul)
   │
One flat LAN: laptops, phones, home server, cameras, IoT, smart speaker
```

Two things stood out right away:

- **Everything shares one network.** A Wi-Fi camera from a brand I've never heard of sits next to my laptop, my
  home server and the router's admin page.
- **IPv6 is a separate story.** The provider routes IPv6 straight to my router, so for IPv6 the provider's box is
  not a second layer of protection at all. Every firewall decision has to be checked for both IPv4 and IPv6.

## Taking inventory

I pulled the router's DHCP leases and ARP table and put every device in a table: name, what it is, and which group
it *should* belong to later.

| Group | Examples | Count |
|---|---|---|
| Trusted | laptops, phones, tablet | ~6 |
| Servers | the home server and its virtual machines | a few |
| Cameras | Wi-Fi cameras and their hub | ~6 |
| IoT | smart plugs, thermostat, solar batteries, energy meter, smart speaker | ~8 |
| Unknown | devices I couldn't name yet | ~12 |

About **35 devices**, and a third of them I couldn't identify on sight. One device even showed up on both the
provider's network and mine. That list became its own to-do item: you can't segment what you can't name.

## What was reachable from outside

I read the router's firewall configuration, port by port, and wrote down for each open door *what* it was, *why*
it was open and *whether I needed it*. A few were expected. Some were defaults I had never asked for, such as a
remote-management service and some VPN pass-through rules nothing in my home used. They're the subject of
part 6.

## The takeaway

Inventory is boring, and it's the most useful thing I did. Every later decision (what to expose, what to block,
which VLAN a device goes in) came straight from these two lists.

## The series

{% include home-network-series.html current=1 %}
