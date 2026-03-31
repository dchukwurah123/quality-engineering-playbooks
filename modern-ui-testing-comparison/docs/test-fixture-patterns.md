# Test Fixture Patterns

Fixture quality directly affects speed, isolation, and flaky behavior.

## Fixture goals

- isolate test state
- keep setup deterministic
- minimize cross-test coupling

## Practical patterns

- per-test browser context/session for UI tests
- API-driven setup for deterministic preconditions
- explicit teardown only when needed; prefer disposable data where possible

## Playwright fixture example (TypeScript)

```ts
import { test as base } from "@playwright/test";

type TestFixtures = { authToken: string };
export const test = base.extend<TestFixtures>({
  authToken: async ({ request }, use) => {
    const response = await request.post("/api/auth/token", {
      data: { username: "qe-user", password: "secret" }
    });
    const { access_token } = await response.json();
    await use(access_token);
  }
});
```

## Cypress fixture pattern example (TypeScript)

```ts
beforeEach(() => {
  cy.request("POST", "/api/test/setup", { scenario: "default-user" });
});

afterEach(() => {
  cy.request("POST", "/api/test/cleanup", { scenario: "default-user" });
});
```

## Selenium/TestBench note

Treat fixtures as first-class infrastructure: shared static data and shared sessions are common flake sources. Prefer API-backed data provisioning and isolated sessions.

## Other tool notes

- WebdriverIO benefits from service hooks and dedicated setup utilities.
- Playwright and Cypress both support useful fixture patterns, but discipline around data lifecycle is what prevents contamination.
