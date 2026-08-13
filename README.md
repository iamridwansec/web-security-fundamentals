# Web Security Fundamentals

This repository documents my practical progression through web security fundamentals, from understanding HTTP traffic to working with sessions, authentication, authorization, and basic SQL concepts.

The goal of this repository is not just to collect notes, but to document what I learned, what I tested, what happened, and what I understood from each exercise.

---

## Learning Philosophy

My approach is:

**Understand → Practice → Test → Document → Review**

I am learning both the technical behavior of web applications and the security reasoning behind that behavior.

All practical security testing is performed against my own lab environments or explicitly authorized training environments.

---

# 1. HTTP Fundamentals

## HTTP Request

I learned how to read the basic structure of an HTTP request:

```http
GET /search?q=laptop HTTP/1.1
Host: example.com
User-Agent: Mozilla/5.0
Accept: */*
```

Key components:

* Method — `GET`
* Path — `/search`
* Query parameter — `q=laptop`
* HTTP version — `HTTP/1.1`
* Headers — metadata describing the request

## HTTP Response

Example:

```http
HTTP/1.1 302 Found
Location: /login
```

A `302` response indicates a redirect, and the `Location` header tells the client where the next resource is located.

Other status codes practiced:

```text
200 OK
301 Moved Permanently
302 Found
401 Unauthorized
403 Forbidden
404 Not Found
405 Method Not Allowed
```

---

# 2. Query Parameters

Example:

```http
GET /get?item=laptop&status=learning HTTP/1.1
```

The query parameters are:

```text
item=laptop
status=learning
```

I practiced changing individual parameters and observing how the server's response changed.

This introduced an important testing principle:

> Change one variable at a time and observe the result.

---

# 3. POST Requests and Request Bodies

I learned that request data can also be placed in the HTTP request body.

Example:

```http
POST /post HTTP/1.1
Host: example.com
Content-Type: application/x-www-form-urlencoded

item=laptop&status=learning
```

The parameters here are in the request body rather than the URL query string.

I used Burp Suite Repeater to modify body parameters and observe how the server processed the changed input.

---

# 4. Burp Suite

I began using Burp Suite to inspect and manipulate HTTP traffic.

Basic workflow:

```text
Browser
   ↓
Burp Proxy
   ↓
HTTP Request
   ↓
Server
   ↓
HTTP Response
```

I practiced:

* Intercepting requests
* Inspecting headers
* Inspecting query parameters
* Inspecting request bodies
* Sending requests to Repeater
* Modifying parameters
* Forwarding modified requests
* Comparing responses

The main lesson was:

> Burp allows me to observe and modify HTTP requests before they reach the server.

---

# 5. Cookies and Sessions

I learned the difference between:

```http
Set-Cookie
```

and:

```http
Cookie
```

### Server → Browser

```http
Set-Cookie: session=abc123
```

The server tells the browser to store the cookie.

### Browser → Server

```http
Cookie: session=abc123
```

The browser sends the stored cookie back on applicable requests.

Conceptual session flow:

```text
Login
  ↓
Set-Cookie
  ↓
Browser stores session identifier
  ↓
Future request
  ↓
Cookie sent to server
  ↓
Server uses session information
```

I also built and tested a small local Python HTTP lab to observe this behavior.

---

# 6. Cookie Security Attributes

I studied the main cookie attributes relevant to web security.

### HttpOnly

Prevents normal client-side JavaScript access to the cookie.

```text
HttpOnly
→ JavaScript cannot normally read the cookie
```

### Secure

Restricts the cookie to secure HTTPS connections.

```text
Secure
→ browser sends the cookie only over secure connections (HTTPS)
```

### SameSite

Controls cookie behavior in cross-site request situations.

Main modes:

```text
Strict
Lax
None
```

### Domain

Controls which hostnames can receive the cookie.

### Path

Controls which URL paths can receive the cookie.

### Expires / Max-Age

Control how long the cookie remains valid.

Important distinction:

