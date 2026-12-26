# Security checklist

## Injection

- Untrusted input reaching a SQL, shell, template, or HTML interpreter.
- Untrusted input reaching a filesystem path (path traversal).

## Authentication and authorization

- Every new or changed entry point checks who may call it before acting.
- Object-level and tenant authorization (IDOR): verify the caller owns or is
  permitted to access the specific resource, not just the endpoint.
- Client-trusted identity or privilege: reading `userId`, role, tenant, or
  pricing from the request body or headers instead of the verified session or
  server state.

## Data exposure

- Secrets, tokens, or personal data in logs, error messages, responses, or
  client-side code.
- Hard-coded credentials: secrets committed in code or config.

## Unsafe input handling

- Unsafe deserialization.
- Dynamic evaluation of untrusted input.
- Mass assignment or prototype pollution (spreading untrusted fields directly
  into objects or database writes).

## Resource exhaustion

- Input-driven DoS: catastrophic backtracking regexes (ReDoS), unbounded request
  body/file sizes, or attacker-controlled loop/allocation counts.

## Requests and redirects

- Server-side request forgery and open redirects from user-supplied URLs.

## Sessions, cookies, and crypto

- Auth cookies missing `HttpOnly`, `Secure`, or `SameSite`, or
  cookie-authenticated state-changing endpoints missing CSRF protection.
- Skipped webhook or JWT signature verification, or non-constant-time comparison
  (`===`) on secrets or HMACs.
- Non-cryptographic randomness (`Math.random()`) used for tokens, secrets, or
  unguessable IDs.

## Insecure defaults

- Disabled certificate checks.
- Wildcard CORS.
- Permissive file modes.

## Validation

- Validation at each trust boundary.
