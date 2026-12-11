---
title: "Server-side upload-limit bypass via client-side config manipulation"
source: "HackerOne #3844552 (Hotmart)"
date: 2026-07
vuln_class: business-logic
severity: high
entry point: GET /marketplace/rest/v3/product/{id}/content/config?type=EBOOK
precondition: authenticated
trust boundary: server-side limit enforcement
bypass: config response returns byteSizeLimit/maxFilesPerEntity; raise them in the response
proof method: backend accepts uploads exceeding the original limits (no server validation)
fp trap: client-trusted limit mistaken for enforced
chain opportunity: resource abuse; pattern applies to any client-returned limit
tags: [business-logic, client-side-trust, file-upload]
---
Upload limits are returned to the frontend and trusted; intercepting and raising byteSizeLimit/maxFilesPerEntity lets uploads exceed limits with no independent server validation.
