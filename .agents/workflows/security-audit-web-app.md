---
description: Run a focused security review from scope definition to remediation validation.
---

# Workflow: Security Audit for a Web App

Run a focused security review from scope definition to remediation validation.

**Related bundles:** `Security Engineer`, `Security Developer`, `Observability & Monitoring`

## Prerequisites

- Explicit authorization for testing.
- In-scope targets documented.
- Logging and environment details available.

## Steps

### 1. Define scope and threat model
- **Goal:** Identify assets, trust boundaries, and attack paths.
- **Skills:** `@ethical-hacking-methodology`, `@threat-modeling-expert`, `@attack-tree-construction`
- **Prompt example:** `Use @threat-modeling-expert to map critical assets and trust boundaries for my web app.`

### 2. Review auth and access control
- **Goal:** Detect account takeover and authorization flaws.
- **Skills:** `@broken-authentication`, `@auth-implementation-patterns`, `@idor-testing`
- **Prompt example:** `Use @idor-testing to verify unauthorized access on multitenant endpoints.`

### 3. Assess API and input security
- **Goal:** Uncover high-impact API and injection vulnerabilities.
- **Skills:** `@api-security-best-practices`, `@api-fuzzing-bug-bounty`, `@top-web-vulnerabilities`
- **Prompt example:** `Use @api-security-best-practices to audit auth, billing, and admin endpoints.`

### 4. Harden and verify
- **Goal:** Convert findings into fixes and verify evidence of mitigation.
- **Skills:** `@security-auditor`, `@sast-configuration`, `@verification-before-completion`
- **Prompt example:** `Use @verification-before-completion to prove that the mitigations are effective.`
