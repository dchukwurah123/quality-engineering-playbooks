# Auth Testing Checklist

Use this checklist to validate authentication and authorization behavior comprehensively.

## Authentication checks

- valid credentials/token produce expected access
- invalid credentials are rejected consistently
- expired token behavior is explicit and secure
- malformed token handling does not leak internals

## Authorization checks

- role-based access enforced for protected endpoints
- least-privilege behavior verified
- cross-tenant or cross-account access attempts are blocked

## Session/token lifecycle checks

- token refresh flow works and old token behavior is defined
- logout/revocation invalidates access as expected
- clock-skew tolerance is defined and tested

## Example matrix

| Scenario | Expected result |
|---|---|
| valid token + allowed role | 2xx |
| missing token | 401 |
| valid token + disallowed role | 403 |
| expired token | 401 with clear error contract |

## Reusable mini-template

```md
Auth Check

Endpoint:
Auth state:
Role/permission context:
Expected status:
Expected response contract:
```
