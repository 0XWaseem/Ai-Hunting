---
title: "Unauthenticated Firebase DB exposing 300k+ user records"
source: "HackerOne #3772032 (Hotmart)"
date: 2026-05
vuln_class: cloud-exposure
severity: critical
entry point: Firebase apiKey in __meteor_runtime_config__ ; REST .json
precondition: none (unauth)
trust boundary: PII confidentiality
bypass: apiKey extracted from Meteor runtime config; RTDB rules allow anon read
proof method: unauth dump of 300k+ records (CPF, phones, emails, UUIDs) from club-notifications-prd
fp trap: firebase key is public id — bug is the open rules, not the key
chain opportunity: UUIDs reusable for IDOR; future meeting links auto-exposed
tags: [cloud-exposure, firebase, secrets-in-js, pii]
---
A Firebase apiKey embedded in the Meteor __meteor_runtime_config__ object grants anonymous REST access to a production RTDB, dumping 300k+ user records including Brazilian CPF IDs.
