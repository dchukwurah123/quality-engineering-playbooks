# Postman CLI and Newman Guide

This guide explains practical usage of Postman assets and when to choose Postman vs coded API tests.

## When to use Postman

Use Postman/Newman when you need:
- fast onboarding for endpoint exploration
- shared examples across QE/dev/PM stakeholders
- quick smoke checks with environment-driven execution

## When to use coded API tests

Use coded tests when you need:
- deeper logic reuse and complex test fixtures
- tighter integration with application code or SDKs
- stronger maintainability at large suite scale
- advanced assertions and custom reporting pipelines

## Practical decision rule

- start with Postman for rapid validation and team alignment
- move stable, high-value flows into coded tests for long-term maintainability
- keep a small Postman smoke collection for operational diagnostics

## Running with Newman

Example command:

```bash
newman run postman/sample-collection.json \
  --environment postman/sample-environment.json \
  --reporters cli,junit \
  --reporter-junit-export test-results/newman.xml
```

## What this starter pack demonstrates

- chained requests: auth token -> create resource -> read history
- environment variables for `baseUrl`, credentials, and IDs
- pre-request scripts setting correlation IDs
- test scripts validating status, payload shape, and business expectations

## CI integration tips

- run a slim smoke subset in PR checks
- upload Newman JUnit report as artifact
- keep environment files generic and non-secret
- inject secrets via CI variables, not committed JSON files
