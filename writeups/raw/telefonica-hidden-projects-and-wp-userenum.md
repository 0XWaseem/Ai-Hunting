---
title: "Unauthenticated hidden-projects API + WordPress user enumeration"
source: "YesWeHack #YWH-PGM7954-626 (telefonica)"
date: 2026-05-13
vuln_class: cloud-exposure
severity: high
entry point: GET /projects/api/projects?status=hidden ; GET /{country}/wp-json/wp/v2/users
precondition: none (unauth)
trust boundary: public vs internal data boundary
bypass: status=hidden/draft/delete all return non-public records; WP REST users exposed across 9 subsites
proof method: unauth GET returns 128 hidden projects w/ manager PII + Mongo ids; wp users list w/ admin pvftadmin
fp trap: marked duplicate; some data argued 'public' by program
chain opportunity: employee emails + admin username -> spear-phishing + credential attacks
tags: [info-disclosure, user-enum, wordpress, recon]
---
A generic missing-authorization filter returns hidden/draft/delete project records unauthenticated, plus WP REST user enumeration across 9 country subsites and a login-error username differential confirming the admin account.
