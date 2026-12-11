---
title: "Unauthenticated mass assignment on reports API"
source: "HackerOne #3861549 (Shutterstock/Giphy)"
date: 2026-04
vuln_class: api-testing
severity: medium
entry point: OPTIONS + POST /api/v3/reports/
precondition: none (unauth)
trust boundary: privileged field integrity
bypass: OPTIONS leaks schema; anon POST injects moderator_action/reporter_ip etc.
proof method: unauth request sets privileged moderator fields and spoofs reporter_ip
fp trap: fields echoed in response can be mistaken for stored
chain opportunity: IP spoofing + moderator-field injection -> abuse pipeline
tags: [mass-assignment, api, ip-spoof]
---
OPTIONS discloses the backend schema; an anonymous POST over-posts privileged fields (moderator_action, reporter_notified, reporter_ip) enabling IP spoofing and moderator-field injection. Resolved, $350.
