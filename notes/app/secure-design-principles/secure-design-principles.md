# Secure Design Principles

## Quick Links

**Jump to a section on this page:**

- [1. OWASP Security Principles](#1-owasp-security-principles)
- [2. Security Across the SDLC](#2-security-across-the-sdlc)
- [3. Key Terminology](#3-key-terminology)

**Related:** [Security Concepts](../../foundations/security-concepts/README.md), [Risk Management, Frameworks & Operations](../../foundations/security-concepts/risk-and-controls.md)

---

Core architectural principles and SDLC practices for building secure software (synthesized from OWASP guidance and Google Cybersecurity Certificate Domains 3 & 8).

## 1. OWASP Security Principles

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

## 2. Security Across the SDLC

| Phase | Security Activity |
| --- | --- |
| **Design** | Threat modeling and secure design review |
| **Development & Testing** | Secure coding, code review, SAST, unit/integration security tests |
| **Deployment & Operations** | Hardened defaults, secrets management, logging, monitoring, periodic audits |

## 3. Key Terminology

- **Attack surface:** All exposed entry points an attacker could interact with or exploit.
- **Attack vector:** The path or mechanism used to reach and exploit a weakness.
