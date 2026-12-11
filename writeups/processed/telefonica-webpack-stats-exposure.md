# Webpack stats.json build artifact exposed

- source: `YesWeHack #YWH-PGM7954-618 (telefonica)`
- date: 2026-05-05

**source:** YesWeHack #YWH-PGM7954-618 (telefonica)
**date:** 2026-05-05
**entry point:** GET /stats.json
**precondition:** none (unauth)
**trust boundary:** internal build details public
**bypass:** direct request returns the webpack module graph
**proof method:** HTTP 200 JSON with module structure, internal paths, CI/CD + auth components
**fp trap:** no direct secret -> easy to dismiss, but it is a recon multiplier
**chain opportunity:** maps auth/authz/business-logic components for targeted testing
**tags:** info-disclosure, recon, webpack, source-artifact

---
