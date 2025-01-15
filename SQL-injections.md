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