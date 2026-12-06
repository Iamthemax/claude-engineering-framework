# Security standards

Security is an engineering requirement, not an optional enhancement.

## Always consider

- Authentication, authorization, and least-privilege access.
- Input validation at every trust boundary; output encoding for every sink (HTML, SQL, shell, logs, URLs).
- Injection: SQL, NoSQL, command, template, and path traversal.
- Cross-site scripting (XSS) and cross-site request forgery (CSRF) where applicable.
- Server-side request forgery (SSRF) whenever the server fetches a user-influenced URL.
- Sensitive data exposure in responses, logs, errors, analytics, and client bundles.
- Session management: secure, HttpOnly, SameSite cookies; token expiry and rotation.
- Rate limiting and abuse prevention on authentication and expensive endpoints.
- Dependency vulnerabilities (run the ecosystem's audit tool when dependencies change).
- Secure error handling: no stack traces or internal identifiers in client responses.
- Encryption in transit and at rest; secrets in a secret manager or environment, never in source.

## Rules

- Never expose secrets in logs, source code, error messages, or client responses.
- Never bypass or weaken access controls for convenience, including "temporarily".
- Enforce authorization on the server, at the layer that owns the resource; client-side checks are UX only.
- Use established security libraries and the project's existing security patterns; do not hand-roll crypto, auth, or sanitizers.
- Parameterize queries; never build SQL or shell commands by string concatenation with untrusted data.
- Do not claim a system is secure merely because these points were considered. State what was checked and what was not.
