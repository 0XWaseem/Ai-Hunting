---
title: "BOLA on unit object — any member reads another member's unit"
source: "HackerOne #3990834 (Bilt)"
date: 2026-05-28
vuln_class: idor
severity: medium
entry point: GET /property/unit/{unitUuid}
precondition: authenticated member (JWT)
trust boundary: object ownership
bypass: JWT required (401 without) but no ownership check; swap unitUuid
proof method: member B reads member A's unit object
fp trap: UUIDv4 not enumerable -> downgrades to low unless ids leak
chain opportunity: leaked unit UUIDs elsewhere -> mass cross-member read
tags: [idor, bola, authorization]
---
Endpoint authenticates (401 without JWT) but never checks object ownership; any member reads another member's unit. Non-enumerable UUIDs cap impact unless ids leak.
