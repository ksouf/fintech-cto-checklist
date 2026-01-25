# Regulatory Compliance Basics for Fintech

Overview of key regulations and what they mean technically. This is not legal advice — consult with compliance experts for your specific situation.

---

## PCI DSS (Payment Card Industry Data Security Standard)

**Applies if:** You handle credit/debit card data

### Key Technical Requirements

- [ ] Cardholder data encrypted in transit (TLS 1.2+)
- [ ] Cardholder data encrypted at rest (AES-256)
- [ ] Network segmentation (isolate cardholder data environment)
- [ ] Access logging and monitoring
- [ ] Regular vulnerability scans
- [ ] Penetration testing annually
- [ ] Secure coding practices
- [ ] No storage of CVV/CVC after authorization

### Compliance Levels

| Level | Transactions/Year | Requirements |
|-------|-------------------|--------------|
| 1 | > 6 million | Annual on-site audit |
| 2 | 1-6 million | Annual SAQ, quarterly scans |
| 3 | 20K-1 million | Annual SAQ, quarterly scans |
| 4 | < 20K | Annual SAQ |

### Shortcut

Use a PCI-compliant payment processor (Stripe, Adyen) and never touch card data directly. You inherit their compliance.

---

## GDPR (General Data Protection Regulation)

**Applies if:** You handle EU residents' data

### Key Technical Requirements

- [ ] Data inventory (what data, where, why)
- [ ] Consent management system
- [ ] Right to access (data export)
- [ ] Right to erasure (data deletion)
- [ ] Data portability (machine-readable export)
- [ ] Privacy by design in new features
- [ ] Data breach notification process (72 hours)
- [ ] Data Processing Agreements with vendors
- [ ] Cross-border transfer mechanisms (SCCs)

### Technical Implementations

- Soft delete with scheduled hard delete
- Data export API endpoint
- Consent versioning and audit trail
- Anonymization/pseudonymization for analytics

---

## SOC 2 (Service Organization Control 2)

**Applies if:** You're a B2B SaaS or handle customer data

### Trust Service Criteria

1. **Security** — Protection against unauthorized access
2. **Availability** — System uptime and performance
3. **Processing Integrity** — Accurate and complete processing
4. **Confidentiality** — Protection of confidential information
5. **Privacy** — Personal information handling

### Key Technical Controls

- [ ] Access control (SSO, MFA, RBAC)
- [ ] Change management process
- [ ] Incident response procedures
- [ ] Backup and recovery tested
- [ ] Encryption at rest and in transit
- [ ] Logging and monitoring
- [ ] Vulnerability management
- [ ] Vendor management

### Type I vs Type II

- **Type I:** Point-in-time assessment of controls design
- **Type II:** Assessment of controls effectiveness over 6-12 months

Start with Type I, then pursue Type II.

---

## Regional Regulations

### France (ACPR - Autorité de Contrôle Prudentiel et de Résolution)

- Payment institution or e-money institution license
- Capital requirements
- AML/KYC obligations
- Operational resilience requirements

### Switzerland (FINMA)

- Banking or fintech license
- Strict data residency (Swiss data stays in Switzerland)
- Higher capital requirements
- Annual audits

### UK (FCA)

- Authorization for payment services
- Safeguarding requirements
- Strong Customer Authentication (SCA)
- Consumer duty obligations

---

## AML/KYC Basics

**Anti-Money Laundering / Know Your Customer**

### Technical Requirements

- [ ] Customer identification and verification
- [ ] Transaction monitoring
- [ ] Suspicious activity reporting
- [ ] Sanctions screening (OFAC, EU, UN lists)
- [ ] PEP (Politically Exposed Persons) screening
- [ ] Record retention (5-7 years typically)

### Implementation Options

- Build: Complex, expensive, ongoing maintenance
- Buy: Jumio, Onfido, Sumsub, ComplyAdvantage
- Hybrid: Use vendors for verification, build monitoring

---

## Compliance Roadmap Template

| Phase | Timeline | Focus |
|-------|----------|-------|
| Foundation | Month 1-3 | Security basics, data inventory, policies |
| SOC 2 Type I | Month 4-6 | Controls implementation, audit prep |
| Regulatory Prep | Month 6-9 | License application, additional controls |
| SOC 2 Type II | Month 9-15 | Sustained compliance, audit |
| Ongoing | Continuous | Monitoring, updates, renewals |

---

## Red Flags

- "We'll deal with compliance after we scale"
- No data inventory or flow diagrams
- Shared credentials for production systems
- No audit logging
- Manual processes for sensitive operations
- Third-party vendors with no security assessment
