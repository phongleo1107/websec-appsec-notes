# Authentication

**Domain:** Identity & Access

## Overview

Authentication verifies that a user is **who they claim to be**. Authorization verifies whether an authenticated user is **allowed to perform an action**.

| Concern | Question Answered |
| --- | --- |
| **Authentication** | Who are you? |
| **Authorization** | What are you allowed to touch? |

Authentication relies on three factor categories:

- **Knowledge factors** — something you know (password, security question).
- **Possession factors** — something you have (hardware security key, authenticator device, phone).
- **Inherence factors** — something you are or do (biometrics, behavioral patterns).

## Root Cause & Trust Boundary

Most authentication flaws fall into two engineering failure modes:

1. **Weak credential/brute-force controls** — missing or bypassable rate limiting, predictable usernames, weak password policies, or user enumeration side channels.
2. **Broken state/logic enforcement** — authentication steps that are not bound to a verified server-side session, allowing callers to skip or swap steps.

## Topic Notes

- [Password Login Vulnerabilities](password-login-vulnerabilities.md) — brute-force attacks, username enumeration, lockout/rate-limiting flaws, and HTTP Basic Authentication.
- [Multi-Factor Authentication Vulnerabilities](mfa-vulnerabilities.md) — factor independence, SMS risks, step-skipping, session-binding flaws, and 2FA code brute-forcing.

## Prevention Principles

- Use established password hashing (e.g., Argon2id, bcrypt, scrypt) and constant-time comparison.
- Return uniform error messages and status codes for login, registration, and reset flows.
- Enforce rate limiting across IP, account, and device/session dimensions without relying on client-controlled headers.
- Bind multi-step authentication (MFA, step-up auth) to server-side session state that cannot be spoofed via cookies or parameters.
- Prefer modern protocols (OAuth 2.0 / OIDC with PKCE, WebAuthn/passkeys, TOTP) over custom auth logic or HTTP Basic Auth.

## References

- [PortSwigger Web Security Academy — Authentication](https://portswigger.net/web-security/authentication)
