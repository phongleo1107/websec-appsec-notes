# Password Login Vulnerabilities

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

Password-based login endpoints are exposed to automated guessing, credential stuffing, and password spraying. Poorly designed responses and rate-limiting rules also leak whether accounts exist or allow attackers to bypass lockout thresholds.

## 2. Root Cause & Trust Boundary

- **Observable side channels:** Different status codes, error messages, or response timings disclose valid usernames before authentication succeeds.
- **Per-account or per-IP-only throttling:** Checking a single counter lets attackers spread attempts across accounts (password spraying), rotate IPs, or reset counters with periodic valid logins.
- **Static credential transmission:** HTTP Basic Authentication encodes `username:password` in Base64 and resends it on every request, exposing credentials without strict TLS/HSTS and lacking built-in brute-force or CSRF defenses.

## 3. Vulnerable vs. Secure Code

**Vulnerable (leaks account existence & skips timing parity):**

```js
app.post('/login', async (req, res) => {
  const user = await db.findUserByEmail(req.body.email);
  if (!user) {
    return res.status(404).json({ error: 'Unknown email' });
  }
  const ok = await bcrypt.compare(req.body.password, user.passwordHash);
  if (!ok) {
    return res.status(401).json({ error: 'Wrong password' });
  }
  return res.json({ ok: true });
});
```

**Secure (uniform response, dummy hash check to reduce timing leaks, rate-limited):**

```js
app.post('/login', loginRateLimiter, async (req, res) => {
  const user = await db.findUserByEmail(req.body.email);
  const hashToCheck = user ? user.passwordHash : DUMMY_BCRYPT_HASH;
  const ok = await bcrypt.compare(req.body.password, hashToCheck);
  if (!user || !ok) {
    return res.status(401).json({ error: 'Invalid credentials' });
  }
  req.session.regenerate(() => {
    req.session.userId = user.id;
    res.json({ ok: true });
  });
});
```

## 4. Detection

- **Code review:** Check login, registration, and password-reset handlers for branching messages, status codes, or early returns before password hashing.
- **Automated testing:** Verify invalid-user and wrong-password requests return identical HTTP status, body, and comparable latency.
- **Telemetry/logs:** Alert on spikes in failed logins per IP, per account, or distributed attempts across many accounts using the same password.

## 5. Exploitation

- **Username/password brute forcing:** Automated trial-and-error against predictable usernames (`admin`, `firstname.lastname@company.com`) and weak passwords.
- **Username enumeration:** Observing differences in HTTP status codes, error messages, lockout notices, or password-check latency (amplified with very long passwords).
- **Password spraying / credential stuffing:** Testing a small list of common passwords across many usernames to stay under per-account lockout thresholds.
- **Lockout counter bypass:** Mixing successful logins (e.g., attacker's own account) into failed attempts to reset IP/session failure counters.
- **HTTP Basic Auth exposure:** Intercepting repeatedly sent Base64 credentials over unencrypted connections or abusing static `Authorization` headers lacking CSRF/brute-force controls.

## 6. Impact

- Account takeover of privileged or user accounts.
- Credential reuse across other internal or external systems.
- Exposure of valid user directories via enumeration for targeted phishing or spraying.
- Denial of service against legitimate users if naive account locking is abused.

## 7. Prevention

- Enforce strong password rules (minimum length, breach-list screening) and store hashes with Argon2id, bcrypt, or scrypt.
- Return identical status codes and generic error messages across login, registration, and lockout paths.
- Always run a dummy hash comparison when the user does not exist to equalize response times.
- Combine IP-based and account-based rate limiting with exponential backoff or progressive delays/CAPTCHA; never reset an IP failure counter on a single valid login.
- Avoid HTTP Basic Authentication for browser-facing apps; require HTTPS + HSTS and modern session/token auth.

## 8. Verification & Regression Tests

- Integration test asserting unknown username and wrong password return the exact same status code, JSON shape, and message.
- Integration test asserting exceeding the failed-attempt threshold triggers throttling/429 even when interleaved with valid logins from another account.
- Load/unit check confirming password hashing executes even when the account lookup returns `null`.
- Security config test ensuring no public routes use `Authorization: Basic` without explicit justification and TLS enforcement.
