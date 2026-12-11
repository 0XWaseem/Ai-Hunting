---
title: "Unauthenticated POS check enumeration exposes cross-merchant transactions"
source: "HackerOne #3991108 (Bilt)"
date: 2026-05-28
vuln_class: auth-bypass
severity: high
entry point: GET /public/pos/checks?checkNumber= ; GET /public/pos/orders/{orderId}/checks/{checkId}
precondition: none (unauth)
trust boundary: payment data confidentiality
bypass: predictable checkNumber leaks checkId/orderId across merchants; second endpoint returns full check unauth
proof method: unauth enumeration returns itemized checks incl card brand + last4
fp trap: duplicate of sibling report
chain opportunity: enumerate live tabs across merchants -> payment data at scale
tags: [broken-auth, enumeration, idor, payment]
---
A predictable list parameter leaks object ids across merchants; a second unauthenticated endpoint returns full transaction data including card brand and last4. Missing-auth + enumeration chain.
