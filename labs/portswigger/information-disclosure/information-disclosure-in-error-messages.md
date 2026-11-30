## 🎯 Lab Objective

The application exposes **verbose error messages** that reveal information about the technology/framework used by the server.

**Goal:** Identify the vulnerable version of the third-party framework and submit the version number.

---

## 🧠 Theory

Verbose error messages can disclose sensitive information such as:

- Programming language
    
- Framework name
    
- Framework version
    
- Internal class names
    
- File paths
    
- Stack traces
    
- Database information
    
- Server configuration
    

This information can help an attacker identify the exact technology and version being used, then search for known vulnerabilities affecting that version.

---

## 🔎 Step 1 — Test the Normal Request

The normal product request works:

```http
GET /product?productId=1 HTTP/2
```

Response:

```http
HTTP/2 200 OK
```

This indicates that the application expects `productId` to be a valid numeric value.

---

## 💥 Step 2 — Trigger an Error

Change the parameter to a non-numeric value:

```http
GET /product?productId=abc HTTP/2
```

The server responds with:

```http
HTTP/2 500 Internal Server Error
```

The important part of the response is:

```text
Internal Server Error:
java.lang.NumberFormatException:
For input string: "abc"
```

And the stack trace contains:

```text
at java.base/java.lang.NumberFormatException.forInputString(NumberFormatException.java:67)
```

---

## 🧩 Step 3 — Identify the Technology

From:

```text
java.lang.NumberFormatException
```

we can determine that the backend is using **Java**.

However, Java itself is **not the framework**.

The important clue is the additional information exposed in the verbose error/stack trace, which identifies:

```text
Apache Struts 2
```

---

## 🎯 Step 4 — Identify the Vulnerable Version

The error information reveals that the application is using:

```text
Apache Struts 2.3.31
```

Therefore:

|Information|Value|
|---|---|
|Language|Java|
|Framework|Apache Struts 2|
|Version|2.3.31|

### Lab Answer

```text
2.3.31
```

---

## 🧪 Burp Suite Methodology

The workflow for this type of vulnerability is:

```text
Normal Request
      ↓
Understand Expected Input
      ↓
Send Invalid Input
      ↓
Trigger 4xx/5xx Error
      ↓
Inspect Error Message
      ↓
Read Stack Trace
      ↓
Identify Technology
      ↓
Identify Framework
      ↓
Identify Version
      ↓
Research Known Vulnerabilities
```

---

## 🔬 What Should I Look For?

When testing an application, pay attention to error responses containing:

### Java

```text
java.lang.
javax.
org.springframework.
org.apache.
```

### PHP

```text
Fatal error
Warning
Notice
Stack trace
```

### .NET

```text
System.
Microsoft.AspNetCore.
System.Web.
```

### Python

```text
Traceback (most recent call last):
```

### Node.js

```text
Error:
at ...
node_modules/
```

---

## 🚨 Why Is This Information Disclosure?

The application should normally return a generic error such as:

```http
HTTP/2 500 Internal Server Error
```

without exposing internal implementation details.

Instead, the application reveals:

```text
java.lang.NumberFormatException
```

and framework/version information.

This creates an **Information Disclosure** vulnerability.

The version information can then be used to determine whether the framework is affected by known vulnerabilities.

---

## 🧠 Important Distinction

Don't confuse these three things:

```text
Java
 ↓
Programming Language / Runtime

Apache Struts
 ↓
Web Framework

2.3.31
 ↓
Framework Version
```

So when the lab asks:

> What version of the third-party framework is being used?

The answer is **not**:

```text
Java
```

and not:

```text
Apache
```

It is:

```text
2.3.31
```

---

## 🛡️ Prevention

Applications should avoid exposing detailed errors to users in production.

Instead of:

```text
Internal Server Error:
java.lang.NumberFormatException:
...
org.apache...
...
```

return something generic:

```text
Internal Server Error
```

Detailed stack traces should be:

- Logged internally
    
- Accessible only to developers/administrators
    
- Disabled in production
    
- Replaced with generic error pages
    

---

## 🧠 Bug Bounty Takeaway

When you see a `500 Internal Server Error`, **don't immediately move on**.

A `500` can be a valuable information source.

Try carefully changing parameters with invalid input:

```text
abc
'
"
{}
[]
-1
999999999999999999999
null
```

Then inspect the response for:

```text
Stack traces
Class names
Framework names
Version numbers
File paths
Database errors
Internal endpoints
```

### Core mindset

> **An error is not just an error — it can be a technology fingerprint.**

---

## 🔥 Lab Summary

**Endpoint:**

```http
GET /product?productId=abc
```

**Response:**

```text
500 Internal Server Error
```

**Information leaked:**

```text
java.lang.NumberFormatException
```

**Technology:**

```text
Java
```

**Framework:**

```text
Apache Struts 2
```

**Version:**

```text
2.3.31
```

**Submitted answer:**

```text
2.3.31
```

---

## 🔗 Related Concepts

- Information Disclosure
    
- Verbose Error Messages
    
- Stack Traces
    
- Technology Fingerprinting
    
- Framework Enumeration
    
- Version Enumeration
    
- Security Misconfiguration
    
- Error Handling