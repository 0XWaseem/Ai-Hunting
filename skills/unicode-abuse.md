---
id: unicode-abuse
name: Unicode & Homoglyph Abuse (audit-log evasion, validation bypass)
phase: exploit
severity: medium
aliases: [unicode-abuse, homoglyph, invisible-characters, audit-log-evasion, unicode-validation-bypass, zero-width]
tags: [web, input-validation, logic, anti-forensics]
---

# Unicode & Homoglyph Abuse (audit-log evasion, validation bypass)

## When to use
Use on any field that is displayed to other users, written to audit/activity logs,
or enforced for uniqueness (display name, first/last name, message subject,
username, team/project name). Targets inconsistent Unicode normalization between
validation, storage, and rendering.

## Quick checks
1. Set a name/subject field to an **invisible** character — e.g. U+3164 (Hangul
   Filler), U+200B (ZWSP), U+FEFF, U+2800 (Braille blank). Does the UI/audit log
   render it blank or anonymous?
2. Submit a field composed **entirely** of invisible characters — does validation
   ("can't be blank") pass while the stored value is visually empty?
3. Perform a logged action (create/update/delete/share) with a blanked identity —
   is the actor anonymous in the activity log?
4. **Homoglyph uniqueness bypass:** register a display name/username using
   look-alike characters (Cyrillic `а` for Latin `a`) to collide with or
   impersonate an existing name that uniqueness checks should block.
5. Check notification/email rendering for the same spoofing.

## Payloads / test cases
- `first_name = "ㅤ"` (Hangul Filler) via `PATCH /user/preferences` or profile.
- Message `subject = "ㅤㅤㅤ"` → activity log shows blank subject.
- Display name `"аdmin"` (Cyrillic а) to bypass a "name already taken" / impersonate.
- Mix zero-width joiners into otherwise-valid values to defeat exact-match filters.

## Detection & confirmation
1. Show the stored/rendered value is blank or collides, while the request carried
   non-empty bytes (include a hex dump of the payload).
2. Prove the security consequence: audit log attributes an action to a blank/wrong
   actor, or a uniqueness/impersonation control is defeated.

## Escalation
Audit-log evasion weakening accountability/forensics, or impersonation of a
privileged display name → P3/P2 depending on chain. Pure cosmetic blank → P4.

## Evidence to capture
- Hex of the submitted payload, the request, and a screenshot/response of the
  blank-or-colliding rendered value in the log/UI.

## Common false positives
- Fields that are purely cosmetic with no log/uniqueness/trust impact.
- Apps that normalize/reject on render (no persisted effect).

## Related skills
- [[business-logic]]
- [[xss]]
- [[auth-bypass]]
