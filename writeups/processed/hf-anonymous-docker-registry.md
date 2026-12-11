# Anonymous read to enterprise Docker registry

- source: `HackerOne #3990369 (Hugging Face)`
- date: 2026-05-28

**source:** HackerOne #3990369 (Hugging Face)
**date:** 2026-05-28
**entry point:** GET /auth/token ; registry /v2/
**precondition:** none (unauth)
**trust boundary:** private image confidentiality
**bypass:** token endpoint issues a usable 'public' bearer with full read to 185 repos
**proof method:** anon bearer lists/pulls internal+unreleased model images; Basic-Auth pw reflected
**fp trap:** duplicate -> informative, but anon registry read is reusable
**chain opportunity:** internal/unreleased model exfiltration
**tags:** cloud-exposure, registry, broken-auth

---
