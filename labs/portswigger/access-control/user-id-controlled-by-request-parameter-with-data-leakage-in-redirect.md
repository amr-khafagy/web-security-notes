## Lab Overview

**Vulnerability:** User ID Controlled by Request Parameter with Data Leakage in Redirect

**Category:** Horizontal Privilege Escalation / IDOR

---

# Goal

Obtain **Carlos's API Key** to solve the lab.

---

# Recon

The application provided valid credentials:

```text
Username: wiener
Password: peter
```

The account page was accessed:

```http
GET /my-account?id=wiener
```

The request contained a user-controlled parameter:

```text
id=wiener
```

This parameter determined which user's account information was displayed.

---

# Testing

The `id` parameter was modified.

Original request:

```http
GET /my-account?id=wiener
```

Modified request:

```http
GET /my-account?id=carlos
```

The application accepted the modified request and returned Carlos's account information.

The response exposed Carlos's API Key, which was then used to solve the lab.

---

# Root Cause

The application trusted the value of the `id` parameter without verifying that it belonged to the authenticated user.

The application performed authentication but failed to enforce object-level authorization.

Although the lab title mentions **"Data Leakage in Redirect"**, sensitive information was still disclosed after following the application's redirect flow.

---

# Vulnerability Flow

Normal flow:

```text
Login as Wiener
        |
        ↓
GET /my-account?id=wiener
        |
        ↓
Wiener's Account
```

Attack:

```text
Login as Wiener
        |
        ↓
Change id parameter
        |
        ↓
GET /my-account?id=carlos
        |
        ↓
Carlos's Account
        |
        ↓
Carlos's API Key
```

---

# Why It Worked

The server assumed that the user-controlled `id` parameter identified the account that should be returned.

It never verified whether:

```text
Authenticated User

=

Requested User
```

As a result, any authenticated user could access another user's account simply by changing the parameter.

---

# Testing Methodology

When testing similar vulnerabilities:

1. Login using a normal user account.
    
2. Locate requests containing identifiers such as:
    

```text
id
user
username
account
profile
user_id
```

3. Replace the identifier with another user's identifier.
    

Example:

```http
GET /my-account?id=wiener
```

↓

```http
GET /my-account?id=carlos
```

4. Observe whether another user's information is returned.
    
5. Pay attention to redirects (`302 Found`), as sensitive data may be disclosed after the redirect chain is followed.
    

---

# Impact

An attacker may be able to:

- View another user's account.
    
- Extract API keys.
    
- Access confidential information.
    
- Perform unauthorized actions as another user.
    

---

# Prevention

- Enforce server-side authorization for every request.
    
- Verify ownership before returning account data.
    
- Never rely on client-controlled identifiers.
    
- Avoid leaking sensitive information through redirects or redirect destinations.
    

---

# Key Takeaways

- User-controlled identifiers must always be validated.
    
- Authentication alone is not sufficient; authorization is required.
    
- Following redirects is important during testing because sensitive data may be exposed after the redirect.
    
- IDOR vulnerabilities can exist even when the application uses redirects.