
## Lab Objective

Identify a valid username by observing differences in the application's login responses, then brute-force the corresponding password.

---

# Attack Type

**Burp Suite Intruder → Cluster Bomb**

Reason:

- Test every username against every password.
    
- Compare responses to identify valid usernames.
    

---

# Payload Configuration

## Payload Set 1

Username list:

```text
username1
username2
username3
...
```

---

## Payload Set 2

Password list:

```text
password1
password2
password3
...
```

---

## Attack Type

```text
Cluster Bomb
```

This generates:

```text
user1 : pass1
user1 : pass2
user1 : pass3
...

user2 : pass1
user2 : pass2
...
```

---

# Response Analysis

Compare the following:

- Status Code
    
- Response Length
    
- Response Body
    
- Error Message
    

The goal is to find a response that differs from the rest.

Typical responses:

### Invalid Username

```text
Invalid username or password.
```

### Valid Username, Wrong Password

```text
Incorrect password.
```

or

```text
Incorrect password
```

The change in the error message confirms that the username exists.

---

# Enumeration Phase

1. Launch Cluster Bomb.
    
2. Sort by:
    
    - Response Length
        
    - Status Code
        
3. Locate the unique response.
    
4. Identify the valid username.
    

---

# Password Brute Force

After discovering the valid username:

- Send the login request to Intruder again.
    
- Attack Type:
    

```text
Sniper
```

- Keep the username fixed.
    
- Bruteforce only the password.
    

---

# Success Indicators

Possible indicators:

- Different error message.
    
- Different response length.
    
- Different HTTP status.
    
- Redirect (302).
    
- Different response body.
    

---

# Key Takeaways

- Different authentication responses can leak valid usernames.
    
- Cluster Bomb is useful for testing multiple usernames against multiple passwords.
    
- Once a valid username is found, switch to Sniper to brute-force only the password.
    
- Always compare **Status Code**, **Response Length**, and **Response Body** when looking for response differences.