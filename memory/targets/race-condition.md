# Race Condition / TOCTOU — per-class checklist

> Companion to `skills/race-condition.md`. Safe racing only — never alter real
> balances or spam third parties.

## Checklist

1. **Single-packet attack (HTTP/2):** Burp Repeater "Send group in parallel" with
   20-50 identical requests to defeat rate limits, lockouts, one-time actions.
2. **Rate-limit / lockout bypass:** fire N concurrent login / OTP / comment / invite
   requests before the counter updates (counter is read-modify-write, not atomic).
3. **Duplicate creation:** parallel create of memberships / projects / resources →
   duplicate records with different IDs → inconsistent authz evaluation.
4. **Auth-state TOCTOU:** start a privileged action, change role/state mid-flight,
   complete it (permission checked once, at start).
5. **One-time tokens / coupons / approvals:** replay concurrently to use twice.

## Confirmed payloads / observations

- `POST /user/session?context=portal` ×20-50 HTTP/2 parallel → 5-attempt lockout
  never triggers → unlimited brute force (CDD login).
- Concurrent TOTP confirmation requests bypass the remaining-attempt limit (HF 2FA).
- Parallel `POST /vaults/{id}/vault_members` → duplicate active memberships; later
  role downgrade not reflected across all records (CDD).
- Race on comment creation bypasses 6-comments/hour limit → persistent spam (HF).
- Concurrent member-add bypasses an addition restriction (SiriusXM).

## False-positive patterns

- Account-lockout-DoS alone is often out of scope / ineligible — but the *race*
  technique is reusable; chain it to a confidentiality/integrity impact.
- Apparent duplicate that the backend later de-dupes.

## Evidence requirements

- The parallel request group + responses showing N successes where ≤1 was expected;
  the resulting duplicate/over-limit state.
