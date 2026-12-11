---
id: pre-account-takeover
name: Pre-Account Takeover (unverified-email & SSO binding)
phase: exploit
severity: high
aliases: [pre-account-takeover, pre-ato, account-linking, unverified-email, sso-binding, pre-registration-ato]
tags: [web, auth, account-takeover, oauth]
---

# Pre-Account Takeover (unverified-email & SSO binding)

## When to use
Use on any registration / email-change / account-linking / SSO flow where an
account can be created or mutated **before** the email is verified, or where a
linked identity (OAuth `sub`, Facebook id, password, recovery questions) is not
re-validated when ownership changes. Recurs across programs; a distinct pattern
from object-level IDOR and from classic OAuth `redirect_uri` tampering.

## Quick checks
1. Register an account using the **victim's** email address (do not verify it).
   Set a password / link an attacker IdP / set recovery questions.
2. Have the victim later "sign up" or recover — observe the app says the account
   already exists, or silently binds the victim to the attacker-seeded account.
3. Change an account's email, then try the **old** linked IdP (Google `sub`) —
   does it still authenticate into the same account?
4. After the legitimate owner verifies / changes password, check whether the
   attacker's binding (password, IdP, recovery answers) still grants access.
5. Check whether the victim can see or remove the attacker's linked identity.
6. Look for user endpoints that return `id_token`/`refresh_token` before
   verification (pre-verification token leakage).

## Payloads / test cases
- Signup with `email=victim@corp.com` (unverified) + link attacker Facebook/Google.
- Change email to `victim+alias@gmail.com`, then OAuth sign-in with the original
  attacker Google account → lands on the same user id.
- Set recovery questions/answers for a victim email pre-ownership → block the
  owner's recovery and keep a backdoor.
- Capture a pre-verification `GET /_/api/web/users/{id}` returning tokens; replay
  the refresh/magic-link token after the owner changes password.

## Detection & confirmation
1. Two independent sessions (attacker binding + victim email) operate the **same**
   account id after the ownership change — show a mutation in one reflected in the other.
2. Confirm the binding survives: email verification, password reset, and that the
   victim cannot unlink it.
3. Reproduce with two owned accounts; never target a real third party's email.

## Escalation
Persistent, full-control ATO surviving the owner's remediation → P1/P2. Pre-ATO
that only blocks the owner (lockout) without attacker access → P3/business-logic.

## Evidence to capture
- Account-id proof that both identities resolve to one user.
- Before/after: binding present after verify + password change.
- Raw request/response for the seeding step and the post-change auth step.

## Common false positives
- Flows that correctly force re-verification before linking/mutation.
- "Account already exists" with no attacker-controlled data retained.
- Open redirect with no token riding along (low impact alone).

## Related skills
- [[oauth]]
- [[auth-bypass]]
- [[business-logic]]
