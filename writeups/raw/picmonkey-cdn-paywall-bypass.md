---
title: "Free-tier full-res download via Google CDN URL manipulation"
source: "HackerOne #3882117 (PicMonkey)"
date: 2026-05
vuln_class: business-logic
severity: high
entry point: GET /docs/v1/listDocuments
precondition: free-tier account
trust boundary: paywall entitlement
bypass: listDocuments returns googleusercontent URLs; append =s0 (share) or -d (download)
proof method: free tier retrieves original full-res, bypassing Pro paywall
fp trap: CDN URL is 'public' — but suffix yields original, not thumbnail
chain opportunity: mass full-res export without subscription
tags: [business-logic, paywall, idor, cdn]
---
Document list returns googleusercontent CDN URLs; appending =s0 or -d yields the original full-resolution asset, bypassing the Pro paywall.
