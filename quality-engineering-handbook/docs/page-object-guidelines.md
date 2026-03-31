# Page Object Guidelines

Page objects should reduce UI volatility exposure, not hide poor test design.

## Why this matters

UI automation becomes expensive when tests are tightly coupled to page structure. A clear page-object strategy creates stable interfaces for tests while preserving debuggability and intent.

## Good pattern

Model user-visible components and workflows, not raw DOM trees. Keep page objects thin and behavior-oriented:
- expose meaningful actions (`submitOrder`, `applyDiscount`)
- expose state queries tied to user outcomes
- keep selectors private to the page or component abstraction

Prefer component objects for reusable regions (navigation, modal, cart panel) and compose them in pages.

## Anti-pattern

Using page objects as assertion containers or business-rule engines. Another anti-pattern is exposing element handles/selectors directly to tests, which leaks implementation details and reintroduces brittleness.

## Practical examples

### Java/Selenium-style framework

Use page classes for screens and component classes for reusable widgets. Add explicit synchronization inside action methods (for example, wait for spinner gone before continuing) rather than spreading waits across tests.

### Playwright

Use locator-based component wrappers with semantic method names. Keep expectations in tests or domain workflow layers, and let page objects focus on interaction mechanics.

### API testing

Apply the same abstraction idea to API clients: endpoint objects represent capabilities, while tests call high-level actions (`createCustomerAndActivatePlan`) instead of manual request chains.

### CI

Track selector-change incident rate. If page object changes frequently break many tests, treat it as a design smell and refactor abstractions to align with stable user-facing boundaries.

## When to automate vs when not to automate

Automate UI paths where user interaction is core to business value and interface contracts are stable enough to sustain abstraction.

Do not automate highly experimental UI flows until UX and markup settle. In early discovery phases, use exploratory testing and analytics instrumentation to learn before codifying.
