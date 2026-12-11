---
title: "Persistent ATO via pre-verification token leakage + magic-link replay"
source: "HackerOne #3876491 (PicMonkey)"
date: 2026-05
vuln_class: pre-account-takeover
severity: critical
entry point: GET /_/api/web/users/{id}
precondition: account created, unverified
trust boundary: token confidentiality + verification
bypass: user endpoint returns id_token/refresh_token before verification; tokens survive pw change
proof method: replay leaked refresh/magic-link token after owner changes password -> persistent control
fp trap: informative triage; still a reusable pre-verification-leak pattern
chain opportunity: token leak -> magic-link session replay -> persistent ATO
tags: [pre-ato, auth, token-leakage, magic-link]
---
A user endpoint returns id_token/refresh_token before email verification; the tokens remain valid after password change and can be replayed in the Magic Link flow for persistent account takeover.
