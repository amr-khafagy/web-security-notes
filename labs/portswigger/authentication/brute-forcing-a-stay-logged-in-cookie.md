
## Lab Objective

Exploit weak brute-force protection to discover the victim's password by respecting the application's rate limit.

---

# Observations

### Successful Login Response

```http
HTTP/2 302 Found

Location: /my-account?id=wiener

Set-Cookie: stay-logged-in=d2llbmVyOjUxZGMzMGRkYzQ3M2Q0M2E2MDExZTllYmJhNmNhNzcw
Set-Cookie: session=<session>

Status Code: 302
Response Length: 308 bytes
```

### Failed Login Response

```http
HTTP/2 200 OK

Status Code: 200
Response Length: 3671 bytes
```

---

# Interesting Findings

## 1. Successful Login

Indicators:

- Status Code = **302**
    
- Response Length ≈ **308 bytes**
    
- Redirects to:
    

```text
/my-account?id=wiener
```

---

## 2. Failed Login

Indicators:

- Status Code = **200**
    
- Response Length ≈ **3671 bytes**
    

---

## 3. Stay Logged In Cookie

```http
Set-Cookie:
stay-logged-in=d2llbmVyOjUxZGMzMGRkYzQ3M2Q0M2E2MDExZTllYmJhNmNhNzcw
```

Observation:

- The **stay-logged-in** cookie remains **unchanged** during failed login attempts.
    
- It is **not useful** for identifying a successful login.
    

---

## 4. Session Cookie

```http
Set-Cookie:
session=<session>
```

A new authenticated session is issued after a successful login.

---

## 5. SameSite Attribute

```http
SameSite=None
```

Meaning:

- The session cookie is allowed to be sent in cross-site requests.
    
- This attribute is **not related** to the brute-force vulnerability in this lab.
    

---

# Brute-Force Protection

The application implements rate limiting.

Behavior observed:

- After **3 failed login attempts**, additional attempts are blocked temporarily.
    
- Waiting **60 seconds** resets the limit.
    

---

# Exploitation Strategy

Instead of sending requests continuously:

```text
Attempt 1
Attempt 2
Attempt 3
Attempt 4 ❌ Blocked
```

Use the following pattern:

```text
Attempt 1
Attempt 2
Attempt 3

Wait 60 seconds

Attempt 4
Attempt 5
Attempt 6

Wait 60 seconds
```

---

# Automation

Turbo Intruder was used because Burp Intruder cannot natively pause after every fixed number of requests.

Logic:

```text
Send 3 login attempts
↓
Sleep for 60 seconds
↓
Repeat
```

Pseudo-code:

```python
count = 0

for password in passwords:
    send_request(password)

    count += 1

    if count % 3 == 0:
        sleep(60)
```

---

# Success Indicators

|Response|Status|Length|
|---|--:|--:|
|Failed Login|200|~3671 bytes|
|Successful Login|302|~308 bytes|

---

# Key Takeaways

- Always compare **Status Code** and **Response Length** during brute-force attacks.
    
- Rate limiting can often be bypassed by slowing down requests.
    
- Turbo Intruder is useful when custom timing or request scheduling is required.
    
- `SameSite=None` was present but unrelated to the vulnerability.
    
- The `stay-logged-in` cookie remained constant and was not useful for detecting successful authentication.