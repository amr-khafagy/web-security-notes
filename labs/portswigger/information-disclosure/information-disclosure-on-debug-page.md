## 🎯 Lab Objective

This lab contains a **debug page** that discloses sensitive information about the application.

**Goal:** Obtain and submit the value of the `SECRET_KEY` environment variable.

---

## 🧠 Theory

Debug pages are usually created to help developers troubleshoot applications during development.

They may expose information such as:

- Environment variables
    
- Application configuration
    
- Server information
    
- PHP configuration
    
- Loaded modules
    
- File paths
    
- Database configuration
    
- Framework information
    
- Internal application details
    
- Secrets and API keys
    

If a debug page is accessible to an attacker in production, it can result in serious **Information Disclosure**.

The important idea is:

> **Never assume that a hidden debug page is actually inaccessible.**

---

# 🔎 Step 1 — Identify a Normal Endpoint

Start by requesting a normal application endpoint:

```http
GET /product?productId=1 HTTP/2
```

The request returns a successful response.

This tells us that the application is functioning normally.

---

# 🔍 Step 2 — Inspect the HTML Source

While inspecting the response, look for:

- HTML comments
    
- Hidden links
    
- Developer comments
    
- Debug references
    
- Internal endpoints
    
- Administrative functionality
    

In this lab, the response contains:

```html
<!-- <a href=/cgi-bin/phpinfo.php>Debug</a> -->
```

Although the link is inside an HTML comment, the endpoint itself is still present in the source.

The important endpoint is:

```text
/cgi-bin/phpinfo.php
```

---

# 🧪 Step 3 — Check the Root Page

The same debug reference can also be found in:

```http
GET / HTTP/2
```

Response:

```html
<!-- <a href=/cgi-bin/phpinfo.php>Debug</a> -->
```

This is a strong indication that the application contains a debug page that may still be accessible.

---

# 🚪 Step 4 — Access the Debug Page

Request the discovered endpoint directly:

```http
GET /cgi-bin/phpinfo.php HTTP/2
```

The server returns the PHP information page.

This page exposes a large amount of information about the server and application environment.

---

# 🔎 Step 5 — Search for Sensitive Information

Instead of manually reading the entire page, search the response for:

```text
SECRET_KEY
```

The debug page exposes the environment variable:

```text
SECRET_KEY = <value>
```

The exact value is then submitted to the lab.

---

# 🧩 Why Did This Work?

The application attempted to hide the debug link by placing it inside an HTML comment:

```html
<!-- <a href=/cgi-bin/phpinfo.php>Debug</a> -->
```

However, HTML comments only hide content from **normal visual rendering**.

They do **not** remove the content from the HTTP response.

An attacker can still:

1. View the page source.
    
2. Search the response.
    
3. Discover hidden endpoints.
    
4. Request the endpoint directly.
    

So:

```text
Hidden from UI
      ≠
Inaccessible
```

---

# 🔬 Burp Suite Methodology

A useful workflow when testing for debug information disclosure:

```text
Request Page
     ↓
Inspect Response
     ↓
Search HTML Comments
     ↓
Search Hidden Links
     ↓
Look for Debug/Admin/Dev Endpoints
     ↓
Request Discovered Endpoint
     ↓
Inspect Response
     ↓
Search for Secrets
```

Useful keywords to search for:

```text
debug
phpinfo
admin
dev
test
internal
config
environment
env
secret
key
token
password
api_key
```

---

# 🚨 Information Disclosure

The vulnerability exists because a debug page intended for developers is accessible to an unauthorized user.

The page exposes sensitive application information, including:

```text
SECRET_KEY
```

This is an example of:

**Information Disclosure → Debug Information Exposure**

---

# 🛡️ Prevention

Debug functionality should never be publicly accessible in production.

Developers should:

- Disable debug pages in production.
    
- Remove debug links and developer comments.
    
- Restrict debugging endpoints to authorized users.
    
- Never expose environment variables through web pages.
    
- Never expose secrets in diagnostic pages.
    
- Use proper access controls.
    
- Separate development and production configurations.
    

For example, instead of exposing:

```text
SECRET_KEY=xxxxxxxx
```

the production application should never return the secret to the client at all.

---

# 🧠 Bug Bounty Takeaway

When performing reconnaissance or testing a web application, **always inspect the raw HTTP response**.

Don't only look at what the browser renders.

Check for:

```html
<!-- hidden comments -->
```

```html
<!-- hidden links -->
```

```html
<script>
```

```text
debug endpoints
```

```text
development endpoints
```

```text
configuration information
```

A useful mindset is:

> **If the server sends it to the client, the attacker can potentially see it.**

---

# ⚡ Quick Checklist

When looking for exposed debug information:

-  Inspect HTML source.
    
-  Search HTML comments.
    
-  Search for `debug`.
    
-  Search for `phpinfo`.
    
-  Look for development endpoints.
    
-  Look for configuration pages.
    
-  Check discovered endpoints directly.
    
-  Search responses for secrets.
    
-  Search for environment variables.
    
-  Check whether debug functionality is accessible without authentication.
    

---

# 📝 Lab Summary

### Normal request

```http
GET /product?productId=1 HTTP/2
```

Returns successfully.

### Discovered hidden debug link

```html
<!-- <a href=/cgi-bin/phpinfo.php>Debug</a> -->
```

### Debug endpoint

```http
GET /cgi-bin/phpinfo.php HTTP/2
```

### Sensitive information

```text
SECRET_KEY
```

### Vulnerability

```text
Information disclosure through an exposed debug page
```

### Root Cause

```text
Debug functionality was accessible to unauthorized users.
```

### Main Lesson

```text
Hidden endpoint ≠ Protected endpoint
```

A page hidden inside an HTML comment can still be discovered and accessed directly.

---

# 🔗 Related Concepts

- Information Disclosure
    
- Debug Information
    
- Debug Pages
    
- PHP `phpinfo()`
    
- HTML Comments
    
- Hidden Endpoints
    
- Environment Variables
    
- Secret Exposure
    
- Security Misconfiguration
    
- Sensitive Information Exposure