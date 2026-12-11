---
title: "Race condition on login bypasses brute-force lockout"
source: "HackerOne #3757036 (Collaborative Drug Discovery)"
date: 2026-05
vuln_class: race-condition
severity: medium
entry point: POST /user/session?context=portal
precondition: none
trust boundary: lockout/rate-limit control
bypass: HTTP/2 single-packet: 20-50 concurrent logins processed before the 5-attempt counter updates
proof method: all concurrent attempts return 200 without lockout
fp trap: lockout-DoS alone can be out of scope — frame as brute-force enabler
chain opportunity: unthrottled brute force -> credential attacks
tags: [race-condition, auth, rate-limit]
---
The 5-attempt lockout counter updates non-atomically; a 20-50 request HTTP/2 single-packet burst bypasses it entirely, enabling unlimited brute force.
