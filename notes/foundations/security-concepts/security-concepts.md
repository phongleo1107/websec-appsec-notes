# Security Concepts

## Quick Links

**Jump to a section on this page:**

- [1. CIA Triad](#1-cia-triad)
- [2. Core Terminology](#2-core-terminology)
- [3. PII vs. SPII](#3-pii-vs-spii)
- [4. Threat Actors & Attack Categories](#4-threat-actors--attack-categories)
- [5. Frameworks & Compliance Overview](#5-frameworks--compliance-overview)

**Related:** [Risk Management, Frameworks & Operations](risk-and-controls.md), [Secure Design Principles](../../app/secure-design-principles/README.md)

---

Foundational cybersecurity concepts, data classification, threat categories, and compliance standards (from Google Cybersecurity Certificate notes).

## 1. CIA Triad

| Principle | Meaning | Examples |
| --- | --- | --- |
| **Confidentiality** | Only authorized users access data | Access controls, permissions, authentication |
| **Integrity** | Data stays accurate, authentic, and unmodified | Cryptography, hashing, digital signatures |
| **Availability** | Authorized users can access data when needed | Backups, redundancy, disaster recovery |

## 2. Core Terminology

- **Asset:** Anything of value to an organization (data, apps, databases, servers, IP).
- **Security controls:** Safeguards designed to reduce specific risks (firewalls, MFA, access controls, encryption).
- **Security posture:** Overall ability to defend critical assets and adapt to change.
- **Compliance:** Following laws, regulations, standards, and internal policies.
- **Encoding vs. Encryption:** Encoding uses a public algorithm for compatibility, not security. Encryption converts plaintext to ciphertext for confidentiality.

## 3. PII vs. SPII

| Aspect | PII (Personally Identifiable Information) | SPII (Sensitive PII) |
| --- | --- | --- |
| **Definition** | Info that can identify an individual | Higher-risk subset requiring stricter protection |
| **Examples** | Full name, DOB, address, phone, email, IP | SSN, medical records, financial info, biometrics |
| **Protection** | Per org policy and regulation | Encryption, strict access controls, monitoring |

## 4. Threat Actors & Attack Categories

- **Threat actors:** APT (well-resourced, long-term, stealthy), Insider threat (misused authorized access), Hacktivist (politically motivated).
- **Common categories:** Password attacks (brute force, dictionary, rainbow table), social engineering / phishing (BEC, spear phishing, whaling, vishing, smishing), malware (virus, worm, ransomware, spyware), physical attacks, adversarial AI, supply chain attacks, cryptographic attacks.

## 5. Frameworks & Compliance Overview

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
