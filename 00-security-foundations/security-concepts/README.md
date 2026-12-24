# Security Concepts

Foundational cybersecurity concepts, data classification, threat categories, and compliance standards (from Google Cybersecurity Certificate notes).

## CIA Triad

| Principle | Meaning | Examples |
| --- | --- | --- |
| **Confidentiality** | Only authorized users access data | Access controls, permissions, authentication |
| **Integrity** | Data stays accurate, authentic, and unmodified | Cryptography, hashing, digital signatures |
| **Availability** | Authorized users can access data when needed | Backups, redundancy, disaster recovery |

## Core Terminology

- **Asset:** Anything of value to an organization (data, apps, databases, servers, IP).
- **Security controls:** Safeguards designed to reduce specific risks (firewalls, MFA, access controls, encryption).
- **Security posture:** Overall ability to defend critical assets and adapt to change.
- **Compliance:** Following laws, regulations, standards, and internal policies.
- **Encoding vs. Encryption:** Encoding uses a public algorithm for compatibility, not security. Encryption converts plaintext to ciphertext for confidentiality.

## PII vs. SPII

| Aspect | PII (Personally Identifiable Information) | SPII (Sensitive PII) |
| --- | --- | --- |
| **Definition** | Info that can identify an individual | Higher-risk subset requiring stricter protection |
| **Examples** | Full name, DOB, address, phone, email, IP | SSN, medical records, financial info, biometrics |
| **Protection** | Per org policy and regulation | Encryption, strict access controls, monitoring |

## Threat Actors & Attack Categories

- **Threat actors:** APT (well-resourced, long-term, stealthy), Insider threat (misused authorized access), Hacktivist (politically motivated).
- **Common categories:** Password attacks (brute force, dictionary, rainbow table), social engineering / phishing (BEC, spear phishing, whaling, vishing, smishing), malware (virus, worm, ransomware, spyware), physical attacks, adversarial AI, supply chain attacks, cryptographic attacks.

## Frameworks & Compliance Overview

| Standard / Law | Focus |
| --- | --- |
| **NIST CSF** | Voluntary risk-management framework |
| **NIST RMF** | Structured risk-management lifecycle |
| **CIS Controls** | Prioritized practical security controls |
| **ISO/IEC 27001** | Information Security Management System (ISMS) |
| **GDPR** | EU personal data protection (72-hour breach notification) |
| **PCI DSS** | Payment card data security |
| **HIPAA** | Protected health information (PHI) |
| **SOC 1 / SOC 2** | Access controls and auditing (CIA + privacy) |

## Topic Notes

- [Risk Management, Frameworks & Operations](risk-and-controls.md) — CISSP 8 domains, threats/risks/vulns, NIST RMF & CSF 2.0, audits, SIEM, playbooks, and SOAR.

## Related Notes

- [Secure Design Principles](../../05-secure-engineering/secure-design-principles/README.md) — OWASP design principles and SDLC security activities.
