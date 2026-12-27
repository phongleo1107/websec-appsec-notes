# HTTPS & TLS

## Quick Links

**Jump to a section on this page:**

- [1. Handshake Overview](#1-handshake-overview)
- [2. Certificate Validation](#2-certificate-validation)

**Related:** [HTTP & Web Basics](README.md)

---

HTTPS wraps HTTP inside TLS (Transport Layer Security) to provide confidentiality, integrity, and server authentication in transit.

## 1. Handshake Overview

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    participant CA as Trusted CA

    C->>S: GET / (port 80)
    S-->>C: 301 Redirect to https:// (port 443)
    C->>S: ClientHello (TLS versions, cipher suites, nonce)
    S-->>C: ServerHello + Certificate + Key Exchange
    C->>CA: Verify certificate chain and signature
    C->>S: Client Key Exchange + Finished
    S-->>C: Finished (encrypted channel ready)
    C->>S: Encrypted HTTP Request
    S-->>C: Encrypted HTTP Response
```

1. Client connects to port `80` (if plaintext) and is redirected to port `443` (or connects directly to `443`).
2. Client sends **ClientHello** (supported TLS versions, cipher suites, random nonce).
3. Server replies with **ServerHello**, key-exchange parameters, and its TLS certificate.
4. Client verifies the certificate chain against trusted Certificate Authorities (CAs) and completes key exchange.
5. Both sides confirm the encrypted channel; HTTP traffic flows inside TLS.

## 2. Certificate Validation

When a server presents an invalid, expired, or self-signed certificate, clients reject the connection by default (e.g., `curl` error `60: SSL certificate problem`).

```shell
# Fails safely on invalid cert chain
curl https://example.com

# Disables certificate verification - NEVER use in production code
curl -k https://example.com
```

Engineering takeaway: enforce TLS everywhere with HSTS (`Strict-Transport-Security`), automate certificate renewal, and never disable TLS verification in production HTTP clients.
