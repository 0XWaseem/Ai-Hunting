---
title: "Unauthenticated cluster-bus PING extension OOB read crashes node"
source: "HackerOne #3849950 (Redis CE 8.8.0)"
date: 2026-07
vuln_class: memory-safety
severity: high
entry point: cluster bus PING/PONG/MEET packet
precondition: cluster-bus reachability (unauth)
trust boundary: memory safety of the cluster bus parser
bypass: 32-bit extension length truncated to 16-bit; parse cursor advances past the buffer
proof method: crafted PING crashes the node (OOB read); CVEs referenced
fp trap: out of web bug-bounty scope — kept as REFERENCE only
chain opportunity: node crash -> cluster availability (not a web-app chain)
tags: [memory-safety, dos, oob-read, c]
---
A 32-bit cluster-bus PING extension length is truncated to 16-bit; the parser advances past the receive buffer causing an OOB read and node crash. Reference only; outside the web-app agent's scope.
