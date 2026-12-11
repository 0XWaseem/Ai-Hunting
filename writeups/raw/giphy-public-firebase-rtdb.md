---
title: "Publicly accessible Firebase Realtime Database"
source: "HackerOne #3865456 (Shutterstock/Giphy)"
date: 2026-04
vuln_class: cloud-exposure
severity: medium
entry point: GET https://giphy-games.firebaseio.com/<node>.json
precondition: none (unauth)
trust boundary: internal data confidentiality
bypass: default-open RTDB rules allow anonymous read
proof method: unauth /games.json /templates.json return internal templates (isInternalTemplate)
fp trap: firebase apiKey is public — only a bug if rules allow anon read
chain opportunity: RTDB may hold more sensitive nodes/writes
tags: [cloud-exposure, firebase, misconfig]
---
The GIPHY Arcade Firebase RTDB permits anonymous reads of internal game/template nodes. Resolved, $300.
