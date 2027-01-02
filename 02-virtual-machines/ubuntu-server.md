# Ubuntu Server (VM 102)

## Overview

Ubuntu Server 26.04.1 running WireGuard. This is the only VM that stays on at all times, it's my remote access endpoint into the lab when outside my home network.

| Item | Value |
|---|---|
| VMID | 102 |
| OS | Ubuntu Server 26.04.1 |
| LAN IP | 192.168.1.113 |
| WireGuard IP | 10.10.10.1 |
| RAM | 1 GB |
| Disk | 10 GB |

## What's Running

- Standard Ubuntu Server base install. No additional packages, no monitoring agents, no cron jobs.
  
- WireGuard (`wg-quick`) — A lightweight VPN protocol built on modern cryptography. It's significantly simpler and faster than alternatives like OpenVPN or IPsec. For a single remote-access tunnel into a home lab, it's the go-to choice.

## Why So Minimal

1 GB RAM and 10 GB disk is all a WireGuard endpoint needs!

## Availability

The OptiPlex is set in BIOS to power back on after an outage, and VM 102 is configured to auto-start on boot. If power drops, the tunnel comes back without me touching anything.   
