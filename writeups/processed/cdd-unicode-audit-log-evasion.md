# Audit-log obfuscation via invisible Unicode display name

- source: `HackerOne #3759212 / #3760717 (Collaborative Drug Discovery)`
- date: 2026-05

**source:** HackerOne #3759212 / #3760717 (Collaborative Drug Discovery)
**date:** 2026-05
**entry point:** POST /user/preferences (first/last name) ; message subject
**precondition:** read-only access
**trust boundary:** audit-log accountability + input validation
**bypass:** set name/subject to U+3164 Hangul Filler; validation passes but renders blank
**proof method:** activity log attributes actions to a blank/anonymous actor
**fp trap:** cosmetic-looking -> but it defeats forensic attribution
**chain opportunity:** anonymous privileged actions -> anti-forensics in a regulated platform
**tags:** unicode-abuse, audit-log-evasion, input-validation

---
