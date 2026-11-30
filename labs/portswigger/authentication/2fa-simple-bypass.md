
## Lab Objective

Bypass the two-factor authentication process and access the victim's account without completing OTP verification.

---

# Initial Observations

Two accounts are available:

- `wiener` → Username, password, and email (OTP accessible).
    
- `carlos` → Username and password only.
    

---

# Authentication Flow

1. Login with username and password.
    
2. Redirect to:
    

```text
/login2
```

3. Enter the OTP.
    
4. Redirect to:
    

```text
/my-account
```

---

# OTP Behavior

- Incorrect OTP → **HTTP 200**
    
- Reusing the same OTP → **HTTP 500**
    
- OTPs are **single-use** and bound to the authenticated user.
    

Testing `wiener`'s OTP with `carlos` failed, confirming that OTP validation is implemented correctly.

---

# Exploitation

After logging in as `carlos` (username and password only), the application redirected to the 2FA page.

Instead of submitting an OTP, I manually requested:

```http
GET /my-account?id=carlos
```

using the same authenticated session.

The server returned Carlos's account without requiring the second authentication factor.

---

# Root Cause

The application creates an authenticated session immediately after validating the username and password.

Protected resources do not verify whether the user has successfully completed the 2FA step, allowing direct access to authenticated pages.

---

# Impact

An attacker with valid username and password can completely bypass two-factor authentication and take over the victim's account.

---

# Key Takeaways

- 2FA must be enforced before granting access to protected resources.
    
- Every authenticated endpoint should verify that the user has successfully completed the 2FA process.
    
- Creating a fully authenticated session before OTP verification leads to a complete 2FA bypass.