## Lab Overview

**Vulnerability:** Unprotected Admin Functionality

**Category:** Vertical Privilege Escalation / Broken Access Control

---

# Goal

Gain access to the administrator interface and delete the user **carlos**.

---

# Recon

Initial attempt:

```http
GET /admin
```

Response:

```http
HTTP/1.1 404 Not Found
```

The default admin path did not exist.

---

# Discovery

Checked the application's `robots.txt` file:

```http
GET /robots.txt
```

Response:

```text
Disallow: /administrator-panel
```

The `robots.txt` file disclosed the location of a hidden administrative interface.

---

# Exploitation

Visited the discovered endpoint:

```http
GET /administrator-panel
```

The admin panel was accessible **without any authorization checks**.

From the admin interface:

- Deleted the user **carlos**.
    

The lab was solved successfully.

---

# Root Cause

The application attempted to hide the administrator interface by placing it at an uncommon URL.

However, **security relied only on obscurity** (hiding the URL), and no server-side authorization was enforced.

Anyone who knew or discovered the endpoint could access the admin functionality.

---

# Why It Worked

The application:

- Exposed the admin URL through `robots.txt`.
    
- Did not verify whether the current user was an administrator.
    
- Allowed direct access to privileged functionality.
    

This resulted in **Vertical Privilege Escalation**.

---

# Key Indicators

- `/admin` returned **404 Not Found**.
    
- `robots.txt` revealed another administrative path.
    
- The discovered endpoint was accessible without authentication or authorization.
    

---

# Testing Methodology

When testing for unprotected admin functionality:

1. Check common admin paths:
    
    - `/admin`
        
    - `/administrator`
        
    - `/admin-panel`
        
    - `/manage`
        
2. Inspect:
    
    - `robots.txt`
        
    - JavaScript files
        
    - HTML source code
        
    - Burp Suite Site Map
        
3. Attempt to access discovered endpoints as a low-privileged or unauthenticated user.
    
4. Verify whether sensitive functionality is accessible without proper authorization.
    

---

# Impact

An attacker may be able to:

- Access the administrator panel.
    
- Delete users.
    
- Modify application settings.
    
- Create administrator accounts.
    
- Fully compromise the application.
    

---

# Prevention

- Never rely on hidden or unpredictable URLs for security.
    
- Enforce server-side authorization checks on every administrative endpoint.
    
- Restrict access based on user roles and permissions.
    
- Avoid exposing sensitive paths through publicly accessible files such as `robots.txt`.
    

---

# Key Takeaways

- Hidden URLs are **not** a security control.
    
- `robots.txt` may reveal sensitive endpoints.
    
- Always verify authorization on the server, even for secret or uncommon URLs.
    
- Security through obscurity should never replace proper access control.