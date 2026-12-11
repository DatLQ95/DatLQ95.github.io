---
layout: post
title: "Remote access: WireGuard and nothing else"
date: 2027-01-01 09:00:00 +0100
categories: homelab
series: home-network
part: 3
tags: [home-network, series, wireguard, vpn]
---

*Part 3 of the [home network series]({% post_url 2026-12-11-home-network-series %}).*

I want Home Assistant, my photos and my media server from anywhere. The tempting way is to forward a port per
service and be done. I went the other way: **the only thing my home answers on the internet is a WireGuard VPN.**

## Why a VPN instead of open ports

- **One door instead of many.** Each published web app is its own attack surface, with its own login page, its own
  CVEs and its own update cycle. WireGuard is one small, well-reviewed component.
- **WireGuard stays quiet.** It doesn't respond to packets without a valid key, so a port scan learns nothing.
- **Nothing to rush.** With services behind the VPN, an app that's a few versions behind is a to-do item, not an
  emergency.

## The setup, at a high level

- The VPN runs **on the router itself**, so it works even when the home server is down.
- Every device gets its **own key pair** and its own address inside the tunnel: one for the phone, one for the
  laptop. Losing a phone means removing one peer, not re-keying everything.
- Clients use a **split tunnel**: only traffic for the home network goes through the VPN; everything else goes
  straight out. Phone battery and latency both stay happy.
- The VPN gets its own firewall zone: VPN clients may reach the home network and the internet, but the zone is
  treated separately from the LAN.
- A small **dynamic DNS** updater keeps a hostname pointed at my home IP, so clients always find the endpoint after
  the provider changes my address.

## Testing it properly

"The handshake works" isn't the same as "it works". I tested each client from **outside**, over a phone hotspot
and mobile data: ping the router, open Home Assistant, SSH into a server. Only after that did I remove the old
remote admin access from the internet. The order matters: never close the old door before the new one is proven.

## Things that bit me

- **Keys in logs.** A typo in a key made the router log the full key in an error message. I rotated the server key
  and now validate keys before they go anywhere near the config.
- **A firewall restart broke the tunnel.** Handshakes kept working, but no traffic flowed. It turned out to be a
  firmware bug where hardware offloading grabbed the VPN traffic after a restart. The dead-man switch from
  [part 2]({% post_url 2026-12-25-home-network-02-rules-before-changes %}) caught it; a small fix that survives restarts and firmware upgrades keeps it away.
- **Home vs. away.** From inside the house, the public hostname points at my own public IP, which only works if
  the provider's box supports NAT loopback. The simple fix: the VPN is off on home Wi-Fi.

## The series

{% include home-network-series.html current=3 %}
