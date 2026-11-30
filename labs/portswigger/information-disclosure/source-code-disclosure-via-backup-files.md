## 🎯 Lab Objective

This lab leaks the application's **source code through backup files stored in a hidden directory**.

**Goal:** Identify and submit the **database password** that is hard-coded in the leaked source code.

---

# 🧠 Theory

Developers sometimes create backup copies of source-code files during development.

For example:

```text
ProductTemplate.java
ProductTemplate.java.bak
ProductTemplate.java.old
ProductTemplate.java~
```

If these backup files are stored inside a web-accessible directory, the web server may serve them as normal static files.

Instead of executing the source code, the server returns the **raw source code**.

This can expose:

- Database credentials
    
- API keys
    
- Secret keys
    
- Internal endpoints
    
- File paths
    
- Business logic
    
- Authentication logic
    
- Internal configuration
    

This vulnerability is commonly classified as:

**Information Disclosure → Source Code Disclosure**

---

# 🔎 Step 1 — Inspect the Application

Start with normal application requests and inspect the responses.

For example:

```http
GET / HTTP/2
```

In this lab, there was no obvious reference to the backup directory in the page source.

This is important because:

> Not every hidden directory will be directly referenced by the application.

Sometimes you need to perform additional endpoint discovery.

---

# 🔍 Step 2 — Discover the Hidden Directory

During endpoint discovery, try common directory names related to development and backups.

Examples:

```text
backup
backups
old
archive
dev
test
```

In this lab, requesting:

```http
GET /backup/ HTTP/2
```

was successful.

This revealed that the application contains a web-accessible:

```text
/backup/
```

directory.

---

# 📂 Step 3 — Identify Backup Files

Once the `/backup/` directory is discovered, look for files that appear to be source-code backups.

The important file discovered in this lab was:

```text
/backup/ProductTemplate.java.bak
```

The `.bak` extension is a strong indicator that this is a backup copy of the original source file.

---

# 💥 Step 4 — Request the Backup File

Request the file directly:

```http
GET /backup/ProductTemplate.java.bak HTTP/2
```

The server returns the file successfully.

Instead of executing the Java source code, the server exposes the **raw source code**.

This is the core of the vulnerability.

---

# 🧩 Why Does the Backup File Leak Source Code?

Normally, an application might execute a source file as part of the application.

For example:

```text
ProductTemplate.java
        ↓
Application
        ↓
Executed / compiled
        ↓
User receives normal response
```

But the backup file:

```text
ProductTemplate.java.bak
```

is not treated as an executable source file.

The web server can therefore return it as a normal file:

```text
ProductTemplate.java.bak
        ↓
Web Server
        ↓
Raw source code
        ↓
Attacker
```

---

# 🔐 Step 5 — Search the Source Code

Once the source code is exposed, don't read every line manually.

Search for sensitive keywords:

```text
password
passwd
db
database
secret
key
username
credential
mysql
postgres
jdbc
connection
```

In this lab, the leaked source code contained the **database credentials**, including the database password.

The password was hard-coded inside the source code.

---

# 🎯 Lab Solution

The attack chain was:

```text
Hidden Directory
       ↓
/backup/
       ↓
ProductTemplate.java.bak
       ↓
Source Code Disclosure
       ↓
Hard-coded Database Password
       ↓
Submit Password
```

The important endpoint was:

```text
/backup/ProductTemplate.java.bak
```

The leaked Java source contained the database password required to solve the lab.

---

# 🧪 Burp Suite Methodology

A practical workflow for this vulnerability:

```text
1. Browse the application
        ↓
2. Inspect responses
        ↓
3. Look for hidden directories
        ↓
4. Try common backup/development directories
        ↓
5. Enumerate files
        ↓
6. Look for backup extensions
        ↓
7. Request suspicious files
        ↓
8. Check whether source code is exposed
        ↓
9. Search source for secrets
        ↓
10. Validate the exposed credential
```