```text
Domain → Which host?
Path   → Which URL path?
```

---

# 7. Authentication vs Authorization

I learned the distinction:

```text
Authentication
→ Who are you?

Authorization
→ What are you allowed to access?
```

Example:

```text
Alice logs in
      ↓
Authentication succeeds
      ↓
Alice requests /admin
      ↓
403 Forbidden
      ↓
Authentication succeeded
Authorization failed
```

I also studied the difference between:

```text
401 → authentication is required or failed

403 → access is forbidden
```

---

# 8. Access Control

I practiced reasoning about object access.

Example:

```http
GET /profile?id=1001
```

Changing:

```text
id=1001
```

to:

```text
id=1002
```

and receiving another user's profile would indicate a potential access-control problem.

The important security question is:

> Does the application verify that the authenticated user is authorized to access the requested object?

This introduced the concepts of:

* Broken access control
* IDOR
* BOLA

---

# 9. SQL Fundamentals

I created a local SQLite database to understand how web applications can interact with databases.

Example table:

```text
users
------------------------
id | username | role
1  | alice    | user
2  | bob      | admin
3  | charlie  | user
```

I practiced:

```sql
SELECT
FROM
WHERE
AND
OR
INSERT
UPDATE
DELETE
```

Examples:

```sql
SELECT * FROM users;

SELECT * FROM users
WHERE username = 'alice';

INSERT INTO users (username, role)
VALUES ('david', 'user');

UPDATE users
SET role = 'admin'
WHERE username = 'david';

DELETE FROM users
WHERE username = 'david';
```

Important SQL concepts learned:

```text
SELECT  → read data
INSERT  → add data
UPDATE  → modify data
DELETE  → remove data
WHERE   → filter which rows are affected
AND     → all conditions must be true
OR      → at least one condition must be true
```

---

# 10. SQL and Web Applications

I learned how user-controlled HTTP input can eventually reach a database.

Conceptual flow:

```text
HTTP request
     ↓
Web application
     ↓
SQL query
     ↓
Database
     ↓
SQL result
     ↓
HTTP response
```

Example:

```http
GET /search?q=alice
```

The application may use the input to construct a query.

A vulnerable pattern can look conceptually like:

```python
query = "SELECT * FROM users WHERE username = '" + q + "'"
```

This mixes SQL structure with user-controlled input.

---

# 11. Parameterized Queries

I learned the basic security difference between string concatenation and parameterized queries.

### Vulnerable pattern

```python
query = "SELECT * FROM users WHERE username = '" + q + "'"
cursor.execute(query)
```

The user's input becomes part of the SQL text.

### Parameterized pattern

```python
query = "SELECT * FROM users WHERE username = ?"
cursor.execute(query, (q,))
```

The SQL structure remains fixed while the user's input is supplied separately as data.

Core lesson:

```text
String concatenation
→ user input can change SQL text

Parameterized query
→ user input is treated as a value
```

---

# 12. Tools Used

So far I have practiced with:

* Kali Linux
* Terminal
* curl
* Python
* SQLite
* Burp Suite
* Browser developer/network tools
* Local HTTP labs

---

# 13. What Comes Next

The next phase moves from fundamentals into practical web-security testing.

Planned work:

```text
PortSwigger Web Security Academy
        +
My own local practical assignments
        ↓
SQL Injection
Authentication
Access Control
XSS
Path Traversal
Command Injection
Other Web Vulnerabilities
```

I will document each practical exercise with:

```text
Objective
Environment
Request / Input
Observation
Testing
Result
Security Impact
Root Cause
Remediation
Retest
Lessons Learned
```

---

# 14. Current Status

This repository represents my **web-security foundation phase**.

I have completed the fundamentals needed to begin structured SQL injection training and practical web-security labs.

The next stage will focus less on memorizing concepts and more on:

```text
Observe
↓
Hypothesize
↓
Test
↓
Analyze
↓
Document
```

All testing will remain within my own lab environments or explicitly authorized training environments.

