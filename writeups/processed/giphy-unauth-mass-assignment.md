# Unauthenticated mass assignment on reports API

- source: `HackerOne #3861549 (Shutterstock/Giphy)`
- date: 2026-04

**source:** HackerOne #3861549 (Shutterstock/Giphy)
**date:** 2026-04
**entry point:** OPTIONS + POST /api/v3/reports/
**precondition:** none (unauth)
**trust boundary:** privileged field integrity
**bypass:** OPTIONS leaks schema; anon POST injects moderator_action/reporter_ip etc.
**proof method:** unauth request sets privileged moderator fields and spoofs reporter_ip
**fp trap:** fields echoed in response can be mistaken for stored
**chain opportunity:** IP spoofing + moderator-field injection -> abuse pipeline
**tags:** mass-assignment, api, ip-spoof

---
