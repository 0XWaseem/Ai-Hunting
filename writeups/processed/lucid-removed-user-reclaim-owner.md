# Removed user reclaims Owner role via authorization bypass

- source: `HackerOne #3806646 (Lucid)`
- date: 2026-06

**source:** HackerOne #3806646 (Lucid)
**date:** 2026-06
**entry point:** PUT /documents/{id}/users/{uid}
**precondition:** removed from document
**trust boundary:** access revocation at time of use
**bypass:** removed user still calls the user-role API and re-adds self as owner
**proof method:** removed account restores Owner and full admin control
**fp trap:** UI removal mistaken for revoked access
**chain opportunity:** re-add self -> modify other roles -> full control
**tags:** broken-access-control, privesc

---
