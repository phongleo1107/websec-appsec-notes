# HTTPS & TLS

**Parent:** [HTTP & Web Basics](README.md)

HTTPS wraps HTTP inside TLS (Transport Layer Security) to provide confidentiality, integrity, and server authentication in transit.

## Handshake Overview

1. Client connects to port `80` (if plaintext) and is redirected to port `443` (or connects directly to `443`).
2. Client sends **ClientHello** (supported TLS versions, cipher suites, random nonce).
3. Server replies with **ServerHello**, key-exchange parameters, and its TLS certificate.
4. Client verifies the certificate chain against trusted Certificate Authorities (CAs) and completes key exchange.
5. Both sides confirm the encrypted channel; HTTP traffic flows inside TLS.

## Certificate Validation

When a server presents an invalid, expired, or self-signed certificate, clients reject the connection by default (e.g., `curl` error `60: SSL certificate problem`).

```shell
# Fails safely on invalid cert chain
curl https://example.com

# Disables certificate verification — NEVER use in production code
curl -k https://example.com
```

Engineering takeaway: enforce TLS everywhere with HSTS (`Strict-Transport-Security`), automate certificate renewal, and never disable TLS verification in production HTTP clients.
