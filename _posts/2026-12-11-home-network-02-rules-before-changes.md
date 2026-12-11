---
layout: post
title: "Rules before changes: snapshots, a dead-man switch and a change log"
date: 2026-12-11 10:02:00 +0100
categories: homelab
series: home-network
part: 2
tags: [home-network, series]
---

*Part 2 of the [home network series]({% post_url 2026-12-11-home-network-series %}).*

The fastest way to ruin a weekend is to change a firewall rule over SSH and lock yourself out of the router. So
before the first real change I wrote down some ground rules, and I stuck to them for every step.

## Everything lives in a private docs repo

The whole project is a private git repository of plain Markdown files:

- a **network doc**: topology, findings and the target design;
- an **inventory**: every device and the group it belongs in;
- a **risk register**: every known risk with a stable ID, how bad it is now, and how bad it would be if exposed;
- a **to-do list**;
- **diagrams** in PlantUML, rendered locally (never sent to an online renderer, since they contain real addresses);
- and a **session handoff** note: where I stopped and what comes next.

Secrets never go in. Keys, passwords and full config backups stay in git-ignored folders with tight permissions.

## Read-only by default

Looking is always fine; changing is a deliberate act. Each change is written out first: what changes, the exact
commands, what could go wrong, and how to undo it. Only then does it run.

## Snapshot, back up, change, snapshot again

Before any change on the router:

1. A **read-only snapshot** script dumps the relevant configuration as text files, with secrets redacted.
2. A **full backup** is taken on the router and copied off it.
3. The change is made.
4. Another snapshot, then a **diff** against the one before. The diff is the proof that only what I intended changed.

## A dead-man switch for risky changes

For anything touching the firewall, network or remote access, I arm a timer *before* the change: in five minutes,
restore the old config and restart the service. If the change works and I can still log in, I disarm it. If I've
locked myself out, I wait five minutes and I'm back.

This saved me once. A firewall change triggered a router firmware bug that silently broke the VPN tunnel. I
couldn't get back in, the timer fired, everything was restored, and I had a clear bug to chase instead of a dead
network.

## A change log with the way back

Every applied change gets a row in a table: date, what changed, and **the exact rollback commands**. Weeks later
that table is still the fastest way to answer "why is it like this?".

## Working with an AI assistant

I did most of this together with an AI coding assistant running in my terminal, and the rules above are what made
that work. It reads freely, proposes every change with commands and a rollback, and waits for my OK before it touches
the router. It keeps the docs, the risk register and a daily logbook up to date as we go. One lesson we wrote down
early: *"it works" means tested the way I actually use it*, through normal DNS and a real browser, not a shortcut
that skips half the path.

## The series

{% include home-network-series.html current=2 %}
