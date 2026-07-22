# Security pass

This is a blocking pass. Flag security and supply-chain problems before any style or quality concern, because a single unvalidated input or a weak random source can open a critical hole.

Name the vulnerability class when you report (SQL injection, path traversal, weak randomness, and so on), explain the attack path and realistic impact, and give a safe alternative. Trace the data from where it enters to where it is used before you call something exploitable.

## Severity for security findings

| Level | Meaning |
| --- | --- |
| Critical | Remote code execution, full data breach, credential theft. Fix immediately. |
| High | Auth bypass, significant data exposure, broken crypto. Fix before merge. |
| Medium | Limited exposure, session weakness, defense weakening. Fix soon. |
| Low | Minor info disclosure or a best-practice deviation. Fix opportunistically. |

## Injection

- **SQL.** String-built queries with user input. Require parameterized queries or a query builder that parameterizes. Concatenation or `fmt.Sprintf` into SQL is the tell.
- **Command.** User input passed to `exec.Command` through a shell, or as an argument that can smuggle flags. Avoid the shell, validate against an allowlist.
- **Path traversal.** A filename or path from the user joined onto a base directory without cleaning. `../` escapes the base. Clean the path and confirm it stays inside the intended root.
- **Output injection.** User data written into HTML, logs, or headers without escaping. Use the context-aware escaping (`html/template`, not `text/template`, for HTML).

## Cryptography and secrets

- **Weak randomness for security.** `math/rand` for tokens, keys, or IDs. Security-sensitive randomness comes from `crypto/rand`.
- **Weak or misused primitives.** MD5 or SHA1 for anything security-bearing, ECB mode, a reused nonce or IV, passwords hashed with a plain digest instead of bcrypt, scrypt, or argon2.
- **Hardcoded secrets.** Keys, passwords, or tokens in source or committed config. Secrets come from the environment or a secret manager.
- **Secrets in logs or errors.** A credential, token, or full request body written to a log line or wrapped into a returned error.

## Input, auth, and web

- **Missing input validation** at the trust boundary: length, range, format, and type. Validate on the server, never trust the client.
- **Broken auth or access control.** A handler that checks authentication but not whether this user may touch this resource. Look for missing ownership checks on IDs from the request.
- **Missing security headers, insecure cookies.** Session cookies without `Secure`, `HttpOnly`, and a sane `SameSite`.
- **SSRF.** A URL from the user fetched server-side without an allowlist.
- **TLS turned off.** `InsecureSkipVerify: true` or a custom config that skips verification outside of a clearly justified test.

## Dependencies

- **New imports.** Every added dependency is a review item. Check that it is maintained, widely used, and appropriate. Question a heavy dependency added for something small.
- **Known vulnerabilities.** Run `govulncheck ./...` against the change. A dependency with an unpatched CVE on a reachable path is blocking.
- **`replace` directives** pointing at a fork or a local path, and version downgrades. Confirm they are intentional and explained.
- **go.sum integrity.** A change to `go.mod` with no matching `go.sum` update, or checksum mismatches.
