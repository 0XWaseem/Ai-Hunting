---
title: "IDOR cancels any royalty invitation"
source: "HackerOne #3844560 (Hotmart)"
date: 2026-07
vuln_class: idor
severity: medium
entry point: POST /marketplace/rest/v1/product/royalties/{INVITATION_ID}/cancel
precondition: authenticated
trust boundary: invitation ownership
bypass: numeric invitation id, no ownership check; swap id
proof method: cancel another user's pending royalty invitation
fp trap: numeric id enumerable; confirm it belongs to another user
chain opportunity: mass-cancel invitations -> business disruption
tags: [idor, bola]
---
The royalty-cancel endpoint accepts a numeric invitation id without verifying the caller owns it; swapping the id cancels other users' invitations.
