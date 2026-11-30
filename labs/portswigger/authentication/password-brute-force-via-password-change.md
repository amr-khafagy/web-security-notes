
## Lab Objective

Exploit the password change functionality to brute-force the victim's current password.

---

# Initial Observations

## Login

### Successful Login

```text
Status Code: 302
```

### Failed Login

```text
Status Code: 200
```

Response message:

```text
Invalid username or password
```

---

# My Account

Authenticated users can:

- Update Email
    
- Change Password
    

Users should only be able to change **their own** password.

Known victim:

```text
carlos
```

---

# Direct Object Reference Test

Request:

```http
GET /my-account?id=wiener
```

Changed to:

```http
GET /my-account?id=carlos
```

Result:

```text
HTTP 302
Location: /login
```

Direct access to another user's account is not allowed.

---

# Password Change Behavior

## Incorrect Current Password

```text
username=wiener
current-password=123
```

Response:

```text
HTTP 302
```

---

## Correct Current Password

```text
username=wiener
current-password=peter
```

Response:

```text
HTTP 200
```

Password changed successfully.

---

## Username Changed

Changing:

```text
username=wiener
```

to

```text
username=carlos
```

still returns:

```text
HTTP 302
```

---

# Rate Limiting

## Login Endpoint

After three incorrect login attempts:

```text
You have made too many incorrect login attempts.
Please try again in 1 minute(s).
```

---

## Change Password Endpoint

No rate limiting was observed when the password confirmation fields did **not** match.

Example:

```text
new-password-1=test123
new-password-2=test321
```

This allows unlimited password guessing without triggering the login rate limiter.

---

# Exploitation

1. Login as your own user (`wiener`).
    
2. Capture the **Change Password** request.
    
3. Change the username parameter to:
    

```text
carlos
```

4. Send the request to **Intruder**.
    
5. Use a password wordlist as the payload for the `current-password` parameter.
    
6. Intentionally keep the new passwords different:
    

```text
new-password-1=test123
new-password-2=test321
```

This prevents the victim's password from actually being changed while still validating the supplied current password.

---

# Grep - Match

Configure **Grep - Match** in Intruder to search for:

```text
carlos
```

When the correct password is found, the response differs and contains evidence that identifies the valid password for the victim.

---

# Key Takeaways

- Login is protected by rate limiting, but the password change endpoint can still be abused.
    
- The application validates the supplied current password before checking whether the new passwords match.
    
- Using mismatched new passwords avoids changing the victim's password while still allowing password verification.
    
- Intruder with **Grep - Match** is an effective way to identify the successful response.