# Platform-wide paywall bypass via S3 ListBucket

- source: `HackerOne #3771730 (Hotmart/Teachable)`
- date: 2026-05

**source:** HackerOne #3771730 (Hotmart/Teachable)
**date:** 2026-05
**entry point:** GET https://uploads.teachablecdn.com/?list-type=2
**precondition:** none (unauth)
**trust boundary:** premium content entitlement
**bypass:** shared backend bucket has ListBucket enabled, no auth; enumerate <Key> and fetch
**proof method:** download premium videos/PDFs/slides of every creator unauthenticated
**fp trap:** CDN origin assumed public — listing exposes all keys
**chain opportunity:** single shared bucket -> platform-wide content theft
**tags:** cloud-exposure, s3, paywall, misconfig

---
