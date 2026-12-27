# Secure Design Principles

Core architectural principles and SDLC practices for building secure software (synthesized from OWASP guidance and Google Cybersecurity Certificate Domains 3 & 8).

## OWASP Security Principles

| Principle | Meaning |
| --- | --- |
| **Minimize Attack Surface** | Reduce unnecessary endpoints, features, and exposed inputs. |
| **Least Privilege** | Grant users, services, and tokens only the minimal access required. |
| **Defense in Depth** | Layer independent controls so one failure does not expose the system. |
| **Separation of Duties** | Split critical approvals and responsibilities across roles/systems. |
| **Keep Security Simple** | Avoid overly complex custom mechanisms that hide flaws. |
| **Fix Security Issues Correctly** | Fix root causes, not symptoms, and verify the fix with tests. |
| **Establish Secure Defaults** | Default configurations should be locked down (opt-in to weaker settings). |
| **Fail Securely** | On errors or missing state, deny access / fail closed instead of allowing. |
| **Don't Trust Services** | Verify data and responses from third-party APIs and internal dependencies. |
| **Avoid Security by Obscurity** | Never rely on hidden URLs, headers, or secrecy as a primary defense. |

## Security Across the SDLC

| Phase | Security Activity |
| --- | --- |
| **Design** | Threat modeling and secure design review |
| **Development & Testing** | Secure coding, code review, SAST, unit/integration security tests |
| **Deployment & Operations** | Hardened defaults, secrets management, logging, monitoring, periodic audits |

## Key Terminology

- **Attack surface:** All exposed entry points an attacker could interact with or exploit.
- **Attack vector:** The path or mechanism used to reach and exploit a weakness.

## Related Notes

- [Security Concepts](../../00-security-foundations/security-concepts/README.md)
- [Risk Management, Frameworks & Operations](../../00-security-foundations/security-concepts/risk-and-controls.md)
