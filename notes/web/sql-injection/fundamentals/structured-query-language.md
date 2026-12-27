# SQL - Structured Query Language

## Quick Links

**Jump to a section on this page:**

- [1. What Is It?](#1-what-is-it)
- [2. Working of SQL](#2-working-of-sql)
- [3. Components of a SQL System](#3-components-of-a-sql-system)
- [4. Statements](#4-statements)

**Related:** [SQL Injection](../README.md)

---

## 1. What Is It?

Structured Query Language (SQL) is the standard **language used to interact with relational databases**.

- Allows users to store, retrieve, update and manage data efficiently through simple commands.
- Known for its user-friendly syntax and powerful capabilities, SQL is widely used across industries.

## 2. Working of SQL

```mermaid
flowchart LR
    I["Input (SQL Query)"] --> P["Parsing"]
    P --> O["Optimization"]
    O --> E["Execution"]
    E --> OUT["Output (Result)"]
```

We interact with databases using **SQL queries**. DBMS tools like MySQL and SQL Server have their own SQL engine and an interface where users can write and execute SQL queries.

- **Input:** The user sends a *SQL query* (like *SELECT* or *INSERT*).
- **Parsing:** The system *checks* if the query is written correctly.
- **Optimization:** It chooses the *fastest way* to run the query.
- **Execution:** The database *runs* the query.
- **Output:** The *result* or confirmation is sent back to the user.

## 3. Components of a SQL System

Here are some key components of SQL system:

- **Database:** A structured collection of data stored in tables with rows and columns.
- **Tables:** Store data and apply rules to keep it accurate and consistent.
- **Indexes:** Help the database find data faster without scanning the whole table.
- **Views:** Virtual tables created from SELECT queries for easy access to data.
- **Stored Procedures:** Pre-saved SQL code that runs tasks and improves performance and security.
- **Transactions:** Group of SQL actions that either all succeed or all fail to keep data safe.
- **Security & Permissions:** Control who can view, change or manage database data.
- **Joins:** Combine data from different tables based on relationships.

## 4. Statements

**Pieces of code** that *reads/mutates* the database.

```SQL
SELECT lname, team_id, ppg FROM Players -- SELECT Columns FROM Table

WHERE ppg > 20 -- Filter the results

LEFT JOIN Teams ON Players.team_id = Team.id; 

-- Connect datas by matching the primary keys on a table to the foreign keys on another one  
```
