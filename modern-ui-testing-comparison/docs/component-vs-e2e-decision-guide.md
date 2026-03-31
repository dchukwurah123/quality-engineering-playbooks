# Component vs E2E Decision Guide

Use component and E2E tests as complementary layers, not competitors.

## Decision framework

Choose **component tests** when:
- logic is UI-heavy but locally testable
- fast feedback is needed in PR loops
- dependencies can be mocked without losing confidence

Choose **E2E tests** when:
- cross-system integration risk is high
- critical user journeys need production-like validation
- auth/session/navigation behavior must be validated end-to-end

## Tool perspective

- Cypress is strong in frontend component testing workflows.
- Playwright supports component testing and is often chosen when teams want one tool for component + E2E.
- Selenium is usually used for E2E, with component coverage handled by framework-specific test libraries.

## Recommended mix

- high volume: component + API tests
- focused E2E smoke for release-critical paths
- full E2E regression on schedule based on risk

## TypeScript examples

### Component test style idea (generic)

```ts
it("disables submit when form is invalid", async () => {
  render(<CheckoutForm />);
  expect(screen.getByRole("button", { name: /submit/i })).toBeDisabled();
});
```

### E2E style idea

```ts
test("user can submit valid checkout", async ({ page }) => {
  await page.goto("/checkout");
  await page.getByLabel("Card number").fill("4242 4242 4242 4242");
  await page.getByRole("button", { name: "Submit" }).click();
  await expect(page.getByText("Order confirmed")).toBeVisible();
});
```

## Interview-credible takeaway

A mature stack does not maximize E2E count. It maximizes confidence-per-minute by pushing most checks down to component/API layers and reserving E2E for high-value integration risk.
