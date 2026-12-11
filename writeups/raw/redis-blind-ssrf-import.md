---
title: "Blind SSRF in CloudImport via incomplete private-IP filtering"
source: "HackerOne #3850852 (Redis)"
date: 2026-07
vuln_class: ssrf
severity: medium
entry point: POST /api/v1/.../import storageSettings.url
precondition: Redis Cloud account
trust boundary: egress/internal-network boundary
bypass: RFC1918 not blocked; follow 302 to 127.0.0.1; hex/decimal/octal/IPv4-mapped encodings
proof method: Collaborator receives server-side request; timing oracle maps internal hosts/ports
fp trap: blind -> use timing oracle (400 immediate vs 30s timeout)
chain opportunity: internal network reachability + service discovery
tags: [ssrf, blind, filter-bypass]
---
The import worker fetches a user URL; loopback/metadata are blocked but RFC1918 ranges and 302-redirects to 127.0.0.1 are not, with encoding bypasses and a timing oracle for internal discovery.
