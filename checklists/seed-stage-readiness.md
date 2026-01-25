# Seed Stage Tech Readiness

What technical investors look for when evaluating your fintech at seed stage.

---

## Engineering Team

- [ ] At least one senior engineer who can own architecture decisions
- [ ] Clear ownership areas (who owns what)
- [ ] Code review process in place
- [ ] Pair programming or knowledge sharing practices

## Code Quality

- [ ] Test coverage on critical paths (payments, auth, core business logic)
- [ ] Linting and formatting automated
- [ ] No critical security vulnerabilities in dependencies
- [ ] Technical debt tracked and prioritized

## Architecture

- [ ] Modular design (even within a monolith)
- [ ] Clear separation: API / Business Logic / Data
- [ ] Database schema documented
- [ ] API versioning strategy defined

## Reliability

- [ ] Error tracking in place (Sentry, Bugsnag, etc.)
- [ ] Structured logging
- [ ] Alerting for critical failures
- [ ] Incident response process (even if informal)
- [ ] 99% uptime on core services

## Security & Compliance

- [ ] Penetration test completed (or scheduled)
- [ ] Security policy documented
- [ ] Access controls implemented (principle of least privilege)
- [ ] Data encryption at rest and in transit
- [ ] Compliance roadmap for target regulations

## Scalability Readiness

- [ ] Stateless application design (can scale horizontally)
- [ ] Database can handle 10x current load
- [ ] Caching strategy identified
- [ ] No obvious bottlenecks in critical paths

## Due Diligence Prep

- [ ] Clean git history (no secrets ever committed)
- [ ] Dependency licenses reviewed (no GPL in proprietary code)
- [ ] Third-party vendor list documented
- [ ] Data flow diagram available

---

## What Investors Will Ask

1. "Walk me through your architecture"
2. "How do you handle [security/compliance]?"
3. "What's your deployment frequency?"
4. "How do you handle incidents?"
5. "What's your biggest technical risk?"

**Be honest.** Investors know early-stage startups have debt. They want to see you're aware of it and have a plan.

---

## Red Flags for Investors

- Founder can't explain technical architecture
- No tests on payment/money handling code
- Security "to be implemented later"
- Single point of failure (one person who knows everything)
- No version control or deployment process

---

**Previous:** [Pre-Seed Tech Checklist](./pre-seed-tech-checklist.md)
**Next:** [Series A Readiness](./series-a-readiness.md)
