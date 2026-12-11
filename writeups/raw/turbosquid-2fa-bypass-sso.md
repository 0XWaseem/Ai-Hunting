---
title: "2FA bypass via linked Shutterstock SSO"
source: "HackerOne #3884787 (TurboSquid)"
date: 2026-05
vuln_class: oauth
severity: medium
entry point: login via external IdP
precondition: 2FA enabled account
trust boundary: 2FA enforcement across auth paths
bypass: 2FA enforced on password login but skipped on linked-IdP sign-in
proof method: sign in via Shutterstock SSO to reach the account without the 2FA challenge
fp trap: duplicate -> informative
chain opportunity: bypass 2FA -> account access despite protection
tags: [oauth, 2fa-bypass, sso]
---
Two-factor authentication is enforced on the email/password path but bypassed by authenticating through a linked external identity provider.
