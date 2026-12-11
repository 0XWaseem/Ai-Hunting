# OAuth / SSO / Account Linking — per-class checklist

> Companion to `skills/oauth.md` and `skills/auth-bypass.md` (pre-ATO overlaps).

## Checklist

1. **SSO binding not revoked on email change:** change the account email, then try
   the old linked IdP (Google `sub`, Facebook id). If it still authenticates into
   the same user → persistent ATO.
2. **Account linking pre-verification:** link an attacker IdP to an account created
   with the victim's (unverified) email; check it survives victim verify + password
   change, and whether the victim can unlink.
3. **2FA bypass via IdP:** 2FA enforced on password login but skipped when signing
   in through a linked external IdP.
4. **Classic OAuth tampering:** `redirect_uri` allowlist, `state` fixation/absence,
   code/`otp_rt` exchange, token leakage via `Referer`/open redirect.

## Confirmed payloads / observations

- Email change updates the email field but does NOT rebind/revoke the Google OAuth
  `sub` → attacker's original Google account keeps full access (Crowdin, Informative
  but technique valid).
- Register victim email (unverified) + link attacker Facebook → survives verify +
  password change; victim cannot unlink (PicMonkey).
- 2FA enforced on email/password but bypassed via linked Shutterstock SSO (TurboSquid).
- OAuth misconfig: zero-click ATO via `otp_rt` exchange (Sony, sidebar).

## False-positive patterns

- Account-linking that correctly requires re-verification.
- Open redirect with no token/credential riding along (low impact alone).

## Evidence requirements

- Two independent sessions (attacker IdP + victim email) operating the same account
  after the email change; or the linked-identity surviving ownership changes.
