# Broken Access Control / BFLA / Function-Level Authz — per-class checklist

> Companion to `skills/auth-bypass.md`, `skills/idor.md`, `skills/api-testing.md`.
> This file covers authorization gaps that are NOT pure object-id swaps (that is
> `idor.md`): function/role-level authz, UI-vs-API mismatches, and role lifecycle.
> Filled from confirmed findings; keep current.

## Checklist

1. **UI-hides-but-API-allows (BFLA):** whenever the UI returns 403/hides a button,
   replay the raw API call with a low-privileged session. Many backends enforce
   authz only in the frontend (React `is_superuser` props, disabled buttons).
2. **Role matrix sweep:** for every role (owner/admin/member/viewer/read-only/
   moderator/author), test every write + read endpoint. Viewers reading API keys,
   audit logs, billing, or exports is a recurring win.
3. **Role lifecycle / TOCTOU:** downgrade or remove a user, then (a) replay a
   privileged action they captured earlier, (b) re-add themselves, (c) finish an
   action started while privileged. "Permissions checked at creation, not at use".
4. **Cross-tenant / cross-org:** swap `account_id` / `org_id` / `vault_id` /
   `tenant` in path, body, header, or referer. Sequential/predictable org IDs make
   it enumerable.
5. **List endpoints leak membership:** `.../users/with_permissions`, member lists,
   team_memberships returned for everyone who shares a workspace.
6. **Unauthenticated API:** drop the session cookie / Authorization header entirely
   on `/public/*`, `/api/internal/*`, `/auth/token` — missing auth beats weak authz.

## Confirmed payloads / observations

- `GET /api/internal/v1/accounts/{account_id}/ontology_templates` — low-priv user
  reads any org's data; UI gates on `props.headerProps.is_superuser` only (CDD).
- `DELETE /vaults/{vault_id}/plate_block_templates/{id}.json` by a read-add role —
  sequential parser id, constant vault id (CDD).
- `PUT /api/internal/v1/vaults/{id}/users/{uid}/permissions` replayed by an admin
  with their own uid → self-downgrade → permanent admin lockout (CDD).
- `PATCH /api/users/organization/members/{uuid}` `role_names:[organization_admin]`
  by a downgraded member → vertical priv-esc (Mistral, admin.mistral.ai).
- `GET /vaults/{id}/exports/{id}` presigned S3 URL: perms checked at export
  creation, not at download → ReadOnly downloads admin export (CDD).
- `GET /api/v1/accounts/{id}` / audit-log export → Viewer sees API keys, team PII,
  billing (Redis).

## False-positive patterns

- UI 403 + API 403 with generic body misread as success — diff the body.
- Public/shared objects legitimately readable.
- "Self" endpoints returning the caller's own data are not cross-user.

## Evidence requirements

- Paired requests: privileged baseline vs low-privileged/removed-user replay, same
  object, showing 200 + privileged effect. Role/account mapping table. Before/after
  state for any write (role change, deletion).
