# How to Prevent SQL Injection?

## Quick Links

**Jump to a section on this page:**

**Related:** [SQL Injection](../README.md)

---

Prevent most SQL injections by using **parameterized queries** instead of string concatenation within the query. These parameterized queries are also known as "prepared statements".

Example of a *vulnerable code* (user input is concatenated to query)

```js
String query = "SELECT * FROM products WHERE category = '"+ input + "'"; Statement statement = connection.createStatement(); 
ResultSet resultSet = statement.executeQuery(query);
```
**Rewrite (`input` as parameterized queries):**
```js
PreparedStatement statement = connection.prepareStatement("SELECT * FROM products WHERE category = ?"); 
statement.setString(1, input); 
ResultSet resultSet = statement.executeQuery();
```
**Untrusted data placement** can be handled by:

- *Whitelisting* permitted input values.
- Using *different logic* to deliver the required behavior.

> String that's used in the parameterized query must be a hard-coded constant (doesn't contain variable data from any origin
