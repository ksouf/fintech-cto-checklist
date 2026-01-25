# Tech Debt Assessment Checklist

Diagnose the technical health of your codebase and infrastructure.

---

## Code Quality

### Testing
- [ ] What is your test coverage on critical paths? _____%
- [ ] Are tests reliable (not flaky)?
- [ ] Do tests run in CI on every PR?
- [ ] How long does the test suite take? _____ minutes
- [ ] Are there integration/E2E tests for critical flows?

### Code Maintainability
- [ ] Is there a consistent code style (enforced by linting)?
- [ ] Are there functions/files over 500 lines?
- [ ] Is there duplicated code that should be abstracted?
- [ ] Are dependencies up to date? (Check: `npm outdated`, `pip list --outdated`)
- [ ] Are there known security vulnerabilities in dependencies?

### Documentation
- [ ] Is there up-to-date architecture documentation?
- [ ] Are APIs documented?
- [ ] Do complex functions have comments explaining "why"?
- [ ] Is the README accurate and helpful?

---

## Architecture

### Complexity
- [ ] Can you explain the architecture in under 5 minutes?
- [ ] Are there circular dependencies?
- [ ] Is there clear separation of concerns?
- [ ] How many external services/APIs do you depend on? _____

### Database
- [ ] Are there missing indexes on common queries?
- [ ] Are there N+1 query problems?
- [ ] Is the schema normalized appropriately?
- [ ] Are there orphaned tables or columns?
- [ ] When was the last time someone reviewed slow queries?

### Scalability Blockers
- [ ] Are there synchronous operations that should be async?
- [ ] Is there hardcoded configuration that should be dynamic?
- [ ] Are there single points of failure?
- [ ] Can you scale horizontally without code changes?

---

## Infrastructure

### Deployment
- [ ] How long does a deployment take? _____ minutes
- [ ] Can you deploy with one command/click?
- [ ] Can you rollback in under 5 minutes?
- [ ] Is infrastructure defined as code?
- [ ] Are there manual steps in deployment?

### Reliability
- [ ] What's your uptime over the last 90 days? _____%
- [ ] Do you have health checks and auto-recovery?
- [ ] Are logs centralized and searchable?
- [ ] Do you have alerting for critical failures?
- [ ] When did you last test disaster recovery?

### Security
- [ ] When was the last security audit/pentest?
- [ ] Are secrets rotated regularly?
- [ ] Is there unused infrastructure still running?
- [ ] Are access permissions reviewed regularly?

---

## Delivery Speed

### DORA Metrics
- [ ] Deployment frequency: _____
- [ ] Lead time for changes: _____
- [ ] Change failure rate: _____%
- [ ] Mean time to recovery: _____

### Developer Experience
- [ ] How long to set up a dev environment? _____ hours
- [ ] How long to run tests locally? _____ minutes
- [ ] Are there recurring developer complaints about the codebase?
- [ ] How long for a typical PR to merge? _____ days

---

## Scoring

Rate each area 1-5:

| Area | Score (1-5) | Notes |
|------|-------------|-------|
| Testing | | |
| Code Maintainability | | |
| Documentation | | |
| Architecture Complexity | | |
| Database Health | | |
| Scalability | | |
| Deployment | | |
| Reliability | | |
| Security | | |
| Developer Experience | | |

**Total: _____ / 50**

### Interpretation

- **40-50:** Healthy. Focus on continuous improvement.
- **30-39:** Some debt. Prioritize high-impact items.
- **20-29:** Significant debt. Allocate dedicated capacity.
- **< 20:** Critical. Consider a focused remediation sprint.

---

## Prioritization Matrix

| Impact | Effort Low | Effort High |
|--------|------------|-------------|
| **High** | Do First | Plan & Schedule |
| **Low** | Quick Wins | Don't Do (Yet) |

---

## Common High-Impact Fixes

1. **Add CI/CD** — Multiplies all future improvements
2. **Fix slow tests** — Speeds up every PR
3. **Add monitoring/alerting** — Catch issues before users do
4. **Document architecture** — Reduces onboarding time
5. **Update dependencies** — Addresses security and enables new features
6. **Add database indexes** — Often 10x query improvements
