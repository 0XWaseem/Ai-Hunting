---
title: "Predictable password-reset token leads to ATO"
source: "YesWeHack #YWH-PGM7954-624 (telefonica)"
date: 2026-05-11
vuln_class: auth-bypass
severity: critical
entry point: GET/POST /int/forgot-password/{uuid-token}
precondition: two attacker accounts
trust boundary: reset-token secrecy -> ATO
bypass: trigger two resets in parallel; tokens differ by ~4 hex chars; brute-force the delta
proof method: 2 owned accounts: observe near-identical tokens, brute missing hex, reset victim
fp trap: token looks random but low-entropy delta is the real weakness
chain opportunity: registration status-code enumeration selects victims -> mass ATO
tags: [auth, ato, token-predictability, password-reset]
---
Reset links are near-identical across parallel requests; only ~4 hex chars vary. Brute the delta to reset any user's password. Registration also leaks account existence via HTTP status.
