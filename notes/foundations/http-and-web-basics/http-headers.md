# HTTP Headers

## Quick Links

**Jump to a section on this page:**

- [1. General Headers](#1-general-headers)
- [2. Entity Headers](#2-entity-headers)
- [3. Request Headers](#3-request-headers)
- [4. Response Headers](#4-response-headers)
- [5. Security Headers](#5-security-headers)
- [6. Inspecting Response Headers](#6-inspecting-response-headers)

**Related:** [HTTP & Web Basics](README.md)

---

Headers carry key/value metadata separated by a colon (`Name: value`). They fall into five main groups: **General**, **Entity**, **Request**, **Response**, and **Security**.

## 1. General Headers

Used in both requests and responses to describe the message itself.

| Header | Example | Description |
| --- | --- | --- |
| `Date` | `Date: Wed, 16 Feb 2022 10:38:44 GMT` | Timestamp when the message originated (typically [UTC](https://en.wikipedia.org/wiki/Coordinated_Universal_Time)). |
| `Connection` | `Connection: close` | Controls whether the TCP connection closes (`close`) or stays open (`keep-alive`). |
| `Cache-Control` | `Cache-Control: no-store` | Governs browser and proxy caching. Set `no-store` on sensitive responses (tokens, PII) so they are not written to disk or shared caches. |

## 2. Entity Headers

Describe the message body (common in `POST` and `PUT`).

| Header | Example | Description |
| --- | --- | --- |
| `Content-Type` | `Content-Type: application/json; charset=UTF-8` | Media type and character encoding ([UTF-8](https://developer.mozilla.org/en-US/docs/Glossary/UTF-8)) of the body. |
| `Content-Length` | `Content-Length: 385` | Size of the message body in bytes. |
| `Content-Encoding` | `Content-Encoding: gzip` | Compression or encoding applied to the payload. |
| `Transfer-Encoding` | `Transfer-Encoding: chunked` | Transfers bodies in chunks when total length is unknown upfront. Disagreements with `Content-Length` between proxies and backends cause [HTTP request smuggling](https://en.wikipedia.org/wiki/HTTP_request_smuggling). |
| `boundary` parameter | `Content-Type: multipart/form-data; boundary=abc123` | Delimiter separating parts of a multipart form/file upload body. |

## 3. Request Headers

| Header | Example | Description |
| --- | --- | --- |
| `Host` | `Host: app.example.com` | Target hostname/IP. Unvalidated use leads to [Host header injection](https://en.wikipedia.org/wiki/HTTP_header_injection). |
| `User-Agent` | `User-Agent: curl/8.x` | Identifies client software/version (client-controllable; do not trust for auth). |
| `Referer` | `Referer: https://app.example.com/` | Previous page URL. Easily spoofed - do not trust as a security control. |
| `Accept` | `Accept: application/json` | Media types the client can process. |
| `Cookie` | `Cookie: sessionId=<token>` | Sends stored [cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Cookies) automatically on matching requests (`;` separated). |
| `Authorization` | `Authorization: Bearer <jwt>` | Explicitly attached client credentials (`Bearer`, `Basic`, `Digest`). |
| `X-Forwarded-For` | `X-Forwarded-For: 203.0.113.5` | Client IP added by proxies/load balancers. Spoofable unless validated at a trusted proxy boundary. |

## 4. Response Headers

| Header | Example | Description |
| --- | --- | --- |
| `Server` | `Server: nginx` | Identifies server software; suppress version details to reduce fingerprinting. |
| `Location` | `Location: https://app.example.com/login` | Redirect target for `3xx` responses. Unvalidated input causes [open redirects](https://community.owasp.org/attacks/open_redirect). |
| `Set-Cookie` | `Set-Cookie: sessionId=<id>; Secure; HttpOnly; SameSite=Strict` | Sets client cookies. Use `Secure` (HTTPS only), `HttpOnly` (blocks JS access), and `SameSite` (`Strict`/`Lax`) for [CSRF](https://community.owasp.org/attacks/csrf) defense. |
| `WWW-Authenticate` | `WWW-Authenticate: Basic realm="api"` | Indicates the authentication scheme required alongside `401 Unauthorized`. |

## 5. Security Headers

| Header | Example | Description |
| --- | --- | --- |
| `Content-Security-Policy` | `Content-Security-Policy: script-src 'self'` | Restricts allowed resource/script origins to mitigate [XSS](https://community.owasp.org/attacks/xss/). |
| `Strict-Transport-Security` | `Strict-Transport-Security: max-age=31536000` | Forces HTTPS and prevents protocol downgrade / plaintext sniffing. |
| `X-Content-Type-Options` | `X-Content-Type-Options: nosniff` | Disables MIME sniffing so browsers strictly obey declared `Content-Type`. |
| `X-Frame-Options` | `X-Frame-Options: DENY` | Blocks framing to prevent [clickjacking](https://owasp.org/www-community/attacks/Clickjacking) (complement with CSP `frame-ancestors`). |
| `Access-Control-Allow-Origin` | `Access-Control-Allow-Origin: https://app.example.com` | Controls cross-origin reads in [CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS). Never reflect untrusted `Origin` or combine `*` with credentials. |
| `Referrer-Policy` | `Referrer-Policy: strict-origin-when-cross-origin` | Limits sensitive URL data leaked in outgoing `Referer` headers. |

## 6. Inspecting Response Headers

```shell
# Send HEAD request and print response headers only
curl -I https://example.com
```
