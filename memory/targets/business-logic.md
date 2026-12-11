# Business Logic — per-class checklist

> Companion to `skills/business-logic.md`. Confirmed logic abuses from the corpus.

## Checklist

1. **Quota / limit bypass:** enforce limits server-side? Exceed max members, seats,
   storage buckets, plan caps via repeated/parallel create calls.
2. **Client-side-trusted config:** endpoints that return limits to the frontend
   (`byteSizeLimit`, `maxFilesPerEntity`, feature flags). Intercept the response,
   raise the values, confirm the backend does not re-validate.
3. **Paywall / entitlement bypass:** premium content reachable via direct CDN URL
   (append `=s0`, `-d`, size/download suffixes to googleusercontent/S3 links), free
   tier downloading full-res, plan-gated features via API.
4. **Workflow-state bypass:** replay an action after a state transition that should
   block it — reply on a *resolved* thread, delete a parent mid-reply, act on a
   closed/cancelled/expired object.
5. **Email/identity reservation:** set/associate an email/recovery data before the
   owner verifies it (see auth-bypass.md pre-ATO).
6. **Price/coupon/credit:** never alter real balances; prove the logic flaw with the
   smallest safe transaction.

## Confirmed payloads / observations

- `POST /api/users/invite` past a documented 5,000-user cap, server accepts (CDD).
- `GET /marketplace/rest/v3/product/{id}/content/config?type=EBOOK` returns upload
  limits; edit response → upload beyond limit, no server validation (Hotmart).
- PicMonkey free tier: `/docs/v1/listDocuments` → googleusercontent URL + `=s0`/`-d`
  → original full-res, bypassing Pro paywall.
- Resolved comment thread still accepts `POST .../comments` on replay (CDD).

## False-positive patterns

- "Limit" that the server silently re-clamps (test the actual stored effect).
- Intended grace/overage behavior documented in the product.

## Evidence requirements

- Request/response showing the state or limit that should have blocked the action,
  plus the successful out-of-policy result and its persisted effect.
