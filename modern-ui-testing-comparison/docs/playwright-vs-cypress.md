# Playwright vs Cypress

This comparison is practical, balanced, and focused on what matters in production teams.

## Quick comparison table

| Area | Playwright | Cypress | Selenium (reference) | Other tools (brief) |
|---|---|---|---|---|
| Browser model | Real browser automation with multi-browser support | In-browser runner with strong DX, historically Chromium-centric | WebDriver standard across many browsers/grids | WebdriverIO wraps WebDriver well; TestCafe simple DX but smaller ecosystem |
| Waiting model | Auto-wait + explicit locator APIs | Command queue with retry-ability | Explicit waits required, easy to misuse | Depends on framework abstraction quality |
| CI behavior | Good parallel/sharding support, rich artifacts | Solid CI support, plugin ecosystem, often frontend-centric | Mature CI/grid patterns, can be heavier | Varies by tool maturity and team expertise |
| Debugging | Trace viewer, screenshots, video, network hooks | Interactive runner, time-travel-like command logs | Requires additional tooling setup | Mixed |
| Component testing | Available and improving | Strong component testing workflows in FE teams | Usually external setup/framework-specific | Framework dependent |
| Flake resistance | Strong if locators/fixtures are disciplined | Strong for app-centric workflows, can still suffer with async misuse | Highly dependent on framework discipline | Mixed |
| Ergonomics | Modern API, TypeScript-first feel | Very approachable for frontend devs | Verbose unless wrapped well | Mixed |

## Locator strategy impact

- Playwright encourages role/label/test-id locators with strict APIs.
- Cypress supports good selectors too, but teams often drift into brittle CSS selectors if standards are weak.
- Selenium can be very stable with disciplined page objects and test-id strategy, but reliability depends heavily on framework governance.

## Debugging and failure analysis

- Playwright gives strong artifact-driven debugging (trace, screenshot, video).
- Cypress gives excellent local developer feedback in the interactive runner.
- Selenium debugging quality varies with framework instrumentation; enterprise teams often need custom diagnostics.

## CI and scale behavior

- Playwright generally scales well for multi-browser and parallel runs.
- Cypress scales well too, especially when teams invest in run splitting and cloud/parallel services.
- Selenium remains strong for legacy grids and broad browser/device matrixes, but maintenance overhead is higher.

## Short TypeScript examples

### Playwright locator and assertion

```ts
import { test, expect } from "@playwright/test";

test("checkout shows confirmation", async ({ page }) => {
  await page.goto("/checkout");
  await page.getByRole("button", { name: "Place order" }).click();
  await expect(page.getByTestId("order-status")).toHaveText("Confirmed");
});
```

### Cypress locator and assertion

```ts
describe("checkout", () => {
  it("shows confirmation", () => {
    cy.visit("/checkout");
    cy.contains("button", "Place order").click();
    cy.get("[data-testid='order-status']").should("have.text", "Confirmed");
  });
});
```

## When each is the better choice

Choose Playwright when:
- cross-browser confidence is required
- CI artifacts and trace-based debugging are priorities
- team wants strong TypeScript-first API and modern test runner ergonomics

Choose Cypress when:
- frontend engineers own most test creation
- component testing and local debug loop speed are top priorities
- browser matrix requirements are narrower and acceptable

Choose Selenium/WebDriver when:
- organization already has deep grid investment
- legacy compatibility constraints dominate
- multiple existing test assets are too expensive to replace immediately
