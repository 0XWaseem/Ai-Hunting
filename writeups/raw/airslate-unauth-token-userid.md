---
title: "Unauthenticated token generation via user-ID enumeration"
source: "HackerOne #3766059 (airSlate/pdfFiller)"
date: 2026-05
vuln_class: auth-bypass
severity: critical
entry point: GET /api_v3/users/createEmpty
precondition: Appkey only, no auth
trust boundary: authentication integrity
bypass: supply victim userId + Appkey, no authentication -> valid token for any user
proof method: org member list leaks userIds; mint token; escalate to ORGANIZATION_ADMIN_USER
fp trap: requires Appkey but that is low-privilege obtainable
chain opportunity: token for any user -> full organization compromise
tags: [auth-bypass, idor, privesc]
---
Supplying a userId with only an Appkey and no authentication returns a valid auth token for any user; enumerate org members, forge tokens, escalate to organization admin.
