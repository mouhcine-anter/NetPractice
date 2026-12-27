# NetPractice

> A hands-on introduction to **TCP/IP networking** — solving 10 levels of network configuration: assigning IP addresses, subnet masks, and routes so that every machine can communicate. A 1337 (42 Network) project.

![Networking](https://img.shields.io/badge/Networking-TCP%2FIP-005C99?style=flat-square)
![Subnetting](https://img.shields.io/badge/subnetting-%26%20routing-0A7E8C?style=flat-square)
![1337](https://img.shields.io/badge/1337-42%20Network-000000?style=flat-square)

## Overview

NetPractice is a series of **10 increasingly difficult network puzzles**. Each level presents a small network (hosts, switches, routers, interfaces) that is broken or incomplete, and the task is to make it work by correctly setting **IP addresses, subnet masks (CIDR), and routing tables** — without creating conflicts or unreachable hosts.

It's a practical way to internalize how the internet actually routes packets: subnets, network vs host bits, default gateways, and static routes.

This repository stores my **validated solutions** for each level (`level1.json` → `level10.json`), the configuration exported from the NetPractice interface.

## Concepts practiced

- **IP addressing** and **subnet masks** (CIDR notation, network/broadcast addresses).
- **Subnetting** — splitting address space and avoiding overlaps.
- **Routing** — default gateways and static routes so traffic reaches the right subnet.
- Diagnosing **why two machines can't talk** (wrong mask, same subnet collision, missing route).

## Contents

| File | What it is |
|------|------------|
| `level1.json` … `level10.json` | The saved, validated configuration for each of the 10 levels |

## What I learned

- Reading an IP + mask and reasoning about **which hosts are on the same subnet**.
- Designing **routing tables** so packets leave a subnet toward the right next hop.
- Spotting common misconfigurations (overlapping subnets, wrong gateway, too-small mask).
- A solid mental model of **how data travels across networks** — foundational for everything server- and security-related.

## Tech

`TCP/IP` · `IPv4` · `CIDR / subnetting` · `routing`

---

**Author:** Mouhcine Anter
[LinkedIn](https://www.linkedin.com/in/mouhcine-anter-bb9b712b6/) · [GitHub](https://github.com/mouhcine-anter)

<sub>Built as part of the 1337 (42 Network) curriculum.</sub>
