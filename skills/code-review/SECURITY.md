# Security checklist

## Injection

- Untrusted input reaching a SQL, shell, template, or HTML interpreter.
- Untrusted input reaching a filesystem path (path traversal).

## Authentication and authorization

- Every new or changed entry point checks who may call it, before it acts.

## Data exposure

- Secrets, tokens, or personal data in logs, error messages, responses, or
  client-side code.
- Hard-coded credentials: secrets committed in code or config.

## Unsafe input handling

- Unsafe deserialization.
- Dynamic evaluation of untrusted input.

## Requests and redirects

- Server-side request forgery and open redirects from user-supplied URLs.

## Insecure defaults

- Disabled certificate checks.
- Wildcard CORS.
- Permissive file modes.

## Validation

- Validation at each trust boundary.
