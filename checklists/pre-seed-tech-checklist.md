# Pre-Seed Tech Checklist

Minimum viable technical foundation for fintech startups. Focus on speed to market while avoiding costly mistakes.

---

## Code & Version Control

- [ ] Git repository with clear branching strategy (trunk-based or GitFlow)
- [ ] README with setup instructions that actually work
- [ ] `.gitignore` configured (no secrets, no node_modules)
- [ ] Commit messages follow a convention (Conventional Commits recommended)

## Security Basics

- [ ] No secrets in code (use environment variables)
- [ ] Secrets management solution in place (Vault, AWS Secrets Manager, or even .env with proper gitignore)
- [ ] HTTPS everywhere (no exceptions)
- [ ] Authentication implemented (don't roll your own crypto)
- [ ] Input validation on all user inputs
- [ ] SQL injection prevention (parameterized queries or ORM)
- [ ] Dependency scanning enabled (Dependabot, Snyk)

## Infrastructure

- [ ] Cloud provider selected (AWS/GCP/Azure)
- [ ] Infrastructure as Code started (Terraform, Pulumi, or CDK)
- [ ] Separate environments: at minimum `dev` and `prod`
- [ ] Database backups automated and tested
- [ ] Basic monitoring in place (uptime checks at minimum)

## CI/CD

- [ ] Automated tests run on every PR
- [ ] Deployment pipeline exists (even if simple)
- [ ] Rollback procedure documented and tested

## Documentation

- [ ] API documentation (OpenAPI/Swagger if applicable)
- [ ] Architecture diagram (one page, keep it simple)
- [ ] Onboarding doc for new developers

## Fintech-Specific

- [ ] Data residency requirements identified (where can data live?)
- [ ] PII handling policy defined
- [ ] Audit logging for sensitive operations
- [ ] Know your regulatory path (what licenses will you need?)

---

## Red Flags at This Stage

- Monolithic codebase with no tests
- Shared database credentials
- Manual deployments via FTP/SSH
- No error tracking or monitoring
- "We'll add security later"

---

## What Can Wait

- Microservices architecture (monolith is fine)
- Kubernetes (managed services are fine)
- Multi-region deployment
- Comprehensive observability stack
- Full SOC 2 compliance

---

**Next:** [Seed Stage Readiness](./seed-stage-readiness.md)
