---
layout: post
title: "Should I open it to the internet? A risk register said no"
date: 2026-12-11 10:05:00 +0100
categories: homelab
series: home-network
part: 5
tags: [home-network, series, security]
---

*Part 5 of the [home network series]({% post_url 2026-12-11-home-network-series %}).*

With a reverse proxy and real certificates in place, publishing a service is one port forward away. It's very
tempting. Before doing it, I wrote down what would actually be exposed and what could go wrong.

## What "public" would mean

Exactly one thing: HTTPS on IPv4, forwarded to the reverse proxy. Not plain HTTP (the certificate doesn't need it),
not IPv6, never a backend port directly, never the hypervisor or the router. Even that small step turned up a
router-specific trap: one obvious way of writing the forward would also have exposed the router's own admin page.
Easy to miss, and a good reason to test from outside after every change.

## The assessment

I went through every service behind the proxy and asked: what version is it, who can log in, what can a logged-in
attacker do, and what else can they reach from there? Each finding became a row in a **risk register**:

| Column | Meaning |
|---|---|
| ID | stable, never renumbered, so notes and commits can refer to it |
| Now | severity today, with VPN-only access |
| If public | severity once the port is open |
| Gate | must be fixed before anything is exposed |
| Fix | the short version of what to do |

The "now" vs. "if public" split was the most useful part. Plenty of things are a minor issue behind a VPN and a
serious one on the internet: an app a few versions behind, an admin account without two-factor login, a container
that can reach the whole LAN.

## The verdict

**Not ready.** The gate items covered four areas:

- **Updates**: some apps were behind on security releases.
- **Accounts**: admin accounts used day to day, and not enough two-factor login.
- **Blast radius**: on a flat network, anything that breaks the proxy can reach everything else.
- **Backups**: without a tested restore, a bad upgrade or ransomware is permanent.

So the decision was: **nothing public for now; WireGuard only.** The register tells me exactly what has to be done
before I revisit that, and some items are already closed.

## Why write it down at all

Because "I'll be careful" doesn't scale. The register turns a vague worry into a list with an order, makes progress
visible, and stops me from opening a port on a good-mood Sunday before the boring work is done.

## The series

{% include home-network-series.html current=5 %}
