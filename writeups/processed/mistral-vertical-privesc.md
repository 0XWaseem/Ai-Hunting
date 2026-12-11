# Org member restores organization_admin after downgrade

- source: `HackerOne #3927756 (Mistral AI)`
- date: 2026-08

**source:** HackerOne #3927756 (Mistral AI)
**date:** 2026-08
**entry point:** PATCH /api/users/organization/members/{uuid}
**precondition:** downgraded member session
**trust boundary:** role-assignment authorization
**bypass:** downgraded member session still assigns itself organization_admin via role_names
**proof method:** member -> organization_admin vertical privilege escalation
**fp trap:** backend trusts the role in the request without re-checking caller authority
**chain opportunity:** self-promote to admin -> full org control
**tags:** broken-access-control, privesc

---
