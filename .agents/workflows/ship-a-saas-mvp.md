---
description: End-to-end workflow to scope, build, test, and ship a SaaS MVP quickly.
---

# Workflow: Ship a SaaS MVP

Build and ship a minimal but production-minded SaaS product.

**Related bundles:** `Essentials`, `Full-Stack Developer`, `QA & Testing`, `DevOps & Cloud`

## Prerequisites

- Local repository and runtime configured.
- Clear user problem and MVP scope.
- Basic deployment target selected.

## Steps

### 1. Plan the scope
- **Goal:** Define MVP boundaries and acceptance criteria.
- **Skills:** `@brainstorming`, `@concise-planning`, `@writing-plans`
- **Prompt example:** `Use @concise-planning to define milestones and acceptance criteria for my SaaS MVP.`

### 2. Build backend and API
- **Goal:** Implement core entities, APIs, and auth baseline.
- **Skills:** `@backend-dev-guidelines`, `@api-patterns`, `@database-design`
- **Prompt example:** `Use @backend-dev-guidelines to create APIs and services for the billing domain.`

### 3. Build frontend
- **Goal:** Ship core user flow with clear UX states.
- **Skills:** `@frontend-developer`, `@react-patterns`, `@frontend-design`
- **Prompt example:** `Use @frontend-developer to implement onboarding, the empty state, and the initial dashboard.`

### 4. Test and validate
- **Goal:** Cover critical user journeys before release.
- **Skills:** `@test-driven-development`, `@browser-automation`, `@go-playwright` (optional, Go stack)
- **Prompt example:** `Use @browser-automation to create E2E tests for the signup and checkout flows.`
- **Go note:** If the QA project and tooling are in Go, prefer `@go-playwright`.

### 5. Ship safely
- **Goal:** Release with observability and rollback plan.
- **Skills:** `@deployment-procedures`, `@observability-engineer`
- **Prompt example:** `Use @deployment-procedures for a release checklist with rollback steps.`
