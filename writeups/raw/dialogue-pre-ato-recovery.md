---
title: "Pre-account takeover via insecure account recovery"
source: "HackerOne #3824743 (Dialogue)"
date: 2026-06
vuln_class: pre-account-takeover
severity: medium
entry point: /recovery/verify_questions setup
precondition: attacker, victim email unregistered
trust boundary: email ownership before recovery setup
bypass: set recovery questions for a victim email before the owner verifies ownership
proof method: attacker-defined recovery data persists; owner locked out of recovery
fp trap: pre-ATO vs lockout: attacker also retains access path
chain opportunity: reserve recovery -> block owner + backdoor
tags: [pre-ato, account-recovery, auth]
---
Recovery questions can be configured for an email before ownership is verified; the attacker's recovery data persists and blocks the legitimate owner, a pre-account-takeover / lockout condition.
