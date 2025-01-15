# SQL Injections

## Introduction

SQL Injection is one of the most common and dangerous vulnerabilities found in web applications. It occurs when an attacker is able to manipulate an SQL query in a way that it executes unwanted commands on the database. This can lead to unauthorized access, data theft, and even data destruction. Understanding how SQL injection works and how to protect your applications from it is essential for maintaining a secure web application.

## How SQL Injection Works

SQL Injection happens when a web application improperly handles user input in SQL queries. If an application accepts user data (such as search terms, usernames, or passwords) and directly includes it in an SQL query without validating or sanitizing it, an attacker can inject malicious SQL code that alters the behavior of the query.

### Example of SQL Injection:

Consider the following simple login form where the user submits their username and password:

```sql
SELECT * FROM users WHERE username = 'user_input' AND password = 'password_input';

-- If an attacker enters the following as the username:
' OR '1'='1

-- The query becomes:
SELECT * FROM users WHERE username = '' OR '1'='1' AND password = 'password_input';
```

This query will always return TRUE because '1'='1' is a true condition, effectively bypassing authentication and logging the attacker in without needing a valid password.

###  Consequences of SQL Injection:

- Unauthorized Access: Attackers can gain unauthorized access to user accounts or even administrative accounts.
- Data Theft: Attackers can retrieve sensitive information like personal data, credit card numbers, or login credentials.
- Data Manipulation: Attackers can modify, delete, or insert data into the database, leading to potential data loss or corruption.
- Denial of Service: Malicious queries can be used to overload the server or cause performance issues, denying legitimate users access.


## How to Prevent SQL Injection

Preventing SQL Injection involves proper handling of user input and the use of secure coding practices. Here are some best practices to defend against SQL injection attacks:

### 1. **Use Prepared Statements (Parameterized Queries)**

Prepared statements ensure that user input is treated as data, not part of the SQL query. They separate the query structure from the data being provided by the user, preventing any SQL code from being executed.

#### Example in Node.js (using mysql2):

```javascript
const mysql = require('mysql2');

// Create a connection to the database
const connection = mysql.createConnection({
  host: 'localhost',
  user: 'root',
  password: 'yourpassword',
  database: 'yourdatabase'
});

// User input (e.g., from a login form)
const username = 'user_input';
const password = 'user_password';

// Using prepared statements to prevent SQL injection
const query = 'SELECT * FROM users WHERE username = ? AND password = ?';

// Execute the prepared query with parameters
connection.execute(query, [username, password], (err, results, fields) => {
  if (err) {
    console.error('Database error: ', err);
    return;
  }

  if (results.length > 0) {
    console.log('Login successful!');
  } else {
    console.log('Invalid username or password.');
  }
});

// Close the connection
connection.end();
```
