# HTTP Methods and Status Codes

## Quick Links

**Jump to a section on this page:**

- [1. Common Request Methods](#1-common-request-methods)
- [2. Status Code Classes](#2-status-code-classes)
- [3. Frequently Seen Codes](#3-frequently-seen-codes)

**Related:** [HTTP & Web Basics](README.md)

---

## 1. Common Request Methods

| Method | Description | Security Note |
| --- | --- | --- |
| `GET` | Retrieves a resource; parameters passed via query string. | Should be safe and idempotent; never put secrets or state changes in `GET`. |
| `POST` | Sends data in the request body (forms, JSON, file uploads). | Protect state-changing browser requests against CSRF. |
| `HEAD` | Same as `GET`, but returns only headers (no body). | Useful for checking resource existence/length without downloading body. |
| `PUT` | Replaces or creates a resource at the target URL. | Restrict with authentication/authorization to prevent unauthorized writes. |
| `PATCH` | Applies partial updates to a resource. | Validate allowed fields to prevent mass assignment. |
| `DELETE` | Deletes the specified resource. | Require strict authorization and CSRF/confirmation safeguards. |
| `OPTIONS` | Returns supported HTTP methods / CORS preflight info. | Configure explicitly; avoid exposing unintended write verbs. |

## 2. Status Code Classes

| Class | Meaning |
| --- | --- |
| `1xx` | Informational response; request processing continues. |
| `2xx` | Success. |
| `3xx` | Redirection. |
| `4xx` | Client error (malformed request, unauthenticated, forbidden, not found). |
| `5xx` | Server error (failed to process a valid request). |

## 3. Frequently Seen Codes

| Code | Description |
| --- | --- |
| `200 OK` | Request succeeded; response body contains the requested resource. |
| `302 Found` | Temporary redirect to another URL (e.g., post-login redirect). |
| `400 Bad Request` | Malformed request syntax or invalid input structure. |
| `403 Forbidden` | Client is not authorized to access the resource. |
| `404 Not Found` | Requested resource does not exist. |
| `500 Internal Server Error` | Unhandled server-side error (return generic message, never stack traces). |
