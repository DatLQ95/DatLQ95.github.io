---
layout: post
title: "What's next, and what I learned"
date: 2027-02-05 09:00:00 +0100
categories: homelab
series: home-network
part: 8
tags: [home-network, series]
---

*Part 8 of the [home network series]({% post_url 2026-12-11-home-network-series %}).*

## Where things stand

- The only thing the internet can reach is the VPN.
- Every service has a real name and a valid certificate, at home and over the VPN.
- Unused remote-management and pass-through rules are gone; DNS rebind protection is on.
- I can see what every device looks up.
- Every known risk has an ID, a severity, and a place in the queue.

## Next: backups, then VLANs

**Backups come first.** A hypervisor makes this easy: scheduled snapshots of each VM and container, plus a copy
somewhere that isn't the same disk, plus one test restore. Until a restore has worked, it isn't a backup.

**Then the real goal: segmentation.** The plan, at a high level:

| Network | Who | May start connections to |
|---|---|---|
| Trusted | laptops, phones | everything |
| Servers | home server and its guests | IoT and cameras (for home automation), internet |
| IoT | plugs, thermostat, batteries, speaker | only the home automation server, internet only if needed |
| Cameras | cameras and hub | only the recorder, **no internet** |
| Guest | visitors | internet only |
| Management | the network gear | nothing; reachable from admin devices only |
| VPN | my remote devices | trusted, servers, management |

The rule of thumb: **IoT and cameras may answer, never initiate.** The mesh extender has no cable, so the
segmented Wi-Fi networks need to travel over the wireless link. The mesh standard has a feature for exactly that,
and testing it is the first step. Devices move one group at a time, guests first and management last.

## What I learned

1. **Inventory before anything.** A third of my devices were unknown at the start.
2. **Check IPv6 separately.** A rule that looks closed on IPv4 can be wide open on IPv6.
3. **Never close the old door before the new one is tested from outside.**
4. **Arm a dead-man switch before touching remote access.** It saved me from a firmware bug I didn't know existed.
5. **Rollback commands go in the change log at the time of the change**, not when you need them.
6. **"It works" means tested the way you use it**: normal DNS, a real browser, from the real network.
7. **`latest` is not up to date.** Pin versions and update on purpose.
8. **Log before you block.** Watching DNS for a week will tell you more than any blocklist.
9. **A risk register beats good intentions.** "Not ready to go public" is a fine answer when you can say why.

Thanks for reading the series. If you're doing something similar, I'd like to hear how you handled the IoT
devices that refuse to work without the cloud.

## The series

{% include home-network-series.html current=8 %}
