# Locator Strategy Cheat Sheet

Locators drive both reliability and maintainability. A strong strategy prevents most UI test flake.

## Preferred order

1. Accessible role + name
2. Label text
3. Stable test IDs
4. Stable semantic attributes
5. CSS/XPath only as last resort

## Good patterns

- agree a `data-testid` policy with frontend teams
- keep selectors private inside page/component abstractions
- assert user-visible outcomes, not implementation details

## Anti-patterns

- long CSS chains tied to layout
- nth-child selectors without stability contract
- reusing stale element handles across navigation transitions

## Playwright example (TypeScript)

```ts
await page.getByRole("textbox", { name: "Email" }).fill("user@example.test");
await page.getByRole("button", { name: "Sign in" }).click();
await expect(page.getByTestId("welcome-banner")).toContainText("Welcome");
```

## Cypress example (TypeScript)

```ts
cy.findByRole("textbox", { name: /email/i }).type("user@example.test");
cy.findByRole("button", { name: /sign in/i }).click();
cy.get("[data-testid='welcome-banner']").should("contain", "Welcome");
```

## Selenium notes

Selenium stability depends on explicit selector governance. With page object discipline and stable test IDs, Selenium can be robust. Without governance, locator drift becomes a chronic source of flaky tests.

## Other tools notes

- WebdriverIO: similar locator concerns as Selenium with improved wrapper ergonomics.
- TestCafe: selector API is approachable but still needs clear selector conventions.
