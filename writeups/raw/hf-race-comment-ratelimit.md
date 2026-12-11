---
title: "Race condition bypasses comment rate limit"
source: "HackerOne #3994474 (Hugging Face)"
date: 2026-05-29
vuln_class: race-condition
severity: medium
entry point: POST discussion comment
precondition: authenticated
trust boundary: rate-limit integrity
bypass: parallel requests before the 6/hour counter updates
proof method: N concurrent posts succeed where <=6 expected -> persistent spam
fp trap: lone rate-limit bypass may be seen as low impact
chain opportunity: spam/abuse at scale; pattern reused on OTP/invite limits
tags: [race-condition, toctou, rate-limit]
---
The comments-per-hour counter is read-modify-write; firing requests in parallel bypasses the 6/hour limit for persistent spam.
