---
title: "ReadOnly user downloads exports created with higher privileges"
source: "HackerOne #3781767 (Collaborative Drug Discovery)"
date: 2026-06
vuln_class: business-logic
severity: medium
entry point: GET /vaults/{id}/exports/{id}
precondition: downgraded ReadOnly user
trust boundary: time-of-use authorization
bypass: permissions checked at export creation, not at download; presigned S3 redirect still served
proof method: ReadOnly replays export download and gets the full ZIP via fresh presigned URL
fp trap: presigned URL rotates each request but still succeeds
chain opportunity: temporary-elevation -> export -> downgrade pattern
tags: [business-logic, access-control, toctou]
---
The export download endpoint checks permissions at creation time, not at download; a user downgraded to ReadOnly still downloads a full export via a freshly-issued presigned S3 URL.
