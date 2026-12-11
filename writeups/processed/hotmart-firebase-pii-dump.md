# Unauthenticated Firebase DB exposing 300k+ user records

- source: `HackerOne #3772032 (Hotmart)`
- date: 2026-05

**source:** HackerOne #3772032 (Hotmart)
**date:** 2026-05
**entry point:** Firebase apiKey in __meteor_runtime_config__ ; REST .json
**precondition:** none (unauth)
**trust boundary:** PII confidentiality
**bypass:** apiKey extracted from Meteor runtime config; RTDB rules allow anon read
**proof method:** unauth dump of 300k+ records (CPF, phones, emails, UUIDs) from club-notifications-prd
**fp trap:** firebase key is public id — bug is the open rules, not the key
**chain opportunity:** UUIDs reusable for IDOR; future meeting links auto-exposed
**tags:** cloud-exposure, firebase, secrets-in-js, pii

---