---

# 📁 Interesting Backup Extensions

When testing for source-code disclosure, look for:

```text
.bak
.backup
.old
.save
~
.orig
.copy
.tmp
```

Examples:

```text
index.php.bak
config.php.old
application.java.bak
database.php~
web.config.backup
```

---

# 🔎 Interesting Directories

Common places worth checking during authorized testing:

```text
/backup/
/backups/
/old/
/archive/
/temp/
/tmp/
/dev/
/test/
/debug/
```

These are **candidate locations**, not guaranteed paths.

The correct approach is to combine directory discovery with information gathered from the target.

---

# 🚨 What Can Source Code Disclosure Expose?

A leaked source file can contain much more than the database password.

### Credentials

```text
DB_USERNAME
DB_PASSWORD
API_KEY
SECRET_KEY
```

### Internal infrastructure

```text
localhost
internal-api
database.internal
```

### Application logic

```text
Authentication logic
Authorization checks
Password reset logic
Business logic
```

### Sensitive endpoints

```text
/admin
/internal
/debug
/api/internal
```

### Security-sensitive implementation details

```text
JWT secrets
Encryption keys
Hard-coded credentials
Internal tokens
```

---

# 🧠 Important Lesson

Don't stop when you find:

```text
/backup/
```

The directory itself may not contain the vulnerability.

The real chain is:

```text
/backup/
    ↓
Backup file
    ↓
Source code
    ↓
Sensitive information
```

The impact becomes much more important when the leaked source contains secrets or credentials.

---

# 🛡️ Prevention

Developers should:

- Never store backup files inside web-accessible directories.
    
- Remove `.bak`, `.old`, `.backup`, and temporary files before deployment.
    
- Configure the web server to prevent access to source files.
    
- Keep source code outside the web root when possible.
    
- Store secrets in secure secret-management systems.
    
- Never hard-code database passwords in source code.
    
- Use environment variables or a dedicated secrets manager.
    
- Restrict access to development and backup directories.
    

For example, avoid:

```java
String dbPassword = "SuperSecretPassword";
```

Instead, credentials should be managed outside the source code and injected securely at runtime.

---

# 🧠 Bug Bounty Takeaway

When performing authorized web testing, **source-code backup files are high-value targets**.

If you discover:

```text
.bak
.old
.backup
~
.orig
```

don't immediately ignore them.

Ask:

> **What was this file originally?**

If it is a source file, the next question is:

> **What sensitive information does the source code contain?**

Then search for:

```text
password
secret
key
token
credential
api
database
```

---

# ⚡ Quick Checklist

-  Inspect the application's responses.
    
-  Look for hidden directories.
    
-  Try common backup directories when appropriate.
    
-  Enumerate files inside discovered directories.
    
-  Look for backup extensions.
    
-  Request suspicious backup files.
    
-  Check whether raw source code is returned.
    
-  Search the source for credentials.
    
-  Search for API keys and secrets.
    
-  Search for database configuration.
    
-  Determine the security impact.
    

---

# 📝 Lab Summary

### Hidden directory

```text
/backup/
```

### Discovered backup file

```text
/backup/ProductTemplate.java.bak
```

### Vulnerability

```text
Source Code Disclosure via Backup Files
```

### Leaked information

```text
Database credentials
```

### Sensitive value required by the lab

```text
Database Password
```

### Root Cause

```text
A backup copy of the application's source code
was stored in a web-accessible directory.
```

### Main Lesson

> **Backup files are still source code. If the web server can serve them, an attacker may be able to read the application's implementation and extract secrets from it.**

---

# 🔗 Related Concepts

- Information Disclosure
    
- Source Code Disclosure
    
- Backup Files
    
- Hidden Directories
    
- Sensitive Data Exposure
    
- Hard-coded Credentials
    
- Secret Management
    
- Directory Enumeration
    
- Security Misconfiguration