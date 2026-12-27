# CRUD API Semantics

REST-style APIs map HTTP methods to database CRUD operations on a resource path (e.g., `/api/items/{id}`).

## Method-to-Operation Mapping

```mermaid
flowchart LR
    C["Client"] --> MW["Authn / Authz + Validation"]
    MW --> POST["POST -> Create"]
    MW --> GET["GET -> Read"]
    MW --> PUT["PUT/PATCH -> Update"]
    MW --> DEL["DELETE -> Delete"]
    POST --> DB["Database"]
    GET --> DB
    PUT --> DB
    DEL --> DB
```

| Operation | HTTP Method | Typical Route | Example |
| --- | --- | --- | --- |
| **Create** | `POST` | `/api/items` | Create a new item from a JSON body |
| **Read** | `GET` | `/api/items` or `/api/items/{id}` | List items or fetch one by ID |
| **Update (replace)** | `PUT` | `/api/items/{id}` | Replace an existing item (watch upsert behavior) |
| **Update (partial)** | `PATCH` | `/api/items/{id}` | Modify specific allowed fields |
| **Delete** | `DELETE` | `/api/items/{id}` | Remove the specified item |
| **Discover methods** | `OPTIONS` | `/api/items` | Check allowed HTTP methods / CORS preflight |

## Engineering & Security Considerations

- **Explicit access control:** Enforce authentication and object-level authorization on **every** CRUD endpoint (especially `PUT`, `PATCH`, and `DELETE`).
- **Prevent mass assignment:** Allowlist writable fields on `POST`, `PUT`, and `PATCH` instead of binding raw JSON bodies to DB models.
- **Clarify `PUT` upsert semantics:** Decide explicitly whether `PUT` on a nonexistent ID creates a record or returns `404`.
- **Safe queries & pagination:** Avoid unbounded `GET /api/items` dumps and always parameterize search/filter parameters.
- **Verify `Content-Type`:** Require `application/json` (or expected media type) and validate input against a strict schema.

## Related Notes

- [HTTP Methods and Status Codes](../../00-security-foundations/http-and-web-basics/methods-and-status-codes.md)
