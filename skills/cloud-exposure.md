---
id: cloud-exposure
name: Cloud & Build-Artifact Exposure (secrets, buckets, registries)
phase: recon
severity: high
aliases: [cloud-exposure, exposed-secrets, firebase, s3-bucket, bucket-listing, secrets-in-js, source-map, webpack-stats, registry-exposure]
tags: [recon, cloud, secrets, misconfig]
---

# Cloud & Build-Artifact Exposure (secrets, buckets, registries)

## When to use
Use during recon and whenever JS bundles, config endpoints, storage URLs, or
container registries are in scope. Targets public cloud misconfig and leaked build
artifacts — a recurring, high-impact class with no prior dedicated skill.

## Quick checks
1. **Secrets in JS runtime config:** grep bundles for `firebaseConfig`,
   `__meteor_runtime_config__`, `apiKey`, `databaseURL`, client IDs, S3 URLs,
   access keys. `curl -s https://app/ | grep -oP 'firebaseConfig\s*=\s*\{.*?\}'`.
2. **Public Firebase RTDB:** with a leaked API key / databaseURL, test
   `https://<proj>.firebaseio.com/<node>.json?auth=<key>` for unauthenticated read
   (`/users.json`, `/messages.json`, `/templates.json`). Confirm scope, then stop.
3. **S3/GCS listing:** test `ListBucket` — `https://bucket.s3.amazonaws.com/?list-type=2`
   or a CDN origin (`uploads.<cdn>.com`); parse `<Key>` entries, fetch one file to
   prove unauthenticated read (paywalled content, IAM/CloudFormation templates).
4. **Webpack/build artifacts:** `/stats.json`, `*.map` source maps, `.env`,
   `/manifest.json` — module map, internal paths, hidden routes, CI/CD info.
5. **Container registry anon access:** `/v2/`, `/auth/token?service=...&scope=...`
   issuing a usable "public" bearer; list repos/tags with it.
6. **CMS/API enumeration:** WordPress `/wp-json/wp/v2/users`, product endpoints
   (e.g. MicroStrategy `taskProc?taskid=getProjects`) returning internal data.

## Payloads / test cases
- `curl -s https://app-vlc.<host>/ | grep -oP '"apiKey"\s*:\s*"[^"]+"'`
- `curl -s "https://<proj>.firebaseio.com/.json?auth=<key>&shallow=true"`
- `curl -s "https://<bucket>.s3.amazonaws.com/?list-type=2" | grep -oP '<Key>.*?</Key>'`
- `curl -sI https://<host>/stats.json` → `200` + JSON build graph.
- `curl -s "https://<registry>/auth/token?service=registry&scope=repository:x:pull"`

## Detection & confirmation
1. Fetch an actual record/file unauthenticated (no cookie/token) and show sensitive
   content (PII, credentials, premium asset, internal infra).
2. Quantify scope (record/file/repo count) without mass-dumping real PII.
3. Re-check from a clean client to rule out your own cached session.

## Escalation
PII dump / secret enabling further access → P1/P2. Metadata-only recon artifact
(module map, project list) → P3/P4 but feeds other skills.

## Evidence to capture
- Unauthenticated request + response excerpt (redact PII), the API key / URL
  source location in JS, and a count of exposed records/files.

## Common false positives
- Firebase API keys are public identifiers — only a finding if rules allow anon
  read. CDN URLs meant to be public. Source maps intentionally shipped.

## Related skills
- [[recon]]
- [[dorking]]
- [[api-testing]]
