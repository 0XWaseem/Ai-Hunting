# Authentication Bypass — per-class checklist

> Companion to `skills/auth-bypass.md` and the registry. Filled from confirmed
> findings and FPs; keep it current.

## Checklist

1. Map the auth flow: login, session issuance, password reset, MFA, session fix.
2. Test reset flows: host header poisoning, token predictability, token in URL.
3. Test session: cookie flags, session fixation, concurrent session handling.
4. Test rate limiting / credential stuffing defenses (non-destructively).
5. Test MFA: bypass via API path, missing enforcement on sensitive actions.
6. Test default/weak credentials only with explicit approval.

## Confirmed payloads / observations

_(none yet)_

## False-positive patterns

_(none yet — see memory/FALSE_POSITIVE_DB.md)_

## Evidence requirements

- Full auth flow captured: request chain proving the bypass and the protected
  action it enables.
## Corpus observations (2026 report intake) — tokens & pre-ATO

- **Predictable reset tokens:** two parallel reset requests whose tokens differ by
  only ~4 hex chars → brute-force the delta → ATO (Telefónica).
- **UUIDv1 confirmation tokens:** time-based UUIDs are enumerable; generate the
  range between two parallel registrations, validate against a token-check API
  (Telefónica). Treat UUIDv1 as non-secret.
- **Pre-verification token leakage:** user object endpoint returns `id_token`/
  `refresh_token` before email verification; tokens survive password change →
  persistent ATO + magic-link replay (PicMonkey).
- **Recovery-state manipulation:** forcing progression through a multi-step recovery
  flow (manipulating client responses) reaches the reset step for arbitrary users,
  or bricks the account into "expired" (Dialogue).
- **Username/email enumeration:** differential login errors ("user not registered"
  vs "password incorrect"), registration status-code differences, WP REST
  `/wp-json/wp/v2/users`.
- **Pre-account-takeover** (unverified email + account/SSO linking) has its own
  skill: `skills/pre-account-takeover.md`.
