---
layout: post
title: "Quick wins: closing doors I didn't know were open"
date: 2026-12-11 10:06:00 +0100
categories: homelab
series: home-network
part: 6
tags: [home-network, series, security]
---

*Part 6 of the [home network series]({% post_url 2026-12-11-home-network-series %}).*

Not every improvement needs new hardware or a weekend. These were each under an hour, and together they shrank
what my network shows to the internet to almost nothing.

## Close what you don't use

- **Remote admin access from the internet: gone.** Once the VPN worked from outside, the router's admin login is
  only reachable from home or over the VPN.
- **A remote-management service I never used: off.** The router shipped with one enabled and listening on the
  internet. The logs showed it had never worked even once. Off, and blocked on IPv4 *and* IPv6.
- **Default VPN pass-through rules: disabled.** They let a certain kind of VPN traffic from the internet into the
  LAN. Nothing in my home used it.
- **UPnP: already off**, and staying that way. No device gets to open ports on its own.

The pattern each time: find it, confirm nothing depends on it, back up, change, verify from outside, record the
rollback.

## DNS rebind protection

A DNS rebinding attack uses a public website to make your browser talk to devices on your own network. The
standard defence is to drop public DNS answers that point at private addresses. Mine was off, probably because
local overrides need an exception. I turned it on with an exception only for my own domain, then checked two things:
every service name still resolves, and a known rebind test name is now blocked.

## Patch the app with the scariest changelog

The media server was several versions behind and had known vulnerabilities that **didn't need a login**. Even
behind a VPN, that's an app any device on my flat LAN could attack. The upgrade crossed a major version with a
one-way database migration, so I prepared properly: a hypervisor snapshot of the VM, a copy of the config, and the
image pinned to an exact version tag instead of `latest`.

`latest` deserves a note. The containers were "on latest", but that tag was only as fresh as the last pull, months
earlier. Pinned tags at least make it obvious how old something is.

## Keep the dynamic DNS fresh

The VPN depends on a hostname that follows my home IP. Nothing was updating it, so it only worked because my IP
hadn't changed. A small timer on the proxy container now updates it every few minutes. The token goes in through
standard input, so it never shows up in a process list or a log.

## The series

{% include home-network-series.html current=6 %}
