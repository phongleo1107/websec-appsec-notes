# Multi-Factor Authentication Vulnerabilities

## Quick Links

**Jump to a section on this page:**

- [1. Overview](#1-overview)
- [2. Root Cause & Trust Boundary](#2-root-cause--trust-boundary)
- [3. Vulnerable vs. Secure Code](#3-vulnerable-vs-secure-code)
- [4. Detection](#4-detection)
- [5. Exploitation](#5-exploitation)
- [6. Impact](#6-impact)
- [7. Prevention](#7-prevention)
- [8. Verification & Regression Tests](#8-verification--regression-tests)

**Related:** [Authentication](README.md)

---

## 1. Overview

Multi-factor authentication (MFA) requires proving identity with **different** factor types (e.g., knowledge + possession). Even when enabled, MFA fails if the second factor is weak, relies on the same underlying factor, or is not strictly bound to the first-step authenticated session.

Common implementation pitfalls:

- **Pseudo-MFA:** Password + email code both depend on the user's email/knowledge factor.
- **Weak possession channel:** SMS OTP is vulnerable to interception and SIM swapping compared to app-based TOTP or hardware keys (WebAuthn).

## 2. Root Cause & Trust Boundary

```mermaid
flowchart LR
    subgraph Flawed["Flawed: Client-Controlled Binding"]
        A1["Step 1: Password"] --> A2["Cookie: account=victim"]
        A2 --> A3["Step 2: Verify victim 2FA"]
    end

    subgraph Secure["Secure: Server-Side Session Binding"]
        B1["Step 1: Password"] --> B2["Session: pendingMfa.userId"]
        B2 --> B3["Step 2: Verify bound user + Regenerate ID"]
    end
```

- **Missing server-side state gate:** Granting a usable authenticated session after step 1 (password) lets callers navigate directly to protected routes and skip step 2.
- **Client-controlled identity binding:** Reading a cookie or request parameter (e.g., `account=victim`) to decide whose 2FA code to verify decouples step 2 from step 1.
- **Weak OTP throttling:** Allowing unlimited guesses - or resetting the attempt counter by logging the user out - lets attackers brute-force short numeric codes (4-6 digits).

## 3. Vulnerable vs. Secure Code

**Vulnerable (trusts client-supplied `account` cookie and lacks per-challenge attempt limit):**

```js
app.post('/login/2fa', async (req, res) => {
  const account = req.cookies.account; // attacker-controlled
  const user = await db.findUserByUsername(account);
  if (verifyTotp(user.totpSecret, req.body.code)) {
    req.session.userId = user.id;
    return res.json({ ok: true });
  }
  return res.status(401).json({ error: 'Invalid code' });
});
```

**Secure (binds MFA strictly to server-side pending session, limits attempts, regenerates session):**

```js
app.post('/login/2fa', mfaRateLimiter, async (req, res) => {
  const pending = req.session.pendingMfa;
  if (!pending || Date.now() > pending.expiresAt) {
    return res.status(401).json({ error: 'Authentication required' });
  }
  if (pending.attempts >= MAX_MFA_ATTEMPTS) {
    delete req.session.pendingMfa;
    return res.status(429).json({ error: 'Too many attempts; restart login' });
  }
  const user = await db.findUserById(pending.userId);
  if (!verifyTotpConstantTime(user.totpSecret, req.body.code)) {
    pending.attempts += 1;
    return res.status(401).json({ error: 'Invalid code' });
  }
  req.session.regenerate(() => {
    req.session.userId = user.id;
    req.session.mfaVerified = true;
    res.json({ ok: true });
  });
});
```

## 4. Detection

- **Code review:** Trace authorization middleware to confirm protected endpoints check `mfaVerified === true` (not just `userId !== null`). Check that step-2 handlers read the target user solely from server-side session state.
- **Automated testing:** Replay step-2 requests after modifying user/account cookies or hidden form fields. Test whether logging out and restarting step 1 resets OTP retry limits.

## 5. Exploitation

- **Step skipping:** Complete step 1 (password), then browse directly to an authenticated route before submitting the 2FA code.
- **Cross-account 2FA bypass:** Log in as attacker (step 1), change client cookie `account=attacker` to `account=victim`, and brute-force or submit the victim's code.
- **OTP brute forcing:** Automate guesses against short numeric codes when rate limiting is absent or resets on logout (e.g., via automated session-handling scripts such as Burp Intruder macros or Turbo Intruder).

## 6. Impact

- Full account takeover even when strong passwords and MFA are enabled.
- Bypass of step-up authentication on high-risk actions (billing, admin settings, token export).

## 7. Prevention

- Require independent factor types; prefer WebAuthn/passkeys and TOTP authenticator apps over SMS or email codes.
- Maintain a distinct server-side `pendingMfa` session state with short expiration; only issue a full session after both steps pass.
- Cryptographically/session-bind step 2 to the identity verified in step 1; never trust client-supplied account identifiers during verification.
- Enforce per-user and per-IP rate limiting and single-use code invalidation across session restarts; invalidate previous OTPs once used.
- Require `mfaVerified` in authorization middleware on every protected route (fail closed).

## 8. Verification & Regression Tests

- Test accessing protected endpoints with only step-1 session state returns `401`/`403`.
- Test tampering with `account`/user cookies or body parameters during step 2 cannot verify or issue a session for another user.
- Test submitting > `MAX_MFA_ATTEMPTS` invalid codes locks/expires the challenge and is not bypassed by restarting login in a new session.
- Test reusing a previously accepted TOTP/OTP code fails.
