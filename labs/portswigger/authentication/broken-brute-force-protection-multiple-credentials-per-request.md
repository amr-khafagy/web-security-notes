
## Lab Objective

Exploit a flawed brute-force protection mechanism by sending multiple password guesses within a single HTTP request.

---

# Vulnerability

The application applies brute-force protection based on the **number of HTTP requests**, not the number of authentication attempts contained within each request.

As a result, an attacker can include multiple credentials in a single request and bypass the rate limit.

---

# Initial Observations

- Login endpoint accepts **JSON** data.
    
- Request example:
    

```http
POST /login HTTP/2
Content-Type: application/json

{
    "username":"carlos",
    "password":"peter"
}
```

- Normal login behavior:
    
    - Successful login → **HTTP 302**
        
    - Failed login → **HTTP 200** (or an error message)
        

---

# Exploitation

Instead of sending one password per request:

```text
Request 1 -> password1
Request 2 -> password2
Request 3 -> password3
```

Send multiple password guesses inside a **single HTTP request** (according to the JSON structure accepted by the application).

This allows many password attempts while consuming only one request from the server's rate limiter.

---

# Burp Suite

- Intercept the login request.
    
- Send it to **Repeater**.
    
- Modify the JSON body to include multiple password attempts.
    
- Observe the response for a successful authentication.
    

---

# Success Indicators

- **HTTP 302**
    
- Redirect to:
    

```text
/my-account
```

or any response indicating successful authentication.

---

# Root Cause

The server counts:

```text
HTTP Requests
```

instead of counting:

```text
Authentication Attempts
```

This enables an attacker to bypass brute-force protection by batching multiple credentials into one request.

---

# Key Takeaways

- Brute-force protection should count **authentication attempts**, not only HTTP requests.
    
- APIs that accept multiple credentials in a single request must validate and rate-limit each credential independently.
    
- Always inspect JSON request bodies for opportunities to batch multiple authentication attempts.