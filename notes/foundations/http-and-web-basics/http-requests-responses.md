# HTTP Requests and Responses

## Quick Links

**Jump to a section on this page:**

- [1. HTTP Request Line](#1-http-request-line)
- [2. HTTP Response](#2-http-response)
- [3. Verbose Inspection](#3-verbose-inspection)

**Related:** [HTTP & Web Basics](README.md)

---

## 1. HTTP Request Line

Every HTTP request begins with a request line, followed by headers, a blank line, and an optional body.

| Field | Example | Description |
| --- | --- | --- |
| **Method** | `GET` | HTTP verb specifying the requested action. |
| **Path** | `/users/login` | Target resource path, optionally with a query string (e.g., `?username=alice`). |
| **Version** | `HTTP/1.1` | HTTP protocol version. |

## 2. HTTP Response

Every HTTP response begins with a status line (version, status code, reason phrase), followed by response headers, a blank line, and an optional body.

## 3. Verbose Inspection

Use `curl -v` to inspect the full connection, request headers (`>`), and response headers (`<`):

```shell
curl -v https://example.com/
```

Security takeaway: avoid relying on client-supplied request headers or unencrypted HTTP, and review response headers to ensure internal server versions or stack traces are not leaked.
