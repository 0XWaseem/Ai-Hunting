# Blind SSRF in CloudImport via incomplete private-IP filtering

- source: `HackerOne #3850852 (Redis)`
- date: 2026-07

**source:** HackerOne #3850852 (Redis)
**date:** 2026-07
**entry point:** POST /api/v1/.../import storageSettings.url
**precondition:** Redis Cloud account
**trust boundary:** egress/internal-network boundary
**bypass:** RFC1918 not blocked; follow 302 to 127.0.0.1; hex/decimal/octal/IPv4-mapped encodings
**proof method:** Collaborator receives server-side request; timing oracle maps internal hosts/ports
**fp trap:** blind -> use timing oracle (400 immediate vs 30s timeout)
**chain opportunity:** internal network reachability + service discovery
**tags:** ssrf, blind, filter-bypass

---
