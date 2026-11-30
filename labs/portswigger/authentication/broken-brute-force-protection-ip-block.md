
## Lab Objective

Exploit weak brute-force protection by bypassing the IP-based login attempt limit and brute-forcing the password of a valid user.

---

# Login Behavior Analysis

## Successful Login

```text
Status Code: 302
```

Indicates successful authentication and redirect to the account page.

---

## Failed Login

```text
Status Code: 200
```

Indicates failed authentication.

---

# Username Enumeration

The application reveals information based on the error message:

### Wrong Username + Correct Password

Response:

```text
Invalid username
```

---

### Correct Username + Wrong Password

Response:

```text
Incorrect password
```

This behavior allows attackers to identify valid usernames.

---

# IP-Based Brute Force Protection

After multiple failed login attempts:

```text
You have made too many incorrect login attempts.
Please try again in 1 minute(s).
```

The application temporarily blocks further attempts.

---

# Bypass Technique

The protection can be bypassed by making a successful login between failed attempts.

The observed behavior:

```
Failed attempt
Failed attempt
Successful login
Failed attempt
Failed attempt
Successful login
...
```

A successful login resets the failed attempt counter.

---

# Burp Intruder Configuration

## Attack Type

```text
Pitchfork
```

---

## Resource Pool Settings

To avoid request synchronization issues:

```text
Maximum concurrent requests: 3
Delay between requests: 1000 ms
```

---

# Payload Pattern

The attack should follow this sequence:

|Request|Username|Password|
|---|---|---|
|1|carlos|wrong password|
|2|carlos|wrong password|
|3|wiener|correct password|
|4|carlos|wrong password|
|5|carlos|wrong password|
|6|wiener|correct password|

Example:

```text
username=carlos&password=robert
```

---

# Success Identification

During brute force:

Look for:

```text
Status Code: 302
```

while the username is:

```text
carlos
```

This indicates the correct password was found.

---

# Key Takeaways

- Different error messages can reveal valid usernames.
    
- HTTP status codes are useful indicators for login success/failure.
    
- IP-based brute-force protection can be bypassed when successful authentication resets the failed-attempt counter.
    
- Proper request timing and concurrency settings are important when testing rate-limit mechanisms.