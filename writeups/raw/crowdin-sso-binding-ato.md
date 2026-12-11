---
title: "Persistent ATO via Google SSO binding not revoked on email change"
source: "HackerOne #3862975 (Crowdin)"
date: 2026-07
vuln_class: oauth
severity: critical
entry point: change email + Google SSO sign-in
precondition: attacker linked Google at signup
trust boundary: identity re-binding on ownership change
bypass: email change updates the field but does not rebind/revoke the OAuth sub
proof method: attacker's original Google account still authenticates into the account after email change
fp trap: informative triage; SSO-binding pattern is reusable
chain opportunity: persistent full-control ATO surviving owner's email change
tags: [oauth, sso-binding, ato]
---
Changing the account email does not rebind or revoke the linked Google OAuth sub; the attacker's original Google account keeps full authenticated access to the account.
