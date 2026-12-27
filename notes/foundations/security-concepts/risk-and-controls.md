# Risk Management, Frameworks & Operations

**Parent:** [Security Concepts](README.md)

## Threats, Risks & Vulnerabilities

| Term | Definition | Example |
| --- | --- | --- |
| **Threat** | Event that can negatively impact assets | Phishing, social engineering, ransomware |
| **Risk** | Likelihood and impact of a threat exploiting a weakness | No backups → unrecoverable data |
| **Vulnerability** | Weakness a threat can exploit | Unpatched software, weak passwords |

A risk exists only when **both** a threat and a vulnerability are present.

### Risk Response Strategies

- **Acceptance** — accept the risk to preserve business continuity.
- **Avoidance** — eliminate the risk entirely.
- **Transference** — shift risk management/impact to a third party.
- **Mitigation** — reduce likelihood or impact with controls.

## Security Frameworks vs. Controls

| Aspect | Frameworks | Controls |
| --- | --- | --- |
| **Purpose** | Strategy and guidelines | Specific safeguards |
| **Question** | "What should we do?" | "How do we do it?" |
| **Examples** | NIST CSF, ISO 27001, CIS Controls | Encryption, MFA, firewalls, RBAC |

Control types: **Physical** (locks, badges), **Technical** (MFA, firewalls, IDS), **Administrative** (policies, separation of duties).

## NIST CSF 2.0

| Function | Core Question |
| --- | --- |
| **Govern** | How do we manage cybersecurity strategy and policy? |
| **Identify** | What assets and risks do we have? |
| **Protect** | How do we secure them? |
| **Detect** | How do we know something happened? |
| **Respond** | How do we contain and investigate? |
| **Recover** | How do we restore normal operations? |

## NIST Risk Management Framework (RMF)

1. **Prepare** → 2. **Categorize** → 3. **Select** → 4. **Implement** → 5. **Assess** → 6. **Authorize** → 7. **Monitor**

## CISSP 8 Domains (Summary)

1. Security & Risk Management
2. Asset Security
3. Security Architecture & Engineering *(least privilege, defense in depth, fail securely, zero trust)*
4. Communication & Network Security
5. Identity & Access Management *(identification, authentication, authorization, accountability)*
6. Security Assessment & Testing
7. Security Operations *(incident response, forensics, SIEM)*
8. Software Development Security *(security across SDLC phases)*

## Logging, SIEM, Playbooks & SOAR

- **Logs:** Raw system/network/server event records.
- **SIEM:** Centralizes, correlates, monitors, and alerts on logs (e.g., Splunk, Google Chronicle / SecOps).
- **IOC (Indicator of Compromise):** Evidence of compromise (malicious IP, domain, file hash).
- **Playbook:** Repeatable incident-response manual (**Preparation → Detection & Analysis → Containment → Eradication & Recovery → Post-Incident Activity → Coordination**).
- **SOAR:** Automates repetitive response actions triggered by alerts (e.g., auto-locking accounts on repeated failed logins).

## References

- [NIST Cybersecurity Risks](https://www.nist.gov/itl/smallbusinesscyber/cybersecurity-basics/cybersecurity-risks)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [NIST National Vulnerability Database](https://nvd.nist.gov/vuln)
- [CISA Known Exploited Vulnerabilities](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)
