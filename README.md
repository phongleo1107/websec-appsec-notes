# websec-appsec-notes

End-to-end WebSec/AppSec learning notes and hands-on projects—organized by common attack patterns, pentest workflow, secure engineering, and specialization.

## Repo Structure

```
websec-appsec-notes/
├── phase-1-web-foundations/                 
│   ├── batch-a-identity-and-access/         # Pattern: Who are you & what can you touch?
│   │   ├── http-cookies-sessions/
│   │   ├── authentication/                  
│   │   ├── access-control-idor/
│   │   └── csrf/
│   ├── batch-b-input-and-boundary-abuse/    # Pattern: Untrusted input crossing a boundary
│   │   ├── sql-injection/
│   │   │   ├── README.md
│   │   │   ├── sql-injection-quiz.html
│   │   │   ├── assets/
│   │   │   ├── defense/
│   │   │   │   └── how-to-prevent-sql-injection.md
│   │   │   ├── fundamentals/
│   │   │   │   └── structured-query-language.md
│   │   │   ├── reference/
│   │   │   │   └── cheatsheet-sqli.md
│   │   │   └── techniques/
│   │   │       ├── blind-sql-injection.md
│   │   │       ├── listing-database-contents.md
│   │   │       ├── retrieving-hidden-data.md
│   │   │       ├── subverting-application-logic.md
│   │   │       └── union-attacks.md
│   │   ├── path-traversal-file-upload/
│   │   ├── ssrf/
│   │   └── xss/
│   └── batch-c-app-logic/                   # Pattern: Breaking workflow rules, not syntax
│       ├── business-logic-vulns/
│       └── api-db-flow-basics/
│
├── phase-2-testing-methodology/
│   ├── end-to-end-pentest-workflow/         # Pattern: Recon → Map → Test → Verify
│   │   ├── recon-attack-surface-mapping/
│   │   ├── manual-testing-burp-suite/
│   │   ├── api-security-testing/
│   │   └── verification-and-reporting/
│   └── project-juice-shop-assessment/       # Full pentest report (severity, PoC, fix)
│
├── phase-3-security-engineering/
│   ├── secure-by-design-architecture/       # Pattern: Prevent flaws in code & systems
│   │   ├── auth-jwt-rbac/
│   │   ├── input-validation-secure-db/
│   │   ├── secrets-logging-monitoring/
│   │   └── cicd-security-testing/
│   └── project-secure-rest-api/             # Hardened API verified with Burp Suite
│
└── phase-4-specialization/
    ├── track-exploration/                   
    └── capstone-project/                    # Track-aligned project (e.g., API Security Scanner)
```
