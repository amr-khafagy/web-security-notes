## Lab Overview

**Vulnerability:** User ID Controlled by Request Parameter with Unpredictable User IDs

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

After logging in, the account page was accessed:

```http
GET /my-account?id=55089ce3-f19a-4629-bbaa-d057cae35e55
```

The `id` parameter contained a UUID instead of a predictable numeric identifier.

Example:

```text
55089ce3-f19a-4629-bbaa-d057cae35e55
```

Since UUIDs are unpredictable, directly guessing another user's identifier was not practical.

---

# Recon for Data Leakage

While exploring the application, another endpoint was discovered:

```http
GET /blogs?userId=55089ce3-f19a-4629-bbaa-d057cae35e55
```

The blog pages exposed the UUID of the post owner.

Browsing the blog posts revealed a post created by **Carlos**.

The page disclosed Carlos's UUID.

---

# Exploitation

The UUID in the account request was replaced.

Original:

```http
GET /my-account?id=<Wiener_UUID>
```

Modified:

```http
GET /my-account?id=<Carlos_UUID>
```

The application returned Carlos's account page.

Carlos's API Key was disclosed and used to complete the lab.

---

# Root Cause

The application attempted to protect user accounts by replacing sequential IDs with UUIDs.

However, the UUIDs were publicly exposed through another endpoint.

The server trusted the supplied UUID without verifying that it belonged to the authenticated user.

The application checked:

```text
User is authenticated
```

But failed to verify:

```text
Does this UUID belong to the logged-in user?
```

---

# Vulnerability Flow

Normal behavior:

```text
Login as Wiener
        |
        ↓
Receive Wiener's UUID
        |
        ↓
Access Wiener's Account
```

Attack:

```text
Find Carlos's UUID

↓

Replace UUID

↓

Access Carlos's Account

↓

Extract API Key
```

---

# Why UUIDs Didn't Protect the Application

UUIDs make identifiers difficult to guess.

However, they do **not** provide authorization.

If an attacker obtains another user's UUID from any public location, the application remains vulnerable.

Security should rely on authorization checks, not unpredictable identifiers.

---

# Testing Methodology

When testing similar applications:

1. Identify object identifiers (UUIDs).
    
2. Search for UUID disclosure in:
    

- Blog posts
    
- User profiles
    
- Comments
    
- APIs
    
- JavaScript
    
- HTML source
    
- Public resources
    

3. Replace your UUID with another user's UUID.
    
4. Observe whether another user's data is returned.
    

---

# Impact

An attacker may be able to:

- Access another user's account.
    
- View confidential information.
    
- Extract API keys.
    
- Access sensitive resources.
    
- Compromise user privacy.
    

---

# Prevention

- Never rely on UUIDs as an authorization mechanism.
    
- Verify object ownership on every request.
    
- Avoid exposing internal identifiers in public pages when unnecessary.
    
- Implement server-side authorization checks before returning user data.
    

---

# Key Takeaways

- UUIDs prevent easy guessing but do **not** prevent IDOR.
    
- Public data leakage can expose otherwise unpredictable identifiers.
    
- Authorization must always verify object ownership.
    
- Any exposed identifier should be treated as attacker-controlled.