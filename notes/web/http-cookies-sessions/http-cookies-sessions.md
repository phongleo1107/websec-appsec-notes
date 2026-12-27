# HTTP Cookies & Sessions

## Quick Links

**Jump to a section on this page:**

- [1. GET vs. POST Requests](#1-get-vs-post-requests)
- [2. HTTP Basic Authentication](#2-http-basic-authentication)
- [3. Session Cookies](#3-session-cookies)
- [4. JSON Request Bodies](#4-json-request-bodies)

**Related:** [HTTP & Web Basics](../../foundations/http-and-web-basics/README.md), [Authentication](../authentication/README.md)

---

Foundations of passing parameters, credentials, and session cookies in `GET` and `POST` requests.

## 1. GET vs. POST Requests

| Aspect | `GET` | `POST` |
| --- | --- | --- |
| **Parameter location** | URL query string (`?key=value`) | Request body |
| **Logging / exposure** | Appears in browser history, server logs, and `Referer` | Not included in URLs |
| **Payload types** | Short text parameters (keep URLs under ~2,000 chars) | Forms, JSON, binary uploads |
| **Typical use** | Reading resources (safe, idempotent) | Login forms, state changes, resource creation |

Security takeaway: never transmit passwords, session tokens, or sensitive PII in `GET` query strings.

## 2. HTTP Basic Authentication

- Server responds with `401 Unauthorized` and `WWW-Authenticate: Basic realm="..."`.
- Client sends `Authorization: Basic <base64(user:pass)>` on every request.
- Because Base64 is encoding (not encryption) and credentials are static, avoid Basic Auth for browser apps; require HTTPS + HSTS when used internally.

## 3. Session Cookies

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    participant DB as Session Store

    C->>S: POST /login (credentials)
    S->>DB: Create random session ID (post-auth)
    S-->>C: 200 OK + Set-Cookie (Secure, HttpOnly, SameSite)
    C->>S: GET /profile + Cookie header
    S->>DB: Validate session ID
    S-->>C: 200 OK (protected resource)
```

After login via `POST`, the server typically returns a session identifier via `Set-Cookie`:

```http
Set-Cookie: sessionId=<random-token>; Secure; HttpOnly; SameSite=Strict
```

- Clients send the cookie automatically in subsequent `Cookie:` headers.
- A valid session cookie grants full session access until expiration or revocation - protect it with:
  - `Secure` (HTTPS only)
  - `HttpOnly` (hidden from client-side JavaScript to reduce XSS theft)
  - `SameSite=Strict` or `Lax` (mitigates CSRF)
  - Session ID regeneration immediately after login or privilege change.

## 4. JSON Request Bodies

Modern APIs accept structured `POST` bodies with `Content-Type: application/json`:

```shell
curl -X POST https://api.example.com/search \
  -H 'Content-Type: application/json' \
  -d '{"query":"example"}'
```

Always validate `Content-Type`, parse strictly against a schema, and enforce server-side authentication and authorization on every stateful route.
