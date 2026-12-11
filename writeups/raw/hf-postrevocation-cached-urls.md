---
title: "Content delivery after repo privatization/deletion via cached signed URLs"
source: "HackerOne #4007667 (Hugging Face)"
date: 2026-06-07
vuln_class: business-logic
severity: high
entry point: GET /api/resolve-cache + signed LFS URL
precondition: previously issued URL
trust boundary: revocation enforcement
bypass: previously-issued CloudFront/signed-LFS URLs keep serving after privatize/delete
proof method: fetch content via old URL after repo made private or deleted
fp trap: CDN caching mistaken for app bug — prove it is post-revocation
chain opportunity: leaked/shared URLs survive revocation -> data exposure
tags: [business-logic, access-control, caching, revocation]
---
Signed/cached delivery URLs keep serving repository content after the repo is privatized or deleted; revocation is not enforced at the CDN/signing layer.
