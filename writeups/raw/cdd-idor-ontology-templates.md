---
title: "Cross-tenant IDOR/BOLA via predictable account IDs in ontology templates"
source: "HackerOne #3755716 / ReportCDD (Collaborative Drug Discovery)"
date: 2026-05
vuln_class: idor
severity: high
entry point: GET /api/internal/v1/accounts/{account_id}/ontology_templates
precondition: any authenticated user
trust boundary: cross-tenant isolation + vault-admin RBAC
bypass: swap sequential account_id; no server-side tenant/role check (UI gates on is_superuser only)
proof method: low-priv user reads any org's ontology templates (200 + full JSON)
fp trap: UI hides the tab -> false belief it's protected; enforce server-side
chain opportunity: sequential IDs -> scripted cross-tenant IP scraping
tags: [idor, bola, cross-tenant, privesc]
---
Low-privileged users read any organization's ontology templates by swapping a sequential account_id; authorization is enforced only in the React UI, not server-side.
