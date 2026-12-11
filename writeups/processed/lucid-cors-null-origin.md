# CORS null-origin misconfiguration leaks authenticated session

- source: `HackerOne #3800438 (Lucid)`
- date: 2026-06

**source:** HackerOne #3800438 (Lucid)
**date:** 2026-06
**entry point:** GET /users/userSession
**precondition:** victim authenticated in browser
**trust boundary:** cross-origin read protection
**bypass:** Access-Control-Allow-Origin: null + Allow-Credentials: true; attacker page via data:/sandboxed iframe
**proof method:** attacker origin 'null' reads full userSession (PII) with victim cookies
**fp trap:** reflected-origin CORS needs credentials:true to matter
**chain opportunity:** exfil session -> account data; chain to further auth
**tags:** cors, info-disclosure

---
