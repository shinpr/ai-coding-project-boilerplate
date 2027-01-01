---
name: integration-e2e-testing
description: Selects and designs the smallest integration/E2E test set that proves accepted behavior at an observable boundary. Use when writing or reviewing E2E or integration tests.
---

# Integration Test & E2E Test Design/Implementation Rules

## References

- **[references/e2e-design.md](references/e2e-design.md)** - E2E test design principles with Playwright (candidate properties, selection criteria, candidate record)
- **[references/e2e-environment-prerequisites.md](references/e2e-environment-prerequisites.md)** - service-integration-e2e environment prerequisites (seed data, auth fixtures, environment checklist); fixture-e2e requires no live service or real database

## Test Types and Selection

| Test Type | Purpose | Scope | External Deps | File Format | Implementation Timing |
|-----------|---------|-------|---------------|-------------|----------------------|
| Integration | Verify component interactions in-process | Partial system integration (in-process modules; for UI components, RTL+MSW for React/TS) | Mocked or in-process | `*.int.test.ts` | Created alongside implementation |
| fixture-e2e | Verify browser behavior with deterministic fixtures | Full UI flow with mocked backend / fixture-driven state | Mocked / fixture only — no live services | `*.fixture-e2e.test.ts` | Created alongside the UI feature |
| service-integration-e2e | Verify a contract that only a running stack can expose | Full system across services | Live local services or service-level stubs | `*.service-e2e.test.ts` | Executed after the required services exist |

**Lane selection (E2E only)**:
- Choose **fixture-e2e** when the failure requires a real browser but deterministic fixtures can stand in for the backend
- Select **service-integration-e2e** when the proof obligation is real cross-service behavior such as data persistence, transactional consistency, or an external service contract

Verify every changed behavior. Retain regression tests when required or when detecting a specific failure warrants the upkeep. Use a one-time check otherwise. Any or all lanes may be empty.

## Behavior-First Principle

### Candidate Evidence

An integration/E2E candidate states:

- an observable result at the boundary named by the accepted behavior
- a material failure that crosses the components exercised by the selected lane
- an automated harness or controlled environment capable of reproducing that failure

Record any setup still needed for execution in the proof obligation. A planned environment is not evidence of coverage.

### Candidate Routing

- Keep business-logic accuracy, data integrity, user-visible behavior, and observable error handling in the integration/E2E pool when they require those boundaries
- Route performance and layout-only claims to performance and visual checks respectively
- Represent external contracts with service-level stubs or a controlled local service when that contract is the proof target

## Skeleton Specification

### Required Skeleton Format

A committed file matching the project's test include pattern must remain valid to its runner. Use the detected framework's smallest pending suite (`describe` plus `it.todo`, or its equivalent), with only the test-framework import and the required comments. The implementing task replaces its assigned pending cases and adds application imports, assertions, fixtures, and mock setup alongside implementation.

Include these annotations on each pending case.

```typescript
// AC: "[Acceptance criteria original text]"
// Behavior: [Trigger] -> [Process] -> [Observable Result]
// @lane: integration | fixture-e2e | service-integration-e2e
// @dependency: none | [component names] | full-ui (mocked backend) | full-system
// @real-dependency: [component name] (optional, when Test Boundaries specify non-mock setup)
// Primary failure mode: [specific regression that must make the implemented test fail]
// Proof obligation: [boundary and observable state the implemented test must assert]
// Verification items: [observations that establish the obligation]
```

**`@lane` selection rule**:
- `integration` — Component interaction in-process, no browser (e.g., RTL+MSW for React/TS, in-process module/handler integration in any language)
- `fixture-e2e` — Browser-level UI verification with mocked backend / fixture-driven state. `@dependency` is typically `full-ui (mocked backend)`
- `service-integration-e2e` — Browser-level or end-to-end verification against running local services or stubs. `@dependency` is `full-system`

### Property Annotations

Use `// Property:` for the invariant. Include the input domain only if generating inputs.

## Test Set Selection

1. Read the accepted behavior and each recorded proof obligation from the governing artifact or task.
2. For each obligation, name the material failure that must make a test fail and the observable state that exposes it.
3. Assess existing and proposed assertions together at the required boundary. Adapt existing tests that miss the failure or reject permitted results.
4. Assign the obligation to the narrowest sufficient lane:
   - unit/component only when necessary integration and E2E cases together leave a material gap or moving cases lowers total cost
   - integration for in-process component contracts
   - fixture-e2e for browser behavior whose backend may be deterministic
   - service-integration-e2e for persistence, transactions, messages, or external contracts whose failure is exposed only through that running boundary
5. Merge obligations when one scenario proves them while preserving a clear assertion-to-failure mapping. Keep distinct setup and failure modes in separate scenarios.
6. Emit only the integration/E2E skeletons still needed. Record the accepted behavior, primary failure, proof obligation, selected lane, and mock boundary in each.

Select from accepted behavior and repository proof boundaries; product analytics and numerical value estimates are unnecessary. Escalate when the accepted behavior or required contract remains unresolved after consulting governing sources and repository evidence.

## Implementation Rules

### Property-Based Test Implementation

A Property states what must hold, not which lane or tool to use. Honor explicit method requirements. Otherwise reuse examples where sufficient and generate inputs when that finds material failures more effectively. Check known counterexamples on every run.

### Behavior Verification Implementation

Assert the state, output or effect the consumer relies on. A return value or mock argument suffices only if that is the contract. Cover the required observations together; assert intermediate steps only when independently required.

### Integration Test Mock Boundaries

Take the first row that matches the claim under review:

| Condition | Boundary to use |
|---|---|
| The external adapter, query, migration, or service contract itself is under test | The real boundary, or a service-level stub in the `service-integration-e2e` lane — a mock cannot prove the contract it stands in for |
| External API or network call not under test | Mock |
| Component interaction under test | Real in-process components |
| The call itself is what the test verifies (e.g., log output) | A verifiable mock (`vi.fn()`) |
| Neither the call nor its target is under test | Real, or ignore |

### E2E Test Execution Conditions

**fixture-e2e**:
- Execute alongside the UI feature implementation phase
- Use mocked backend / fixture-driven state (`@dependency: full-ui (mocked backend)`)
- Run in CI with the deterministic fixture setup

**service-integration-e2e**:
- Execute in the earliest phase where the components under verification exist and the services it exercises are running
- Exercise components under verification through real local services or service-level stubs (`@dependency: full-system`)

## Review Criteria

### Skeleton and Implementation Consistency

| Check | Failure Condition |
|-------|-------------------|
| Property Verification | An invariant or an explicitly required method is missing |
| Behavior Verification | Assertions miss a required observation or reject a permitted result |
| Mock Boundary | Internal components mocked in integration test |

### Route Parity for Shared Mutations

When multiple routes reach the same mutation — a CLI path and an HTTP handler, a scheduled job and a manual trigger, a batch and a single-item endpoint — compare them along four axes: validation, classification, resource bounds, and the order of read, parse, mutation, and reporting.

Judge differences against requirements, the Design Doc and ADRs, not existing behavior alone. When a route can violate a contract or bypass a material safeguard, reuse or adapt a test that exercises that route and observes the protected state. Add a case only for a remaining gap.
