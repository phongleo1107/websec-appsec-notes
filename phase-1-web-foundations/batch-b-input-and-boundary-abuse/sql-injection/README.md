# SQL INJECTION

[Structured Query Language](fundamentals/structured-query-language.md)

## Quick Links

**Jump to a section on this page:**
- [What is it?](#what-is-it)
- [HOW TO DETECT IT?](#how-to-detect-it)
- [SQL INJECTIONS IN DIFFERENT PARTS OF THE QUERY](#sql-injections-in-different-parts-of-the-query)
- [EXAMPLES OF SQLi](#examples-of-sqli)
- [SECOND ORDER INJECTION / STORED SQL INJECTION](#second-order-injection--stored-sql-injection)
- [SQL INJECTION IN DIFFERENT CONTEXTS](#sql-injection-in-different-contexts)
- [HOW TO PREVENT SQL INJECTION?](#how-to-prevent-sql-injection)
- [EXAMINING THE DATABASE](#examining-the-database)
	- [QUERYING THE DATABASE TYPE AND VERSION](#querying-the-database-type-and-version)
	- [LISTING THE CONTENTS OF A DATABASE](#listing-the-contents-of-a-database)
- [UNION ATTACKS](#union-attacks)
- [BLIND SQL INJECTION](#blind-sql-injection)

**Fundamentals:** [Structured Query Language](fundamentals/structured-query-language.md)

**Attack techniques:** [Retrieving Hidden Data](techniques/retrieving-hidden-data.md) · [Subverting Application Logic](techniques/subverting-application-logic.md) · [UNION Attacks](techniques/union-attacks.md) · [Listing Database Contents](techniques/listing-database-contents.md) · [Blind SQL Injection](techniques/blind-sql-injection.md)

**Defense:** [How to Prevent SQL Injection?](defense/how-to-prevent-sql-injection.md)

**Reference:** [Cheatsheet SQLi](reference/cheatsheet-sqli.md) · [Interactive Revision Quiz](sql-injection-quiz.html)

---

## What is it?

- Web Security Vulnerability
- Allow malicious actors to intercept **queries** that an application makes to its database 
	=> Sensitive data (password, credit card details, personal info, ...) is accessed by the attackers.

- SQLi Escalation Vulnerablities:
	- Risk of the underlying server or other back-end infrastructure being compromised.
	- DDoS Attacks being enabled.
---
## HOW TO DETECT IT?

- By using a *systematic set of tests* against every entry point.

- Look for the *differences and persistent changes* in the application by submitting:

	- **Single quote character** `'`
	- **SQL-specific syntax** to the *original value* of the entry point & on *different values*
	- **Boolean conditions** — `OR 1=1`, `OR 1=2`
	- **Time-delayal payloads** — trigger *time delays* when executed within a SQL query
	- **OAST payloads** — trigger an *out-of-band network interaction* when executed within a SQL query

- Use tools like **Burp Scanner**.

## SQL INJECTIONS IN DIFFERENT PARTS OF THE QUERY

Most SQL injection vulnerabilities occur within the **WHERE** clause of a **SELECT** query. Most experienced testers are familiar with this type of SQL injection.

However, SQL injection vulnerabilities can occur at *any location* within the query, and within different query types. Some other common locations where SQL injection arises are:

- In **UPDATE** statements, within the updated values or the **WHERE** clause.
- In **INSERT** statements, within the inserted values.
- In **SELECT** statements, within the table or column name.
- In **SELECT** statements, within the **ORDER BY** clause.

## EXAMPLES OF SQLi

- [Retrieving Hidden Data](techniques/retrieving-hidden-data.md) — modify a SQL query to return additional results.
	- **Example**: Making use of *comment indicator* `--` and *boolean values*

- [Subverting Application Logic](techniques/subverting-application-logic.md) — change a query to interfere with the application's logic.
	- **Example**: Submitting 'Administrator' with a blank password using *comment indicator*

- [UNION Attacks](techniques/union-attacks.md) — retrieve data from different database tables.
	- **Example**: Using the `UNION` keyword to execute an additional `SELECT` query => retrieve confidential data

- [Blind SQL Injection](techniques/blind-sql-injection.md) — results of a query you control are not returned in the application's responses.
	- **Example**: Threat actors make use of *boolean logic*, *errors*, *time delay* and advanced *OAST techniques* to modify the current query.

---
## SECOND ORDER INJECTION / STORED SQL INJECTION

| First Order                                                         | Second Order                                                                   |
| ------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| Application processes user input from HTTP request => **SQL Query** | Application processes user input from HTTP request => **Store** for future use |

Some techniques for detecting and exploiting SQLi *work differently on different database*:

- Syntax for string concatenation.
- Comments.
- Batched (or stacked) queries.
- Platform-specific APIs.
- Error messages.

[Cheatsheet SQLi](reference/cheatsheet-sqli.md)

Query the *version details* for the database:

```sql
SELECT * FROM v$version
```

Identify what *database tables* exist:

```sql
SELECT * FROM information_schema.tables
```
---
## SQL INJECTION IN DIFFERENT CONTEXTS

Perform SQL injection attacks using any **controllable input** that is processed as a SQL query by the application.

A cheeky way of using *XML escape sequence* `999 &#x53;` to encode the `S` character in `SELECT`

```xml
<stockCheck> 
	<productId>123</productId> 
	<storeId>999 &#x53;ELECT * FROM information_schema.tables</storeId> 
</stockCheck>
```

**Example:**

Using XML code to fetch users from database:

> Username and password from users database is seperated with a `~`

```xml
<storeId>
	<@hex_entities>
		1 UNION SELECT username || '~' || password FROM users
	</@hex_entities>
</storeId>`
```
Using *Hackvertor* to encode the XML code to bypass the WAF (Web Application Firewall)

![Hackvertor XML encoding bypass](assets/pasted-image-20260810111108.png)

---
## HOW TO PREVENT SQL INJECTION?

[How to Prevent SQL Injection?](defense/how-to-prevent-sql-injection.md)

---
## EXAMINING THE DATABASE

To exploit SQL injection vulnerabilities, it's often necessary to find *information about the database*. This includes:

- The **type and version** of the database software.
- The **tables and columns** that the database contains.

### QUERYING THE DATABASE TYPE AND VERSION

You can potentially identify both the database type and version by injecting provider-specific queries to see if one works:

| Database type    | Query                     |
| ---------------- | ------------------------- |
| Microsoft, MySQL | `SELECT @@version`        |
| Oracle           | `SELECT * FROM v$version` |
| PostgreSQL       | `SELECT version()`        |

Example of an `UNION` attack:
```sql
' UNION SELECT @@version--
```

### LISTING THE CONTENTS OF A DATABASE

Most database types (except Oracle) have a set of views called the **information schema**. This provides information about the database.

For example, you can query `information_schema.tables` to list the tables in the database:

```sql
SELECT * FROM information_schema.tables
```

This returns output like the following:

![information_schema.tables output](assets/pasted-image-20260810163925.png)

This output indicates that there are three tables, called `Products`, `Users`, and `Feedback`.

You can then query `information_schema.columns` to list the columns in individual tables:

```sql
SELECT * FROM information_schema.columns WHERE table_name = 'Users'
```
This returns output like the following:

![information_schema.columns output](assets/pasted-image-20260810164022.png)

This output shows the columns in the specified table and the data type of each column.

---
## UNION ATTACKS

[UNION Attacks](techniques/union-attacks.md)

Use the `UNION` keyword to execute an additional `SELECT` query and append the results to the original query to retrieve hidden data.

Non-Oracle:
[Listing Database Contents](techniques/listing-database-contents.md)

---
## BLIND SQL INJECTION

[Blind SQL Injection](techniques/blind-sql-injection.md)