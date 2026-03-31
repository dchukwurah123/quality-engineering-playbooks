# Automation Design Principles

Automation architecture should make it easy to add tests correctly and hard to add brittle tests.

## Why this matters

Framework design determines long-term maintainability more than any individual test. Without clear design principles, teams accumulate duplicated setup logic, fragile selectors, and unclear abstractions that slow delivery and increase flake.

## Good pattern

Design automation as a set of reusable capabilities: environment control, data setup, interaction APIs, assertions, and reporting. Keep tests readable and intention-focused by moving low-level mechanics into well-scoped helper layers.

Apply these principles consistently:
- single responsibility per abstraction
- deterministic setup and teardown
- explicit waiting and synchronization policies
- observable failures with actionable diagnostics

## Anti-pattern

Monolithic utility classes that mix data setup, UI actions, assertions, and retries. This hides ownership and makes failures hard to debug. Another anti-pattern is framework-level magic (implicit retries, hidden sleeps, automatic state mutation) that masks true system behavior.

## Practical examples

### Java/Selenium-style framework

Use layered architecture:
1. driver/session management
2. page or component abstractions
3. domain workflows
4. test scenarios

Keep assertions in test or domain layers, not in low-level page methods.

### Playwright

Use fixtures for scoped dependencies (auth context, API client, test data hooks). Encapsulate repeated user interactions as domain actions instead of selector-heavy test steps.

### API testing

Separate HTTP client concerns (auth, retries, serialization) from business workflow assertions. Use typed request builders and response validators so failures show business intent, not raw transport details.

### CI

Run framework health checks as a dedicated pipeline step (dependency integrity, environment readiness, and smoke diagnostics). Fail fast when the framework is unhealthy to avoid misattributing infrastructure failures to product defects.

## When to automate vs when not to automate

Automate when behavior is stable enough to support reusable abstractions and repeated validation. Choose layers that maximize signal with minimum execution cost.

Do not automate unstable interfaces prematurely. If an area is still in rapid redesign, prefer lightweight manual checks and contract alignment before investing in framework abstractions.
