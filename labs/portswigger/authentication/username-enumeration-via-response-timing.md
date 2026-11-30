
## Lab Objective

Enumerate a valid username by measuring response times while bypassing IP-based brute-force protection.

---

# Attack Strategy

- **Attack Type:** Sniper
    
- **Payload:** Username list
    
- **Password:** Fixed incorrect password
    

```text
username=§USER§
password=121212
```

The password **121212** is intentionally incorrect for every request. The goal is only to determine whether the username exists.

---

# Baseline Responses

### Invalid Username

```text
Status Code : 200
Response Length : 3353 bytes
Response Time : ~199 ms
```

---

### Valid Username + Incorrect Password

```text
Status Code : 200
Response Length : 3440 bytes
Response Time : ~257 ms
```

Observation:

- The response body is almost identical.
    
- The response length is slightly larger.
    
- The response time is noticeably longer because the application performs password verification for existing users.
    

---

### Successful Login

```text
Status Code : 302
Response Length : 188 bytes
```

Redirects to:

```text
/my-account
```

---

# IP-Based Brute-Force Protection

After **3 failed login attempts**, the application blocks further requests.

Error message:

```text
You have made too many incorrect login attempts.
Please try again in 30 minute(s).
```

---

# Bypass

Add the following header:

```http
X-Forwarded-For: <random value>
```

Example:

```http
X-Forwarded-For: 1
X-Forwarded-For: 2
X-Forwarded-For: 3
...
```

Changing the value for every request makes the application treat each request as coming from a different IP address, bypassing the rate limit.

---

# Burp Intruder Configuration

### Attack Type

```text
Sniper
```

### Payload Position

```text
username=§USER§
password=121212
```

### Payload

- Username list
    

---

# Response Analysis

Enable the following columns in Intruder:

- Response received
    
- Response completed
    

Look for the username whose response time is **consistently** higher than the others.

Do **not** rely on a single slow response.

Repeat the request several times in Repeater to confirm that the timing difference is consistent.

---

# Workflow

1. Use Sniper with the username wordlist.
    
2. Keep the password fixed (`121212`).
    
3. Add the `X-Forwarded-For` header to bypass the IP limit.
    
4. Compare response timings.
    
5. Identify the username with consistently higher response time.
    
6. Brute-force the password for that username.
    

---

# Key Takeaways

- Response timing can reveal valid usernames even when error messages are identical.
    
- Compare timing across multiple requests to eliminate network jitter.
    
- `X-Forwarded-For` can bypass IP-based rate limiting when the application trusts this header.
    
- A successful login is identified by:
    
    - **HTTP 302**
        
    - **188-byte response**
        
    - Redirect to **`/my-account`**