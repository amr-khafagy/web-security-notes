
## Lab Objective

Exploit a weakness in the Two-Factor Authentication flow to gain access to the victim's account.

---

# Users

- **wiener**
    
    - Username
        
    - Password
        
    - Email access (OTP)
        
- **carlos**
    
    - Username only
        

---

# Authentication Flow

The login process contains four main requests:

1. `POST /login`
    
2. `GET /login2`
    
3. `POST /login2`
    
4. `GET /my-account`
    

---

# Recon & Observations

## 1. Login Request

After successful login:

```http
POST /login
```

The response contains:

```http
Set-Cookie: verify=wiener
Set-Cookie: session=<value>
```

Observation:

- The `verify` cookie is used during the 2FA process.
    
- It appears to identify the user who is completing the OTP verification.
    

---

## 2. Testing Verify Cookie

The `verify` cookie was tested by changing:

```text
verify=wiener
```

to:

```text
verify=carlos
```

Result:

- The request returned `HTTP 200`.
    
- No OTP was received for Carlos because there was no access to Carlos's email.
    

Observation:

- The application trusts the client-controlled `verify` cookie during the 2FA flow.
    

---

## 3. Session Handling Test

Tested `/login2` without the session cookie:

```http
Cookie: verify=wiener
```

Result:

- The endpoint still responded normally.
    

Observation:

- The 2FA verification flow is not strongly bound to the authenticated session.
    

---

# OTP Brute Force Testing

## Rate Limiting Test

Tested multiple OTP verification attempts on:

```http
POST /login2
```

Result:

- No effective rate limiting was found.
    
- No account lockout occurred.
    
- No delay mechanism was implemented.
    

Observation:

- The application allows unlimited OTP verification attempts.
    

---

## Exploitation

The OTP format:

```
4 digits
```

Possible values:

```
0000 - 9999
```

Because there is:

- No rate limiting.
    
- No lockout.
    
- Short OTP length.
    

The OTP can be brute-forced.

Steps:

1. Capture:
    

```http
POST /login2
```

2. Send the request to Burp Intruder.
    
3. Select:
    

```
Attack type: Sniper
```

4. Mark:
    

```text
mfa-code
```

as the payload position.

5. Use a number payload:
    

```
0000-9999
```

6. Analyze responses and find the successful OTP request.
    
7. The successful response returns a valid session.
    
8. Use the new session to access the account and solve the lab.
    

---

# Vulnerability Root Cause

The application has broken 2FA implementation because:

- OTP verification is not properly protected.
    
- No brute-force protection exists.
    
- OTP uses only 4 digits.
    
- Verification state relies on a client-controlled cookie (`verify`).
    
- The OTP process is not strongly tied to the user's authenticated session.
    

---

# Impact

An attacker who obtains a valid username can:

- Brute-force the OTP.
    
- Bypass the second authentication factor.
    
- Gain unauthorized access to the victim's account.
    

---

# Key Takeaways

During 2FA testing always check:

- Is the OTP length strong enough?
    
- Is there rate limiting?
    
- Is there account lockout?
    
- Is OTP tied to the correct session?
    
- Are authentication states controlled by the server or the client?