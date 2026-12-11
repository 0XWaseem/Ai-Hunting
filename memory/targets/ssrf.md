# Server-Side Request Forgery (SSRF) — per-class checklist

> Companion to `skills/ssrf.md` and the registry. Filled from confirmed findings
> and FPs; keep it current.

## Checklist

1. Find server-side fetch surfaces: URL inputs, webhooks, image proxies,
   PDF generators, SSO/redirect handlers, feed importers.
2. Test with a canary domain first (DNS/HTTP log) — non-destructive.
3. Confirm internal reachability: 169.254.169.254 (cloud metadata) only as a
   demonstration, minimal and scoped.
4. Check redirect-follow behavior (SSRF via open redirect chains).
5. Check protocol schemes: file://, gopher://, dict:// (as applicable).

## Confirmed payloads / observations

_(none yet)_

## False-positive patterns

_(none yet — see memory/FALSE_POSITIVE_DB.md)_

## Evidence requirements

- Request showing the URL parameter + response differing between canary and
  internal address (or canary hit log).
- Never capture metadata secrets into evidence; note the exposure only.
## Corpus observations (2026 report intake)

- **Private-IP filter bypass ladder (blind SSRF):** RFC1918 ranges (`10/8`,
  `172.16/12`, `192.168/16`) often NOT blocked even when loopback/metadata are;
  follow 302 redirects to `127.0.0.1`; try hex/decimal/octal/IPv4-mapped/
  trailing-dot host encodings; `userinfo@` tricks. Timing oracle (immediate 400 =
  blocked, 30s timeout = outbound attempt) for internal host/port discovery (Redis
  CloudImport `storageSettings.url`).
- **Egress-proxy credential leak:** a server-side URL fetch that routes through an
  egress proxy can leak proxy credentials to an attacker-controlled server (Bilt/HF).
- Use only a user-provided Collaborator domain; never curl it yourself (see AGENTS §12).
