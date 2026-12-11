---
title: "Open redirect via redirect_url on signup"
source: "HackerOne #3836460 (ManoMano)"
date: 2026-07
vuln_class: open-redirect
severity: medium
entry point: GET /pro-account/signup?redirect_url=
precondition: victim clicks link
trust boundary: redirect destination validation
bypass: unvalidated redirect_url -> external attacker domain after flow
proof method: victim lands on attacker-domain.com from a trusted manomano.co.uk link
fp trap: open redirect alone is low impact -> needs a chain
chain opportunity: chain to OAuth/token theft or phishing for real impact
tags: [open-redirect]
---
The signup redirect_url is unvalidated; after completing the flow the victim is redirected to an attacker-controlled host. Low impact unless chained to token/OAuth theft.
