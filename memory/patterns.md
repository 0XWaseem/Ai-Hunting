# Patterns

Recurring technical patterns observed across targets. Updated via learning engine
distill + human review. Each entry: pattern, where it appears, why it works, countercheck.

## How to use

- Before testing a class, check `memory/targets/<vuln>.md` for the checklist.
- If a pattern here matches your current target's stack, prioritize the related skill.

## Patterns

- **auth-bypass** (n=6, fp_rate=0%): top signals `privilege_escalation, auth_bypass, no_authorization_check`.
- **cloud-exposure** (n=6, fp_rate=0%): top signals `no_authorization_check, verbose_error`.
- **business-logic** (n=4, fp_rate=0%): top signals `no_authorization_check`.
- **idor** (n=4, fp_rate=0%): top signals `object_reference_guessable, no_authorization_check`.
- **pre-account-takeover** (n=3, fp_rate=0%): top signals `auth_bypass, privilege_escalation`.
- **api-testing** (n=2, fp_rate=0%): top signals `no_authorization_check, mass_assignment`.
- **oauth** (n=2, fp_rate=0%): top signals `auth_bypass, privilege_escalation`.
- **race-condition** (n=2, fp_rate=0%): top signals `race_condition, auth_bypass`.
- **ssrf** (n=2, fp_rate=0%): top signals `ssrf_metadata, no_authorization_check, verbose_error`.
- **xss** (n=2, fp_rate=0%): top signals `reflection, no_output_encoding`.

## Signal co-occurrence notes

- High-FP signals (see `FALSE_POSITIVE_DB.md`) are listed there, not here.
- A signal is a pattern only after it appeared on 2+ distinct targets with
  confirmed outcomes.
