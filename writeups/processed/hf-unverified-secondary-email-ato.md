# Pre-ATO via unverified secondary email association

- source: `HackerOne #3992793 (Hugging Face)`
- date: 2026-05-29

**source:** HackerOne #3992793 (Hugging Face)
**date:** 2026-05-29
**entry point:** secondary-email association endpoint
**precondition:** attacker account
**trust boundary:** email ownership verification
**bypass:** associate a secondary email to another user's account before verification
**proof method:** email reserved pre-verification -> feeds password-reset ATO chain
**fp trap:** duplicate of the password-reset variant
**chain opportunity:** reserve victim email -> reset-flow takeover
**tags:** pre-ato, account-linking, auth

---
