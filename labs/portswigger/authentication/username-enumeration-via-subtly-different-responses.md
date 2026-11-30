
## Lab Objective

Identify a valid username by detecting **subtle differences** in the application's responses, then brute-force the user's password.

---

# Attack Type

**Burp Suite Intruder → Cluster Bomb**

Reason:

- Test every username against every password.
    
- Look for small differences in the responses rather than obvious error messages.
    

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
...

user2 : pass1
user2 : pass2
...
```

---

# Response Analysis

Unlike the previous lab, **all responses display nearly the same error message**.

Instead of looking at the message itself, compare:

- Response Length
    
- Status Code
    
- Number of Words
    
- Number of Lines
    

The valid username produces a response that is **slightly different**.

---

# Enumeration Phase

1. Launch the Cluster Bomb attack.
    
2. Sort the results by **Length**.
    
3. Look for a response whose length differs from the others.
    
4. The associated username is the valid one.
    

Example:

|Username|Length|
|---|--:|
|user1|3245|
|user2|3245|
|user3|3245|
|**carlos**|**3248** ← Different|
|user5|3245|

The unique response length reveals the valid username.

---

# Password Brute Force

After identifying the valid username:

1. Send the request to Intruder again.
    
2. Select **Sniper**.
    
3. Keep the username fixed.
    
4. Bruteforce only the password.
    

---

# Success Indicators

Possible indicators include:

- Slightly different **Response Length**.
    
- Slightly different **Word Count**.
    
- Slightly different **Line Count**.
    
- Redirect (302) after the correct password.
    

---

# Key Takeaways

- Applications may hide obvious username enumeration by using identical error messages.
    
- Even when the text appears identical, subtle differences in the response can reveal valid usernames.
    
- Response **Length** is often the easiest indicator to compare in Burp Intruder.
    
- Use **Cluster Bomb** for username enumeration, then switch to **Sniper** to brute-force the password once a valid username is identified.