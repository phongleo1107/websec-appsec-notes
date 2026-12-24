# websec-appsec-notes

Web and application security notes—covering security foundations, threat frameworks, attack patterns, root causes, and secure software engineering.

## Repo Structure

```text
websec-appsec-notes/
├── README.md
├── LICENSE
├── .gitignore
├── 00-security-foundations/
│   ├── http-and-web-basics/
│   │   ├── README.md
│   │   ├── http-fundamentals.md
│   │   ├── http-headers.md
│   │   ├── http-requests-responses.md
│   │   ├── https-tls.md
│   │   └── methods-and-status-codes.md
│   ├── mitre-attack/
│   │   └── README.md
│   ├── ddos/
│   │   └── README.md
│   └── security-concepts/
│       ├── README.md
│       └── risk-and-controls.md
├── 01-identity-and-access/
│   ├── http-cookies-sessions/
│   │   └── README.md
│   ├── authentication/
│   │   ├── README.md
│   │   ├── password-login-vulnerabilities.md
│   │   └── mfa-vulnerabilities.md
│   ├── access-control-idor/
│   └── csrf/
├── 02-injection-and-input/
│   ├── sql-injection/
│   │   ├── README.md
│   │   ├── defense/
│   │   │   └── how-to-prevent-sql-injection.md
│   │   ├── fundamentals/
│   │   │   └── structured-query-language.md
│   │   ├── reference/
│   │   │   └── cheatsheet-sqli.md
│   │   └── techniques/
│   │       ├── blind-sql-injection.md
│   │       ├── listing-database-contents.md
│   │       ├── retrieving-hidden-data.md
│   │       ├── subverting-application-logic.md
│   │       └── union-attacks.md
│   ├── os-command-injection/
│   ├── xxe/
│   ├── ssti/
│   ├── nosql-injection/
│   ├── path-traversal/
│   ├── file-upload/
│   └── ssrf/
├── 03-client-side-and-logic/
│   ├── xss/
│   ├── dom-based-vulnerabilities/
│   ├── clickjacking/
│   ├── cors/
│   ├── prototype-pollution/
│   ├── business-logic/
│   ├── race-conditions/
│   └── api-db-flow-basics/
│       └── crud-api.md
├── 04-modern-and-advanced-web/
│   ├── api-security/
│   ├── graphql/
│   ├── jwt-and-oauth/
│   ├── websockets/
│   ├── web-llm-attacks/
│   │   ├── README.md
│   │   └── prompt-injection.md
│   ├── insecure-deserialization/
│   ├── http-request-smuggling/
│   ├── web-cache-poisoning/
│   └── host-header-attacks/
├── 05-secure-engineering/
│   ├── secure-design-principles/
│   │   └── README.md
│   ├── auth-jwt-rbac-implementation/
│   ├── input-validation-secure-db/
│   ├── secrets-logging-monitoring/
│   ├── threat-modeling/
│   └── cicd-security-testing/
└── projects/
```
