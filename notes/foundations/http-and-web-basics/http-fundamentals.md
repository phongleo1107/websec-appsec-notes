# HTTP Fundamentals

## Quick Links

**Jump to a section on this page:**

- [1. URL Anatomy](#1-url-anatomy)
- [2. Basic HTTP Flow](#2-basic-http-flow)
- [3. Inspecting HTTP with `curl`](#3-inspecting-http-with-curl)

**Related:** [HTTP & Web Basics](README.md)

---

HTTP (HyperText Transfer Protocol) is the stateless application-layer protocol used to transfer resources between web clients and servers.

- **HTTP default port:** `80`
- **HTTPS default port:** `443`

## 1. URL Anatomy

`scheme://user@host:port/path?query=value#fragment`

| Component | Purpose |
| --- | --- |
| **Scheme** | Client-side protocol (e.g., `http`, `https`). |
| **User** | Optional authentication info (separated from host by `@`). |
| **Host** | Domain name or IP address of the resource (separated from port by `:`). |
| **Port** | Network port (`80` for HTTP, `443` for HTTPS by default). |
| **Path** | Location of the requested resource (defaults to `/` / server index). |
| **Query string** | Starts with `?`; key/value parameters separated by `&`. |
| **Fragment** | Starts with `#`; client-side section reference (not sent to the server). |

Mandatory URL fields: **Scheme** and **Host**.

## 2. Basic HTTP Flow

```mermaid
sequenceDiagram
    participant B as Browser / Client
    participant D as DNS Server
    participant S as Web Server

    B->>D: Resolve example.com
    D-->>B: Server IP address
    B->>S: GET / HTTP/1.1 (port 80/443)
    S-->>B: 200 OK + Headers + Body
```

1. Client resolves the server IP via DNS.
2. Client sends an HTTP request (e.g., `GET /`) to port `80` (or `443` over TLS).
3. Server responds with a status line (e.g., `200 OK`), response headers, and body (e.g., HTML or JSON).

## 3. Inspecting HTTP with `curl`

```shell
# Fetch response body
curl http://example.com/

# Save response to a local file matching remote filename
curl -O http://example.com/index.html

# Silent mode (suppress progress meter)
curl -s http://example.com/
```
