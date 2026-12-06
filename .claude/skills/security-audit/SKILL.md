---
name: security-audit
description: Focused security review of code or a change - trust boundaries, authentication and authorization, injection, data exposure, secrets, and dependencies - with concrete exploit scenarios. Use for auth, payment, file upload, user input, external integrations, or when asked for a security review.
---

# Security audit

## Steps

1. **Map the attack surface.** Entry points (routes, handlers, jobs, webhooks, CLI, file inputs), trust boundaries, and the data and privileges each touches.
2. **Authentication and authorization.** Every entry point requires the right identity. Every resource access checks ownership or role on the server. Look for IDOR, missing checks on secondary paths, and privilege escalation.
3. **Input handling.** Validation at the boundary; parameterized queries; no untrusted data in shell commands, templates, file paths, redirects, or server-side fetches (SSRF).
4. **Output and exposure.** XSS via unescaped output; secrets, tokens, or personal data in responses, logs, errors, or client bundles; verbose error messages.
5. **Sessions and tokens.** Cookie flags, expiry, rotation, revocation, CSRF protection for cookie-authenticated state changes.
6. **Secrets and configuration.** No secrets in source or history; safe defaults; debug modes off in production config.
7. **Abuse resistance.** Rate limits, size limits, timeouts, and idempotency on sensitive or expensive operations.
8. **Dependencies.** Run the ecosystem's audit tool (for example `npm audit`, `pip-audit`, `cargo audit`) when dependencies are in scope.

## Output

For each finding: location, vulnerability class, a concrete exploit scenario, impact, likelihood, and a fix that uses the project's existing security patterns. Separate confirmed findings from suspicions. State clearly what was not reviewed. Never conclude that the code "is secure"; conclude what was checked and found.
