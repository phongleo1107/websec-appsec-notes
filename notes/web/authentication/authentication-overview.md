# Authentication

## Quick Links

**Jump to a section on this page:**

- [1. Overview](#1-overview)
- [2. Root Cause & Trust Boundary](#2-root-cause--trust-boundary)
- [3. Prevention Principles](#3-prevention-principles)

**Related:** [Password Login Vulnerabilities](password-login-vulnerabilities.md), [Multi-Factor Authentication Vulnerabilities](mfa-vulnerabilities.md)

---

**Domain:** Identity & Access

## 1. Overview

Authentication verifies that a user is **who they claim to be**. Authorization verifies whether an authenticated user is **allowed to perform an action**.

| Concern | Question Answered |
| --- | --- |
| **Authentication** | Who are you? |
| **Authorization** | What are you allowed to touch? |

Authentication relies on three factor categories:

- **Knowledge factors** - something you know (password, security question).
- **Possession factors** - something you have (hardware security key, authenticator device, phone).
- **Inherence factors** - something you are or do (biometrics, behavioral patterns).

## 2. Root Cause & Trust Boundary

Most authentication flaws fall into two engineering failure modes:

1. **Weak credential/brute-force controls** - missing or bypassable rate limiting, predictable usernames, weak password policies, or user enumeration side channels.
2. **Broken state/logic enforcement** - authentication steps that are not bound to a verified server-side session, allowing callers to skip or swap steps.

## 3. Prevention Principles

- Use established password hashing (e.g., Argon2id, bcrypt, scrypt) and constant-time comparison.
- Return uniform error messages and status codes for login, registration, and reset flows.
- Enforce rate limiting across IP, account, and device/session dimensions without relying on client-controlled headers.
- Bind multi-step authentication (MFA, step-up auth) to server-side session state that cannot be spoofed via cookies or parameters.
- Prefer modern protocols (OAuth 2.0 / OIDC with PKCE, WebAuthn/passkeys, TOTP) over custom auth logic or HTTP Basic Auth.
