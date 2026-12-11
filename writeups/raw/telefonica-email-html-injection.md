---
title: "HTML injection in system-generated email via name param"
source: "YesWeHack #YWH-PGM7954-617 (telefonica)"
date: 2026-05-04
vuln_class: xss
severity: medium
entry point: POST /br/register param name
precondition: can register
trust boundary: trusted email content integrity
bypass: raw HTML in name rendered inside outbound Telefonica email
proof method: payload in name appears as a clickable link inside the trusted email
fp trap: email-client filtering masks it in some clients -> looks inconsistent
chain opportunity: trusted-domain phishing / brand impersonation
tags: [xss, html-injection, email, phishing]
---
User-controlled name is embedded unsanitized into system emails; HTML/links render in the trusted email, enabling phishing from the official domain.
