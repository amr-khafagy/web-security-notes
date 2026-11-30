## Lab Overview

**Vulnerability:** User Role Controlled by Request Parameter

**Category:** Vertical Privilege Escalation / Parameter-based Access Control

---

# Goal

Access the administrator panel and delete the user **Carlos**.

---

# Recon

The application provided valid credentials:

```text
Username: wiener
Password: peter
```

After authentication, the response contained the following cookie:

```http
Set-Cookie: Admin=false
```

This suggested that the application stored the user's privilege level in a client-controlled value.

---

# Testing

The account page contained the following request:

```http
GET /my-account?id=wiener
```

The request included a parameter indicating the user's role:

```text
Admin=false
```

Since this value was controlled by the client, it became a candidate for parameter manipulation.

---

# Exploitation

The parameter was modified:

Before:

```text
Admin=false
```

After:

```text
Admin=true
```

The application accepted the modified value and granted administrator privileges.

As an alternative demonstration, the value was modified directly in the browser:

```text
Developer Tools

↓

Application

↓

Cookies

↓

Admin=false

↓

Admin=true
```

After refreshing the application, access to the administrator panel became available.

The administrator endpoint:

```http
GET /admin
```

was now accessible, and the user **Carlos** was successfully deleted.

---

# Root Cause

The application trusted a client-controlled parameter to determine whether the user was an administrator.

Instead of retrieving the user's role from a trusted server-side source, it relied on a value that could be modified by anyone.

The application effectively performed:

```text
Admin=true

↓

Grant Admin Access
```

without validating the user's real permissions.

---

# Vulnerability Flow

Normal behavior:

```text
Login

↓

Admin=false

↓

Normal User
```

Attack:

```text
Change

Admin=false

↓

Admin=true

↓

Administrator

↓

Delete Carlos
```

---

# Why It Worked

The application stored authorization information on the client side.

Because the attacker controlled the value:

```text
Admin
```

changing it directly resulted in privilege escalation.

This is a classic **Parameter-based Access Control** vulnerability.

---

# Testing Methodology

When testing similar applications:

1. Inspect cookies.
    

Look for:

```text
Admin

Role

isAdmin

Privilege

Access

Permission
```

2. Inspect request parameters.
    
3. Test changing values:
    

```text
false → true

0 → 1

user → admin
```

4. Replay the request using Burp Repeater.
    
5. Verify whether administrative functionality becomes accessible.
    

---

# Impact

An attacker may be able to:

- Gain administrator privileges.
    
- Access restricted functionality.
    
- Delete or modify users.
    
- Change application settings.
    
- Fully compromise the application.
    

---

# Prevention

- Never store roles or permissions in client-controlled parameters or cookies.
    
- Retrieve user roles from the server or a trusted session.
    
- Perform server-side authorization checks for every privileged request.
    
- Ignore any privilege-related values supplied by the client.
    

---

# Key Takeaways

- Client-controlled parameters must never determine user privileges.
    
- Cookies are not trusted sources for authorization.
    
- Always inspect cookies and request parameters for role-related values.
    
- Authorization decisions must always be enforced on the server.